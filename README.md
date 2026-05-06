# Hush Security — Claude Skills Library

A curated collection of battle-tested patterns and reusable skills for building production apps with Claude Code.

Each skill is a standalone file you can upload to Claude at the start of a new project.

---

## How to use

**Starting a new project:**
1. Identify which skills apply
2. Upload those files to Claude
3. Say: "Please follow our company's standard patterns from these skill files"

**Adding a new skill:**
- Copy `TEMPLATE.md` 
- Fill in the pattern
- Submit a PR

---

## Skill Index

### Infrastructure
| File | What it covers | Use when |
|---|---|---|
| [eks-deployment.md](infrastructure/eks-deployment.md) | Docker + EKS + ALB + HPA | Deploying any containerized app to AWS EKS |
| [aws-secrets-manager.md](infrastructure/aws-secrets-manager.md) | Secrets Manager + External Secrets Operator | Managing secrets in Kubernetes production |
| [rds-tunnel.md](infrastructure/rds-tunnel.md) | Accessing private RDS from local machine | Debugging DB without making RDS public |
| [github-actions-eks.md](infrastructure/github-actions-eks.md) | CI/CD pipeline for EKS with ECR | Auto-deploy on every git push |

### Backend
| File | What it covers | Use when |
|---|---|---|
| [fastapi-sqlalchemy.md](backend/fastapi-sqlalchemy.md) | FastAPI + SQLAlchemy 2 async + Alembic | Any Python REST API with PostgreSQL |
| [bcrypt-auth.md](backend/bcrypt-auth.md) | Stable bcrypt password hashing | Any user authentication system |
| [cors-debugging.md](backend/cors-debugging.md) | CORS + 500 error debugging | Browser shows CORS but real error is 500 |
| [ai-provider-agnostic.md](backend/ai-provider-agnostic.md) | Swappable AI provider pattern | Any app calling Anthropic/OpenAI |

### Integrations
| File | What it covers | Use when |
|---|---|---|
| [twilio-whatsapp.md](integrations/twilio-whatsapp.md) | WhatsApp webhook + signature validation | Receiving WhatsApp messages |
| [audio-transcription.md](integrations/audio-transcription.md) | OGG → MP3 → Whisper transcription | Processing voice messages from WhatsApp |

### Frontend
| File | What it covers | Use when |
|---|---|---|
| [nextjs-on-eks.md](frontend/nextjs-on-eks.md) | Next.js Docker + EKS (not Amplify) | SSR frontend that needs full Next.js features |
| [rtl-hebrew.md](frontend/rtl-hebrew.md) | Auto RTL detection + Hebrew font | Apps used in Israel or Arabic markets |
| [dnd-kit-kanban.md](frontend/dnd-kit-kanban.md) | Drag and drop kanban with optimistic updates | Any kanban or sortable list UI |

### Debugging
| File | What it covers | Use when |
|---|---|---|
| [kubectl-reference.md](debugging/kubectl-reference.md) | Common kubectl commands quick reference | Always — keep this handy |

### Projects
| File | What it covers |
|---|---|
| [projects/cortexni/architecture.md](projects/cortexni/architecture.md) | CortexNI system architecture and decisions |

---

## Skill template

See [TEMPLATE.md](TEMPLATE.md) for the standard format when adding new skills.
