# Skill: CORS + 500 Error Debugging

## What this solves
Browser shows a CORS error but the real problem is a server 500 error. This skill teaches you to find the real error and fix CORS properly.

## When to use
- Browser console shows "No Access-Control-Allow-Origin header"
- API works with curl but not from the browser
- Getting "Failed to fetch" errors

## When NOT to use
- You've confirmed CORS headers ARE present → different issue

## The Pattern

### Key insight
**A 500 server error causes CORS headers to not be sent, making the browser report a CORS error. Always check server logs first.**

```
Browser sees: CORS error ← misleading
Real error:   500 Internal Server Error ← check logs
```

### Step 1 — Verify if it's really CORS
```bash
# Test preflight request directly
curl -v -X OPTIONS https://api.yourdomain.com/api/v1/endpoint \
  -H "Origin: https://yourdomain.com" \
  -H "Access-Control-Request-Method: POST" 2>&1 | grep -i "access-control"

# Expected output if CORS is working:
# access-control-allow-origin: https://yourdomain.com
# access-control-allow-methods: DELETE, GET, HEAD, OPTIONS, PATCH, POST, PUT
# access-control-allow-credentials: true
```

### Step 2 — Check server logs for real error
```bash
# Kubernetes
kubectl logs -n myapp -l app=myapp --tail=200 | grep -A 30 "500\|ERROR\|Exception"

# Or stream live while reproducing:
kubectl logs -n myapp -l app=myapp -f
```

### Step 3 — Test endpoint with curl (bypasses browser CORS)
```bash
TOKEN=$(curl -s -X POST https://api.yourdomain.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"password"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

curl -X POST https://api.yourdomain.com/api/v1/endpoint \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"key": "value"}'
```

### Fix 1 — Hardcode CORS origins (most reliable)
```python
# main.py — hardcode origins, don't read from env var
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://yourdomain.com",
        "http://localhost:3000"
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### Fix 2 — Global exception handler returns CORS headers on 500
```python
from fastapi.responses import JSONResponse

@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    return JSONResponse(
        status_code=500,
        content={"detail": str(exc)},
        headers={
            "Access-Control-Allow-Origin": request.headers.get("origin", "*"),
            "Access-Control-Allow-Credentials": "true",
        }
    )
```

### Fix 3 — Browser cache issue (CORS errors are cached)
```
1. Open DevTools → Network tab → right-click → Clear browser cache
2. Or test in a fresh Incognito window
3. Or hard refresh: Cmd+Shift+R (Mac) / Ctrl+Shift+R (Windows)
```

## Debugging checklist
```
□ Check server logs for real error first
□ curl the endpoint directly to bypass browser
□ Test preflight OPTIONS request
□ Check if CORS middleware is added BEFORE other middleware
□ Verify allow_origins includes the exact origin (including https://)
□ Try incognito window to rule out browser cache
□ Check if error only happens on specific endpoints
```

## Common mistakes
- Reading `ALLOWED_ORIGINS` from env var that's empty/wrong
- CORS middleware added AFTER other middleware that's catching errors
- `allow_origins=["*"]` with `allow_credentials=True` → not allowed by browsers
- Origin mismatch: `https://www.domain.com` ≠ `https://domain.com`

## Related Skills
- [fastapi-sqlalchemy.md](fastapi-sqlalchemy.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
