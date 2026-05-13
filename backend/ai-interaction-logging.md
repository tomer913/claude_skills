# AI Interaction Logging with Pricing

Track every AI call for cost visibility and knowledge-base caching.
Tokens stored at call time; cost calculated on query using a pricing table.

## Why this architecture

**Tokens stored, cost calculated on query** — pricing changes over time. Storing raw tokens lets you retroactively recalculate cost when Anthropic adjusts rates. A pricing table with `valid_from`/`valid_until` makes the join time-accurate.

**`api_key_alias`** — one app can use multiple Anthropic accounts (personal dev key vs. company key). The alias decouples the log entry from the actual key and lets you attribute cost per account.

**`from_cache`** — distinguishes AI calls from knowledge-base cache hits. The KB cache reuses past AI decisions (e.g. deduplication choices) to avoid redundant API calls. Tracking this separately shows your actual savings.

## Table schemas

### `model_pricing`

```sql
id UUID PK
model_name    VARCHAR(100)   -- e.g. 'claude-sonnet-4-6'
api_key_alias VARCHAR(100)   -- e.g. 'hush_security', 'personal'
input_per_1m  FLOAT          -- USD per 1M input tokens
output_per_1m FLOAT          -- USD per 1M output tokens
cached_per_1m FLOAT          -- USD per 1M cached input tokens (usually ~10% of input)
valid_from    TIMESTAMPTZ    -- when this price became effective
valid_until   TIMESTAMPTZ    -- NULL = currently active
```

### `ai_interactions`

```sql
id                UUID PK
user_id           UUID nullable   -- null for system calls
interaction_type  VARCHAR(50)     -- 'task_extraction' | 'item_extraction' | 'item_merge' | 'routing' | 'transcription'
input_text        TEXT            -- truncated to 2000 chars
ai_request        JSON            -- what was sent (model, prompt snippet)
ai_response       JSON            -- what came back (parsed result)
model             VARCHAR(100)    -- model string from API response
api_key_alias     VARCHAR(100)    -- matches model_pricing.api_key_alias
input_tokens      INTEGER
output_tokens     INTEGER
cached_input_tokens INTEGER       -- cache_read_input_tokens from Anthropic usage
from_cache        BOOLEAN         -- TRUE = served from KB cache, no API call made
created_at        TIMESTAMPTZ     -- indexed for range queries
```

## Cost calculation SQL

```sql
SELECT
    i.interaction_type,
    COUNT(*) as calls,
    SUM(i.input_tokens) as total_input,
    SUM(i.output_tokens) as total_output,
    SUM(CASE WHEN i.from_cache THEN 1 ELSE 0 END) as kb_cache_hits,
    COALESCE(SUM(
        i.input_tokens * p.input_per_1m / 1000000.0 +
        i.output_tokens * p.output_per_1m / 1000000.0 +
        i.cached_input_tokens * p.cached_per_1m / 1000000.0
    ), 0) as total_cost_usd
FROM ai_interactions i
LEFT JOIN model_pricing p
    ON p.model_name = i.model
    AND p.api_key_alias = i.api_key_alias
    AND p.valid_from <= i.created_at
    AND (p.valid_until IS NULL OR p.valid_until > i.created_at)
WHERE i.user_id = :uid
GROUP BY i.interaction_type
ORDER BY total_cost_usd DESC
```

The `LEFT JOIN` means interactions with no matching pricing row return `NULL` cost (COALESCE → 0). This is intentional — you can log first and seed pricing later.

## Updating pricing without breaking history

Never UPDATE a pricing row. Instead:

```sql
-- 1. Close the current row
UPDATE model_pricing
SET valid_until = NOW()
WHERE model_name = 'claude-sonnet-4-6'
AND api_key_alias = 'hush_security'
AND valid_until IS NULL;

-- 2. Insert the new price
INSERT INTO model_pricing (model_name, api_key_alias, input_per_1m, output_per_1m, cached_per_1m, valid_from)
VALUES ('claude-sonnet-4-6', 'hush_security', 2.5, 12.5, 0.25, NOW());
```

Historical interactions remain joined to the old price row; new ones join the new one.

## Seeding pricing data (migration pattern)

```python
# In alembic upgrade():
op.execute("""
    INSERT INTO model_pricing
        (id, model_name, api_key_alias, input_per_1m, output_per_1m, cached_per_1m, valid_from)
    VALUES
        (gen_random_uuid(), 'claude-sonnet-4-6', 'default', 3.0, 15.0, 0.30, NOW()),
        (gen_random_uuid(), 'gpt-4o', 'default', 5.0, 15.0, 0.0, NOW()),
        (gen_random_uuid(), 'whisper-1', 'default', 0.006, 0.0, 0.0, NOW())
""")
```

## Knowledge-base cache pattern

The `item_merge` interaction type stores deduplication decisions. The repository's `find_merge_decision` query reuses past decisions instead of calling the AI again:

```python
# Check KB cache first
cached = await repo.find_merge_decision(user_id, item_name, min_confidence=0.85)
if cached:
    # Use cached["action"] and cached["matched_to"] — no AI call
    pass
else:
    # Call AI, then log with interaction_type="item_merge"
    pass
```

The SQL query uses `jsonb_array_elements` to unnest the `results` array stored in `ai_response`:

```sql
SELECT elem->>'matches', elem->>'action', (elem->>'confidence')::float
FROM ai_interactions,
    jsonb_array_elements((ai_response->'results')::jsonb) as elem
WHERE user_id = :uid
AND interaction_type = 'item_merge'
AND lower(elem->>'new_item_name') = lower(:name)
AND (elem->>'confidence')::float >= 0.85
ORDER BY created_at DESC
LIMIT 1
```

## `log_ai_interaction` helper

Non-blocking fire-and-forget logger — catches all exceptions so logging never breaks the main request:

```python
async def log_ai_interaction(
    db, interaction_type, input_text, ai_request, ai_response,
    model, usage, user_id=None, from_cache=False
) -> None:
    try:
        input_tokens = getattr(usage, 'input_tokens', 0) if usage else 0
        output_tokens = getattr(usage, 'output_tokens', 0) if usage else 0
        cached_tokens = getattr(usage, 'cache_read_input_tokens', 0) if usage else 0
        await repo.save(...)
    except Exception as e:
        logger.error(f"Failed to log AI interaction: {e}")
        # Never re-raise
```

## Adding a new interaction type

1. Call `log_ai_interaction(...)` after your AI call with `interaction_type="your_type"`
2. `ai_response` should be the parsed JSON result dict
3. No schema change needed — it's free-form JSON

## Stats API

```
GET /api/v1/users/me/ai-stats
Authorization: Bearer <token>
```

Returns per-type breakdown with cost calculated on the fly:

```json
{
  "by_type": [
    {"type": "task_extraction", "calls": 42, "cost_usd": 0.003150, "kb_cache_hits": 0},
    {"type": "routing",         "calls": 67, "cost_usd": 0.000201, "kb_cache_hits": 0}
  ],
  "total_cost_usd": 0.003351,
  "total_calls": 109,
  "kb_cache_hits": 0,
  "kb_cache_rate": 0.0
}
```

## Files

```
backend/app/models/ai_interaction.py                ← SQLAlchemy models
backend/app/repositories/ai_interaction_repository.py ← DB access + stats queries
backend/app/ai/interaction_logger.py                ← fire-and-forget log helper
backend/app/api/v1/endpoints/users.py               ← GET /me/ai-stats
backend/alembic/versions/0006_add_ai_interactions.py ← migration + seed data
```

## Lessons learned

- Use `LEFT JOIN` to model_pricing so unpriced models show $0, not NULL errors
- Store `api_key_alias` (not the key itself) — aliases are safe to log, keys are not
- `from_cache` and `cached_input_tokens` are separate: `from_cache` means the whole call was skipped (KB hit); `cached_input_tokens` is Anthropic's prompt cache (still an API call, just cheaper)
- Truncate `input_text` to 2000 chars at write time to keep the table manageable
- The `interaction_logger` import is lazy (inside the `if db:` block) to avoid circular imports
