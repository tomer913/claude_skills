# Skill: AWS Secrets Manager + External Secrets Operator

## What this solves
Managing Kubernetes secrets without ever running `kubectl patch secret` manually. Secrets live in AWS Secrets Manager and sync automatically to all pods.

## When to use
- Production Kubernetes app with sensitive credentials
- Multiple team members need to update secrets safely
- Want audit trail of secret changes
- Need secrets to sync across pod restarts automatically

## When NOT to use
- Development/local environment → use .env files
- Simple single-pod app → kubectl secret is fine
- Non-AWS infrastructure → use Vault or similar

## Stack / Dependencies
- AWS Secrets Manager
- External Secrets Operator (via Helm)
- eksctl (for IAM service account)

## The Pattern

### Step 1 — Create secret in AWS Secrets Manager
```bash
aws secretsmanager create-secret \
  --name myapp/production \
  --region eu-west-3 \
  --secret-string '{
    "DATABASE_URL": "postgresql+asyncpg://user:pass@host:5432/db",
    "SECRET_KEY": "your-secret-key",
    "ANTHROPIC_API_KEY": "sk-ant-...",
    "OPENAI_API_KEY": "sk-..."
  }'
```

### Step 2 — Install External Secrets Operator
```bash
helm repo add external-secrets https://charts.external-secrets.io
helm repo update
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets --create-namespace --wait
```

### Step 3 — Create IAM policy
```bash
aws iam create-policy \
  --policy-name MyAppSecretsPolicy \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:REGION:ACCOUNT:secret:myapp/*"
    }]
  }'
```

### Step 4 — Create IAM service account
```bash
eksctl create iamserviceaccount \
  --name external-secrets-sa \
  --namespace external-secrets \
  --cluster my-cluster \
  --region eu-west-3 \
  --attach-policy-arn arn:aws:iam::ACCOUNT:policy/MyAppSecretsPolicy \
  --approve \
  --override-existing-serviceaccounts
```

### Step 5 — Create ClusterSecretStore + ExternalSecret
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: eu-west-3
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets-sa
            namespace: external-secrets
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: myapp-secrets
  namespace: myapp
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: myapp-secrets
    creationPolicy: Owner
  dataFrom:
    - extract:
        key: myapp/production
```

### Step 6 — Helper script for updating secrets
```bash
#!/bin/bash
# scripts/update-secret.sh
# Usage: ./scripts/update-secret.sh KEY VALUE

KEY=$1
VALUE=$2
SECRET_ID="myapp/production"
REGION="eu-west-3"

if [ -z "$KEY" ] || [ -z "$VALUE" ]; then
  echo "Usage: $0 KEY VALUE"
  exit 1
fi

CURRENT=$(aws secretsmanager get-secret-value \
  --secret-id $SECRET_ID \
  --region $REGION \
  --query SecretString \
  --output text)

UPDATED=$(echo $CURRENT | python3 -c "
import sys, json
data = json.load(sys.stdin)
data['$KEY'] = '$VALUE'
print(json.dumps(data))
")

aws secretsmanager update-secret \
  --secret-id $SECRET_ID \
  --region $REGION \
  --secret-string "$UPDATED"

echo "✅ Updated $KEY in AWS Secrets Manager"
echo "🔄 Force sync now:"
echo "   kubectl annotate externalsecret myapp-secrets -n myapp force-sync=\$(date +%s) --overwrite"
echo "   kubectl rollout restart deployment/myapp -n myapp"
```

### Step 7 — Force immediate sync
```bash
kubectl annotate externalsecret myapp-secrets \
  -n myapp \
  force-sync=$(date +%s) --overwrite

kubectl rollout restart deployment/myapp -n myapp
```

## Lessons Learned
- **Secrets sync every 1h by default** — use force-sync annotation for immediate updates
- **creationPolicy: Owner** means ESO manages the K8s secret lifecycle — don't manually edit it
- **IAM service account must be in external-secrets namespace** — not your app namespace
- **Secret name in AWS must end with -** followed by 6 chars if auto-generated — use explicit names like `myapp/production`
- **After updating secret, pods need restart** — secrets are injected at pod start, not live-reloaded

## Related Skills
- [eks-deployment.md](eks-deployment.md) — The deployment this secures
- [github-actions-eks.md](github-actions-eks.md) — CI/CD that uses these secrets

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
