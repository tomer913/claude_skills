# WhatsApp Message Router Pattern

Routes incoming WhatsApp messages to the correct module (shopping list vs task manager) using a configurable two-mode strategy.

## Overview

A single WhatsApp number receives all user messages. The router classifies each message as `SHOPPING` or `TASKS` and dispatches to the appropriate handler.

## Configuration

Set `ROUTER_MODE` in environment / configmap:

| Value | Behaviour |
|---|---|
| `anthropic` | Always call Claude to classify (default) |
| `hybrid` | Keyword pre-filter first; Claude only if ambiguous |

**`hybrid` mode is ~90% cheaper** on classification calls — most grocery messages are unambiguous and matched by keywords instantly.

## Classification Flow

```
message
  │
  ├─ explicit command? (list/done/help/רשימה/סיימתי)
  │   └─ → SHOPPING (no AI call, instant)
  │
  ├─ mode == "hybrid"?
  │   ├─ keyword match (shopping or task, not both)?
  │   │   └─ → matched intent (no AI call)
  │   └─ ambiguous → Claude
  │
  └─ mode == "anthropic" → Claude always
```

## Adding Keywords

Edit `SHOPPING_KEYWORDS_EN / _HE` or `TASK_KEYWORDS_EN / _HE` in `backend/app/services/message_router.py`.

Rules:
- Keywords are **substring matches** on lowercased text
- A message scores for each keyword found in it
- If only shopping keywords match → `SHOPPING` (no AI)
- If only task keywords match → `TASKS` (no AI)
- If both or neither score → fall back to Claude

```python
# Example: add a new shopping keyword
SHOPPING_KEYWORDS_EN = [
    ...
    "yogurt", "cereal", "chips",   # ← add here
]
```

## English keyword groups

### Shopping
Actions: `add, buy, need, get, purchase, shop, grocery, order, pick up, grab`  
Food staples: `milk, eggs, bread, butter, cheese, meat, chicken, fish, rice, pasta, flour, sugar, salt, oil, juice, water, coffee, tea`  
Produce: `fruit, vegetables, apple, banana, tomato, potato, onion, garlic, lettuce, carrot`  
Commands: `done shopping, finished shopping, clear list, show list, my list, send list`

### Tasks
Actions: `call, meeting, remind, reminder, task, todo, fix, send, email, schedule, appointment, follow up, check, review, submit, complete, update, contact, book, reserve, cancel, reschedule, confirm`  
Time signals: `urgent, asap, by tomorrow, by friday, next week`  
Deliverables: `deadline, finish, report, presentation`

## Hebrew keyword groups

### Shopping (קניות)
פעולות: `תוסיף, קנה, תקנה, צריך, צריכה, להביא, תביא, תביאי, לקנות`  
מקומות: `קניות, סופר, שוק, מכולת, חנות`  
מזון: `חלב, ביצים, לחם, חמאה, גבינה, בשר, עוף, דג, אורז, פסטה, קמח, סוכר, מלח, שמן, מיץ, מים, קפה, תה`  
ירקות/פירות: `פירות, ירקות, תפוח, בננה, עגבנייה, תפוח אדמה, בצל, שום, חסה, גזר`  
פקודות: `סיימתי, גמרתי, הצג רשימה, תשלח רשימה, מה ברשימה, רשימה שלי`

### Tasks (משימות)
פעולות: `תתקשר, תתקשרי, פגישה, להזכיר, תזכורת, משימה, לתקן, לשלוח, מעקב, לבדוק, לסקור, להגיש, להשלים`  
תקשורת: `דוא״ל, מייל, ליצור קשר`  
לוח זמנים: `דדליין, לסיים, לזמן, תור, דחוף, בהקדם, עד מחר, עד יום שישי, שבוע הבא`  
תוצרים: `דוח, מצגת, עדכון, להזמין, לבטל, לדחות, לאשר, לשריין`

## When to use each mode

**Use `anthropic` when:**
- Low message volume (< 1000 messages/day)
- Messages are often ambiguous or creative
- Accuracy is more important than cost
- You want simplest possible code path

**Use `hybrid` when:**
- High message volume (> 1000 messages/day)
- Most messages are in typical grocery/task vocabulary
- Cost optimisation matters
- You want to monitor keyword hit rates in logs

## Extending to new modules

Add a new intent (e.g. `NOTES`):

1. Add keyword lists: `NOTES_KEYWORDS_EN`, `NOTES_KEYWORDS_HE`
2. Add to `_keyword_classify` scoring
3. Update `ROUTER_PROMPT` with the new category
4. Add `elif intent == "NOTES":` branch in `handle_incoming`

## Files

```
backend/app/services/message_router.py   ← router logic
backend/app/services/whatsapp_service.py ← dispatches based on intent
backend/app/core/config.py               ← ROUTER_MODE setting
k8s/01-configmap.yaml                    ← ROUTER_MODE in production
backend/.env.example                     ← local dev default
```
