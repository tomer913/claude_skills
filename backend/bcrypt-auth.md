# Skill: Stable bcrypt Password Hashing

## What this solves
Password hashing and verification that stays consistent across deployments and doesn't break existing user passwords.

## When to use
- Any user authentication system
- Storing passwords in a database

## When NOT to use
- Using a managed auth service (Cognito, Auth0) → they handle hashing
- API-only app with no user passwords

## Stack / Dependencies
```
bcrypt==4.0.1
# DO NOT use passlib — it conflicts with bcrypt 4.x
```

## The Pattern

### security.py — the only bcrypt code you need
```python
import bcrypt as _bcrypt  # alias to avoid shadowing

def hash_password(password: str) -> str:
    salt = _bcrypt.gensalt()
    hashed = _bcrypt.hashpw(password.encode('utf-8'), salt)
    return hashed.decode('utf-8')

def verify_password(plain: str, hashed: str) -> bool:
    try:
        return _bcrypt.checkpw(
            plain.encode('utf-8'),
            hashed.encode('utf-8')
        )
    except Exception:
        return False  # handles corrupted/legacy hashes gracefully

def create_access_token(subject: str, expires_delta: timedelta | None = None) -> str:
    expire = datetime.now(timezone.utc) + (
        expires_delta or timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    )
    return jwt.encode({"exp": expire, "sub": str(subject)}, SECRET_KEY, algorithm="HS256")

def verify_token(token: str) -> dict | None:
    try:
        return jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    except jwt.InvalidTokenError:
        return None
```

### Test endpoint to verify bcrypt works after deployment
```python
# Add to main.py temporarily — remove after confirming
@app.get("/test-bcrypt")
async def test_bcrypt():
    from app.core.security import hash_password, verify_password
    hashed = hash_password("testpass")
    return {
        "correct_password_works": verify_password("testpass", hashed),
        "wrong_password_fails": not verify_password("wrongpass", hashed),
        "hash_prefix": hashed[:10]  # should start with $2b$
    }
```

### Manually reset a user password (emergency fix)
```bash
# Generate hash locally
pip3 install bcrypt --break-system-packages
python3 -c "import bcrypt; print(bcrypt.hashpw('NewPassword123'.encode(), bcrypt.gensalt()).decode())"

# Update in DB (TablePlus or psql)
UPDATE users SET hashed_password = 'PASTE_HASH_HERE' WHERE email = 'user@example.com';
```

## Lessons Learned
- **Never mix passlib and raw bcrypt** — passlib 1.7.4 conflicts with bcrypt 4.x. Pick one. We use raw bcrypt.
- **passlib error is misleading** — `error reading bcrypt version` and `module 'bcrypt' has no attribute '__about__'` means passlib can't find bcrypt internals. Solution: remove passlib entirely.
- **Passwords break on deployment if implementations change** — once you pick raw bcrypt, never go back to passlib. Existing hashes will be incompatible.
- **Import as `_bcrypt`** — avoids accidental shadowing by local variables named `bcrypt`
- **try/except in verify_password** — prevents crashes on corrupted legacy hashes, just returns False
- **Valid bcrypt hashes start with `$2b$`** — use this to verify hashes in DB are correct format

## Related Skills
- [fastapi-sqlalchemy.md](fastapi-sqlalchemy.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
