# Skill: Twilio WhatsApp Webhook

## What this solves
Receiving WhatsApp messages (text and voice) via Twilio, processing them, and replying — all from a FastAPI endpoint.

## When to use
- App needs to receive WhatsApp messages
- Want to process text or voice notes via WhatsApp
- Need a verified WhatsApp business integration

## When NOT to use
- Only sending messages (no receiving) → use Twilio REST API directly
- Need Meta-verified business number at scale → Meta WhatsApp Business API directly

## Stack / Dependencies
```
twilio==9.3.3
httpx==0.27.2  # for downloading media files
```

## The Pattern

### Step 1 — Twilio sandbox setup (development)
1. Go to **console.twilio.com → Messaging → Try it out → Send a WhatsApp message**
2. Note the sandbox number (e.g. `+1 415 523 8886`) and join code (e.g. `join silver-tiger`)
3. Send the join code from WhatsApp to join the sandbox
4. Set webhook URL in sandbox settings

### Step 2 — FastAPI webhook endpoint
```python
# api/v1/endpoints/webhook.py
from fastapi import APIRouter, Request, Depends, HTTPException, Header
from fastapi.responses import Response
from twilio.twiml.messaging_response import MessagingResponse
from twilio.request_validator import RequestValidator

router = APIRouter(prefix="/webhook", tags=["webhook"])

@router.post("/whatsapp", response_class=Response)
async def whatsapp_webhook(
    request: Request,
    db: AsyncSession = Depends(get_db),
    x_twilio_signature: str = Header(default=""),
):
    form_data = dict(await request.form())

    # Validate Twilio signature in production
    if settings.ENVIRONMENT == "production":
        # IMPORTANT: Use hardcoded URL — must match exactly what Twilio sends to
        url = "https://api.yourdomain.com/api/v1/webhook/whatsapp"
        validator = RequestValidator(settings.TWILIO_AUTH_TOKEN)
        if not validator.validate(url, form_data, x_twilio_signature):
            raise HTTPException(status_code=403, detail="Invalid Twilio signature")

    service = WhatsAppService(db)
    twiml_response = await service.handle_incoming(form_data)
    return Response(content=twiml_response, media_type="application/xml")
```

### Step 3 — WhatsApp service
```python
# services/whatsapp_service.py
class WhatsAppService:
    async def handle_incoming(self, form_data: dict) -> str:
        from_number = form_data.get("From", "").replace("whatsapp:", "")
        body = form_data.get("Body", "").strip()
        num_media = int(form_data.get("NumMedia", 0))
        media_url = form_data.get("MediaUrl0", "")
        media_type = form_data.get("MediaContentType0", "")

        twiml = MessagingResponse()

        # Look up user by WhatsApp number
        user = await self.user_repo.get_by_whatsapp(from_number)
        if not user:
            twiml.message("You are not registered. Sign up at app.yourdomain.com")
            return str(twiml)

        try:
            if num_media > 0 and "audio" in media_type:
                # Voice message
                audio_bytes = await self._download_media(media_url)
                task = await self.task_service.create_from_audio(audio_bytes, media_type, user.id)
            elif body:
                # Text message
                task = await self.task_service.create_from_text(body, user.id, TaskSource.WHATSAPP)
            else:
                twiml.message("Send a text or voice message to create a task.")
                return str(twiml)

            twiml.message(self._format_reply(task))
        except Exception as e:
            twiml.message(f"Sorry, couldn't process your message. Error: {str(e)[:100]}")

        return str(twiml)

    async def _download_media(self, media_url: str) -> bytes:
        async with httpx.AsyncClient() as client:
            resp = await client.get(
                media_url,
                auth=(settings.TWILIO_ACCOUNT_SID, settings.TWILIO_AUTH_TOKEN),
            )
        return resp.content

    def _format_reply(self, task) -> str:
        lines = ["✅ Task created!"]
        lines.append(f"📌 *{task.title}*")
        if task.description:
            lines.append(f"📝 {task.description[:100]}")
        lines.append(f"⚡ Priority: {task.priority.value.title()}")
        if task.due_date:
            lines.append(f"📅 Due: {task.due_date.strftime('%b %d, %Y')}")
        if task.tags:
            lines.append(f"🏷 Tags: {', '.join(task.tags)}")
        return "\n".join(lines)
```

### Step 4 — Required secrets
```
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
```

### Step 5 — User WhatsApp number registration
Users must have their WhatsApp number stored in the DB:
```sql
UPDATE users SET whatsapp_number = '+972501234567' WHERE email = 'user@example.com';
```

Or via a profile page / registration form in the frontend.

## Lessons Learned
- **Signature validation uses hardcoded URL** — the URL used for validation must exactly match what Twilio sends to. Don't use `str(request.url)` — it may differ from what Twilio has configured.
- **403 = signature mismatch** — always check webhook URL in Twilio console matches your endpoint exactly (no trailing slash)
- **WhatsApp deletion has no effect** — once Twilio delivers to your webhook, the message is saved. Deleting from WhatsApp does nothing.
- **Sandbox requires join code** — every user must send the join code before messaging. Production WhatsApp Business removes this requirement.
- **Audio format is OGG/Opus** — WhatsApp voice notes are OGG. Whisper doesn't support OGG directly. See audio-transcription.md skill.
- **`NumMedia` tells you if there's media** — always check this before checking `MediaContentType`

## Related Skills
- [audio-transcription.md](audio-transcription.md)
- [ai-provider-agnostic.md](../backend/ai-provider-agnostic.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
