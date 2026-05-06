# Skill: Provider-Agnostic AI Layer

## What this solves
Building an AI integration that can swap between Anthropic, OpenAI, or any other provider by changing one config value — without touching business logic.

## When to use
- App calls an AI provider for text processing
- Might want to compare providers or switch later
- Want to avoid vendor lock-in
- Need different providers for different tasks (e.g. Anthropic for text, OpenAI for audio)

## When NOT to use
- Simple one-off script → just call the API directly
- Using only one provider forever and 100% sure → skip the abstraction

## Stack / Dependencies
```
anthropic==0.34.2
openai==1.47.0
```

## The Pattern

### Step 1 — Abstract base class
```python
# ai/base.py
from abc import ABC, abstractmethod
from dataclasses import dataclass
from datetime import datetime

@dataclass
class ExtractedTask:
    title: str
    description: str | None
    priority: str  # low | medium | high | urgent
    due_date: datetime | None
    tags: list[str]
    raw_metadata: dict  # full AI response for auditing

class AIProvider(ABC):
    @abstractmethod
    async def extract_task(self, text: str) -> ExtractedTask: ...

    @abstractmethod
    async def transcribe_audio(self, audio_bytes: bytes, mime_type: str) -> str: ...
```

### Step 2 — Anthropic implementation
```python
# ai/providers/anthropic_provider.py
import json, anthropic
from app.ai.base import AIProvider, ExtractedTask

EXTRACTION_PROMPT = """Analyze the user's message and extract task information.
The message may be in Hebrew or English — handle both languages.
Extract the task in the same language as the input.

Return ONLY valid JSON:
{
  "title": "concise task title (max 100 chars)",
  "description": "detailed description or null",
  "priority": "low|medium|high|urgent",
  "due_date": "ISO 8601 datetime string or null",
  "tags": ["tag1", "tag2"],
  "confidence": 0.0-1.0
}
Return ONLY the JSON object, no markdown, no other text."""

class AnthropicProvider(AIProvider):
    def __init__(self):
        self.client = anthropic.AsyncAnthropic(api_key=settings.ANTHROPIC_API_KEY)
        self.model = settings.ANTHROPIC_MODEL  # "claude-sonnet-4-6"

    async def extract_task(self, text: str) -> ExtractedTask:
        message = await self.client.messages.create(
            model=self.model,
            max_tokens=512,
            system=EXTRACTION_PROMPT,
            messages=[{"role": "user", "content": text}],
        )
        
        raw = message.content[0].text.strip()
        
        # Strip markdown code blocks if model wraps in ```json
        if raw.startswith("```"):
            raw = raw.split("```")[1]
            if raw.startswith("json"):
                raw = raw[4:]
        raw = raw.strip()
        
        data = json.loads(raw)
        return ExtractedTask(
            title=data["title"],
            description=data.get("description"),
            priority=data.get("priority", "medium"),
            due_date=parse_date(data.get("due_date")),
            tags=data.get("tags", []),
            raw_metadata=data,
        )

    async def transcribe_audio(self, audio_bytes: bytes, mime_type: str) -> str:
        # Anthropic doesn't support audio — delegate to OpenAI
        raise NotImplementedError("Use OpenAI provider for audio transcription")
```

### Step 3 — OpenAI implementation
```python
# ai/providers/openai_provider.py
from openai import AsyncOpenAI

class OpenAIProvider(AIProvider):
    def __init__(self):
        self.client = AsyncOpenAI(api_key=settings.OPENAI_API_KEY)

    async def extract_task(self, text: str) -> ExtractedTask:
        response = await self.client.chat.completions.create(
            model=settings.OPENAI_MODEL,
            messages=[
                {"role": "system", "content": EXTRACTION_PROMPT},
                {"role": "user", "content": text},
            ],
            response_format={"type": "json_object"},  # forces JSON output
        )
        data = json.loads(response.choices[0].message.content)
        return ExtractedTask(...)

    async def transcribe_audio(self, audio_bytes: bytes, mime_type: str) -> str:
        # See audio-transcription.md skill for full implementation
        import io
        audio_file = io.BytesIO(audio_bytes)
        audio_file.name = 'audio.mp3'
        transcript = await self.client.audio.transcriptions.create(
            model="whisper-1", file=audio_file
        )
        return transcript.text
```

### Step 4 — Factory (reads from config)
```python
# ai/factory.py
from functools import lru_cache

@lru_cache(maxsize=1)
def get_ai_provider() -> AIProvider:
    if settings.AI_PROVIDER == "anthropic":
        from app.ai.providers.anthropic_provider import AnthropicProvider
        return AnthropicProvider()
    elif settings.AI_PROVIDER == "openai":
        from app.ai.providers.openai_provider import OpenAIProvider
        return OpenAIProvider()
    raise ValueError(f"Unknown AI provider: {settings.AI_PROVIDER}")

def get_audio_provider() -> AIProvider:
    """Always use OpenAI for audio — Anthropic doesn't support it"""
    from app.ai.providers.openai_provider import OpenAIProvider
    if settings.OPENAI_API_KEY:
        return OpenAIProvider()
    raise RuntimeError("OPENAI_API_KEY required for audio transcription")
```

### Step 5 — Config
```python
# core/config.py
AI_PROVIDER: Literal["anthropic", "openai"] = "anthropic"
ANTHROPIC_API_KEY: str = ""
ANTHROPIC_MODEL: str = "claude-sonnet-4-6"
OPENAI_API_KEY: str = ""
OPENAI_MODEL: str = "gpt-4o"
OPENAI_AUDIO_MODEL: str = "whisper-1"
```

## Lessons Learned
- **Model name format matters** — `claude-sonnet-4-6` not `claude-3-5-sonnet-20241022`. Always test the model name with a direct API call before assuming it works.
- **Always strip markdown from Anthropic response** — even with explicit instructions, Claude sometimes wraps JSON in ` ```json ` blocks
- **OpenAI `response_format: json_object`** — use this with OpenAI to guarantee JSON output without stripping
- **Anthropic can't transcribe audio** — always route audio through OpenAI Whisper even when using Anthropic for text
- **`@lru_cache` on factory** — creates provider once, reuses across requests. Don't create a new client per request.
- **Test model name directly** before building the full integration:
```bash
kubectl exec -n myapp POD_NAME -- python3 -c "
import asyncio, anthropic, os
async def test():
    c = anthropic.AsyncAnthropic(api_key=os.getenv('ANTHROPIC_API_KEY'))
    m = await c.messages.create(model='claude-sonnet-4-6', max_tokens=50, messages=[{'role':'user','content':'say hi'}])
    print(m.content[0].text)
asyncio.run(test())
"
```

## Related Skills
- [audio-transcription.md](../integrations/audio-transcription.md)
- [fastapi-sqlalchemy.md](fastapi-sqlalchemy.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
