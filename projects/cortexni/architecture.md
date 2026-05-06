# CortexNI — Architecture & Key Decisions

## Overview
WhatsApp-powered AI task manager. Users send text or voice messages via WhatsApp, AI extracts structured tasks, tasks appear in a web dashboard.

## Stack
| Layer | Technology | Why |
|---|---|---|
| Backend | FastAPI + Python 3.12 | Async, fast, great for AI integrations |
| Database | PostgreSQL 16 on AWS RDS | Reliable, supports enums natively |
| ORM | SQLAlchemy 2 async + Alembic | Best async ORM for Python |
| AI (text) | Anthropic Claude (claude-sonnet-4-6) | Best task extraction quality |
| AI (audio) | OpenAI Whisper | Only reliable WhatsApp audio transcription |
| WhatsApp | Twilio sandbox → Business API | Twilio easiest to set up |
| Frontend | Next.js 14 TypeScript | SSR, App Router, great DX |
| Hosting | AWS EKS (eu-west-3) | K8s requirement for testing |
| Secrets | AWS Secrets Manager + ESO | Auto-sync to K8s, no manual patches |
| CI/CD | GitHub Actions | Auto-deploy on push to main |
| DNS | Route 53 (hushsecurity.co) | Already managed there |

## URLs
```
Frontend:  https://cortexni.hushsecurity.co
API:       https://api.cortexni.hushsecurity.co
API Docs:  https://api.cortexni.hushsecurity.co/docs (dev only)
```

## AWS Resources
```
Region:    eu-west-3 (Paris)
EKS:       cortexni-cluster
ECR:       cortexni-api, cortexni-frontend
RDS:       cortexni-db.cp4eeakqu3zp.eu-west-3.rds.amazonaws.com
Namespace: cortexni
Secrets:   cortexni/production (AWS Secrets Manager)
```

## Key architectural decisions

### Why Anthropic for text, OpenAI for audio
Anthropic Claude is better at structured JSON extraction from natural language.
OpenAI Whisper is the only reliable option for WhatsApp OGG/Opus audio transcription.
The system is provider-agnostic — swap via `AI_PROVIDER` env var.

### Why EKS instead of Amplify for frontend
Amplify Gen 2 doesn't offer SSR (Web Compute) when monorepo option is selected.
EKS was already running for the backend, so deploying frontend there adds minimal overhead.

### Why custom auth instead of Cognito
Simple JWT auth sufficient for initial launch.
Cognito is wired in config (`COGNITO_USER_POOL_ID`) for future migration.

### Why Twilio sandbox instead of Meta WhatsApp Business API
Twilio sandbox = instant setup, no Meta approval needed.
Production migration path: apply for Meta WhatsApp Business API number.

## WhatsApp flow
```
User sends WhatsApp message (text or voice)
→ Twilio receives and POSTs to: 
  https://api.cortexni.hushsecurity.co/api/v1/webhook/whatsapp
→ Signature validation (Twilio auth token)
→ User lookup by WhatsApp number
→ If voice: download OGG → ffmpeg → MP3 → Whisper → text
→ Claude extracts: title, priority, due_date, tags
→ Save to PostgreSQL tasks table
→ Reply via TwiML: "✅ Task created! ..."
→ Task appears in dashboard
```

## Database schema
```sql
users (id, email, hashed_password, full_name, whatsapp_number, is_active)
tasks (id, user_id, title, description, raw_input, status, priority, source, due_date, tags, ai_metadata)

-- Enums
taskstatus: planned, in_process, done, archived
taskpriority: low, medium, high, urgent
tasksource: whatsapp, web, api
```

## Known issues / TODOs
- [ ] Voice messages: ffmpeg OGG conversion sometimes fails — investigate
- [ ] No password reset flow — users need DB access to reset
- [ ] Twilio sandbox → production Business API migration
- [ ] CloudWatch logging setup incomplete
- [ ] No email notifications
- [ ] No task due date reminders
- [ ] WhatsApp image messages not supported

## Repository
```
github.com/tomer913/cortexni (private)
Branch: main
```

## Contacts
- Project: CortexNI
- Company: Hush Security
- Started: May 2026
