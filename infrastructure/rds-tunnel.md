# Skill: RDS Tunnel via kubectl

## What this solves
Accessing a private (non-public) RDS database from your local machine for debugging, without making the database publicly accessible.

## When to use
- RDS is private (no-publicly-accessible)
- Need to run queries, inspect data, or use TablePlus/DBeaver
- Temporary access for debugging

## When NOT to use
- RDS is already public → connect directly
- Need permanent access → set up a bastion host instead
- Production data access → use read replica

## Stack / Dependencies
- kubectl configured for your cluster
- TablePlus, DBeaver, or any PostgreSQL client

## The Pattern

### Step 1 — Create tunnel pod
```bash
kubectl run pg-tunnel \
  --image=alpine/socat \
  --restart=Never \
  -n myapp \
  --command -- socat TCP-LISTEN:5432,fork,reuseaddr \
  TCP:your-rds-endpoint.rds.amazonaws.com:5432
```

### Step 2 — Wait for pod to be Running
```bash
kubectl get pod pg-tunnel -n myapp -w
# Wait for STATUS = Running
```

### Step 3 — Port forward to local machine
```bash
# Keep this terminal open while using DB
kubectl port-forward pod/pg-tunnel 5432:5432 -n myapp
```

### Step 4 — Connect with TablePlus
```
Host:     127.0.0.1
Port:     5432
User:     your_db_user
Password: your_db_password
Database: your_db_name
```

### Step 5 — Cleanup when done
```bash
kubectl delete pod pg-tunnel -n myapp
```

## Lessons Learned
- **Port-forward fails if pod not Running** — always check pod status before port-forwarding
- **`alpine/socat` may take 10-15s to pull** — be patient on first run
- **socat needs `reuseaddr` flag** — without it the pod crashes immediately
- **Keep port-forward terminal open** — closing it kills the tunnel
- **One tunnel at a time** — if pod already exists, delete it first: `kubectl delete pod pg-tunnel -n myapp`
- **Don't forget to delete** — tunnel pods consume cluster resources

## Quick one-liner (create + wait + forward)
```bash
kubectl delete pod pg-tunnel -n myapp 2>/dev/null; \
kubectl run pg-tunnel --image=alpine/socat --restart=Never -n myapp \
  --command -- socat TCP-LISTEN:5432,fork,reuseaddr \
  TCP:YOUR_RDS_ENDPOINT:5432 && \
kubectl wait --for=condition=ready pod/pg-tunnel -n myapp --timeout=60s && \
kubectl port-forward pod/pg-tunnel 5432:5432 -n myapp
```

## Related Skills
- [eks-deployment.md](../infrastructure/eks-deployment.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
