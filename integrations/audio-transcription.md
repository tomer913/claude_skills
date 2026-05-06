# Skill: Audio Transcription (WhatsApp Voice → Text)

## What this solves
Converting WhatsApp voice messages (OGG/Opus format) to text using OpenAI Whisper, including the required format conversion since Whisper doesn't support OGG.

## When to use
- Receiving voice messages from WhatsApp
- Any audio-to-text pipeline
- Processing user voice notes

## When NOT to use
- Short commands → text is simpler
- Real-time transcription → Whisper is batch only

## Stack / Dependencies
```
openai==1.47.0
ffmpeg (system package — install in Dockerfile)
```

## The Pattern

### Step 1 — Install ffmpeg in Dockerfile
```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*
```

### Step 2 — Transcription with format conversion
```python
# ai/providers/openai_provider.py
async def transcribe_audio(self, audio_bytes: bytes, mime_type: str) -> str:
    import tempfile, subprocess, os, logging
    
    logger = logging.getLogger(__name__)
    logger.info(f"Transcribing audio: mime_type={mime_type}, size={len(audio_bytes)} bytes")
    
    # Write incoming audio to temp file
    with tempfile.NamedTemporaryFile(suffix='.ogg', delete=False) as tmp_in:
        tmp_in.write(audio_bytes)
        tmp_in_path = tmp_in.name

    tmp_out_path = tmp_in_path.replace('.ogg', '.mp3')

    try:
        # Convert OGG/Opus to MP3 using ffmpeg
        result = subprocess.run(
            ['ffmpeg', '-i', tmp_in_path, '-acodec', 'libmp3lame', '-y', tmp_out_path],
            check=True,
            capture_output=True,
            text=True
        )
        
        # Send MP3 to Whisper
        with open(tmp_out_path, 'rb') as f:
            transcript = await self.client.audio.transcriptions.create(
                model=settings.OPENAI_AUDIO_MODEL,  # "whisper-1"
                file=f,
            )
        
        logger.info(f"Transcription result: {transcript.text[:100]}")
        return transcript.text

    except subprocess.CalledProcessError as e:
        logger.error(f"ffmpeg error: {e.stderr}")
        raise ValueError(f"Audio conversion failed: {e.stderr}")
    finally:
        # Always cleanup temp files
        if os.path.exists(tmp_in_path):
            os.unlink(tmp_in_path)
        if os.path.exists(tmp_out_path):
            os.unlink(tmp_out_path)
```

### Step 3 — Verify ffmpeg is installed in pod
```bash
kubectl exec -n myapp \
  $(kubectl get pod -n myapp -l app=myapp -o jsonpath='{.items[0].metadata.name}') \
  -- ffmpeg -version
```

## Supported formats by Whisper
```
flac, m4a, mp3, mp4, mpeg, mpga, oga, ogg, wav, webm
```

Note: Despite OGG being listed, WhatsApp's specific OGG/Opus encoding sometimes fails. Converting to MP3 first is the safest approach.

## Lessons Learned
- **WhatsApp sends OGG/Opus** — `MediaContentType` will be `audio/ogg; codecs=opus`
- **Whisper sometimes rejects WhatsApp's OGG** — always convert to MP3 with ffmpeg first
- **ffmpeg must be in the Docker image** — it's not included in python:3.12-slim
- **temp files must be cleaned up** — use try/finally, not just try/except
- **ffmpeg `-y` flag** — overwrites output file without prompting (required in non-interactive mode)
- **`capture_output=True`** — captures ffmpeg stderr for logging/debugging

## Testing locally
```bash
# Install ffmpeg on Mac
brew install ffmpeg

# Test conversion
ffmpeg -i input.ogg -acodec libmp3lame output.mp3

# Test Whisper directly
python3 -c "
from openai import OpenAI
client = OpenAI()
with open('output.mp3', 'rb') as f:
    result = client.audio.transcriptions.create(model='whisper-1', file=f)
    print(result.text)
"
```

## Related Skills
- [twilio-whatsapp.md](twilio-whatsapp.md)
- [ai-provider-agnostic.md](../backend/ai-provider-agnostic.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
