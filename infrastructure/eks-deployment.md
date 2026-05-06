# Skill: Docker + EKS Production Deployment

## What this solves
Deploying a containerized app to AWS EKS with ALB ingress, health checks, autoscaling, and zero-downtime rolling deploys.

## When to use
- Deploying any Docker container to AWS
- Need auto-scaling (HPA)
- Need HTTPS with ACM certificates
- Multiple services behind one ALB
- Kubernetes is a requirement

## When NOT to use
- Simple single-service app → use AWS App Runner (if available) or ECS
- Static frontend only → use S3 + CloudFront
- No Kubernetes requirement → ECS Fargate is simpler

## Stack / Dependencies
- AWS EKS Auto Mode
- AWS Load Balancer Controller
- eksctl
- helm
- kubectl

## The Pattern

### Step 1 — Create EKS cluster
```bash
eksctl create cluster \
  --name my-cluster \
  --region eu-west-3 \
  --version 1.31 \
  --nodegroup-name standard-workers \
  --node-type t3.small \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 5 \
  --managed
```

### Step 2 — Install AWS Load Balancer Controller
```bash
# Create IAM policy
curl -o iam-policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam-policy.json

# Create service account
eksctl create iamserviceaccount \
  --cluster=my-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --attach-policy-arn=arn:aws:iam::ACCOUNT:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve

# Install via Helm
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

### Step 3 — Production Dockerfile
```dockerfile
FROM python:3.12-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends curl ffmpeg \
    && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --upgrade pip && pip install -r requirements.txt
COPY . .
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser
USER appuser
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

### Step 4 — Deployment manifest
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: api
          image: ECR_URI/myapp:latest
          ports:
            - containerPort: 8000
          envFrom:
            - configMapRef:
                name: myapp-config
            - secretRef:
                name: myapp-secrets
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            periodSeconds: 20
          readinessProbe:
            httpGet:
              path: /ready
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 10
            timeoutSeconds: 5  # IMPORTANT: default 1s too short for DB connections
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
```

### Step 5 — ALB Ingress for multiple domains
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  namespace: myapp
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: "ARN1,ARN2"  # comma-separated for multiple certs
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/success-codes: "200,301,302"  # include redirects for frontend
spec:
  rules:
    - host: api.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80
    - host: app.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

### Step 6 — HorizontalPodAutoscaler
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
  namespace: myapp
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 1
  maxReplicas: 3  # Keep low in development
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

## Lessons Learned

- **HPA interferes with rollouts** — always pause HPA before deploying, resume after. Otherwise HPA scales up mid-rollout causing timeouts.
- **readinessProbe timeoutSeconds defaults to 1s** — too short for DB connection checks. Set to 5s minimum.
- **RDS and EKS may be in different VPCs** — requires VPC peering + DNS resolution enabled on both sides + security group rules for port 5432.
- **ALB certificate-arn supports multiple certs** — comma-separate them for multi-domain setups.
- **success-codes must include 301,302** — frontend Next.js returns redirects, ALB marks pods unhealthy without this.
- **ALB creation takes 2-3 minutes** — don't panic if ingress ADDRESS is empty right after applying.
- **EKS cluster creation takes 15-20 minutes** — plan accordingly.

## Related Skills
- [github-actions-eks.md](github-actions-eks.md) — CI/CD pipeline for this deployment
- [aws-secrets-manager.md](aws-secrets-manager.md) — Secret management for pods
- [rds-tunnel.md](../debugging/rds-tunnel.md) — Accessing private RDS

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
