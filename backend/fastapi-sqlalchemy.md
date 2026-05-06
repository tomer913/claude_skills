# Skill: FastAPI + SQLAlchemy 2 Async Backend

## What this solves
Production-ready Python REST API with async PostgreSQL, proper layered architecture, and database migrations.

## When to use
- Building any Python REST API
- PostgreSQL database
- Need async performance
- Team wants clear separation of concerns

## When NOT to use
- Simple script or prototype → Flask or plain Python
- Non-relational data → MongoDB with Motor
- Serverless → consider AWS Lambda with Mangum

## Stack / Dependencies
```
fastapi==0.115.0
uvicorn[standard]==0.30.6
sqlalchemy[asyncio]==2.0.35
asyncpg==0.29.0
alembic==1.13.3
pydantic==2.9.2
pydantic-settings==2.5.2
```

## The Pattern

### Project structure
```
backend/app/
├── api/v1/endpoints/   # Route handlers — thin, no business logic
├── services/           # Business logic — orchestrates repos + external calls
├── repositories/       # DB queries only — no business logic
├── models/             # SQLAlchemy models
├── schemas/            # Pydantic request/response schemas
├── core/
│   ├── config.py       # Settings via pydantic-settings
│   ├── database.py     # Engine + session + Base
│   ├── security.py     # JWT + password hashing
│   └── dependencies.py # FastAPI dependencies (get_current_user etc)
└── main.py             # App entry point + middleware
```

### Database setup
```python
# core/database.py
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine, async_sessionmaker
from sqlalchemy.orm import DeclarativeBase

engine = create_async_engine(
    DATABASE_URL,
    pool_size=10,
    max_overflow=20,
    pool_pre_ping=True,  # reconnect on stale connections
    echo=DEBUG,
)
AsyncSessionLocal = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

class Base(DeclarativeBase):
    pass

async def get_db() -> AsyncSession:
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()
```

### Settings pattern
```python
# core/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    DATABASE_URL: str
    SECRET_KEY: str
    ENVIRONMENT: str = "development"
    
    class Config:
        env_file = ".env"
        case_sensitive = True

settings = Settings()
```

### Repository pattern (DB queries only)
```python
class TaskRepository:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_by_id(self, task_id: UUID, user_id: UUID) -> Task | None:
        result = await self.db.execute(
            select(Task).where(and_(Task.id == task_id, Task.user_id == user_id))
        )
        return result.scalar_one_or_none()

    async def create(self, task: Task) -> Task:
        self.db.add(task)
        await self.db.flush()
        await self.db.refresh(task)
        return task
```

### Service pattern (business logic)
```python
class TaskService:
    def __init__(self, db: AsyncSession):
        self.repo = TaskRepository(db)
        self.ai = get_ai_provider()

    async def create_from_text(self, text: str, user_id: UUID) -> Task:
        extracted = await self.ai.extract_task(text)
        task = Task(user_id=user_id, title=extracted.title, ...)
        return await self.repo.create(task)
```

### Endpoint pattern (thin layer)
```python
@router.post("/note", response_model=TaskResponse)
async def create_from_note(
    data: NoteInput,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    service = TaskService(db)
    task = await service.create_from_text(data.text, current_user.id)
    return TaskResponse.model_validate(task)
```

### Health + Readiness endpoints (required for K8s)
```python
@app.get("/health")
async def health_check():
    return {"status": "healthy", "version": settings.APP_VERSION}

@app.get("/ready")
async def readiness_check():
    try:
        async with AsyncSessionLocal() as session:
            await session.execute(text("SELECT 1"))
        return {"status": "ready"}
    except Exception as e:
        raise HTTPException(status_code=503, detail=f"DB not ready: {e}")
```

### Alembic async setup
```python
# alembic/env.py
from sqlalchemy.ext.asyncio import async_engine_from_config
from sqlalchemy.pool import NullPool

async def run_async_migrations():
    connectable = async_engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=NullPool,
    )
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)
    await connectable.dispose()
```

## Lessons Learned
- **Never put business logic in endpoints** — endpoints should be 5-10 lines max
- **Never put DB queries in services** — use repositories for all DB access
- **expire_on_commit=False** — required for async sessions, prevents lazy loading errors
- **pool_pre_ping=True** — prevents stale connection errors after DB restarts
- **flush() before refresh()** in repositories — gets the DB-generated ID/timestamps
- **Always import all models in alembic/env.py** — otherwise autogenerate misses tables

## Related Skills
- [bcrypt-auth.md](bcrypt-auth.md)
- [ai-provider-agnostic.md](ai-provider-agnostic.md)
- [github-actions-eks.md](../infrastructure/github-actions-eks.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
