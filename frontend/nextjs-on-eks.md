# Skill: Next.js on EKS (instead of Amplify)

## What this solves
Deploying a Next.js app with full SSR support to EKS when Amplify doesn't work (monorepo, SSR limitations, platform restrictions).

## When to use
- Next.js App Router with server components
- Monorepo structure (frontend + backend together)
- Already have EKS cluster running
- Amplify's platform selection doesn't offer Web compute

## When NOT to use
- Simple static site → S3 + CloudFront is simpler
- No existing EKS cluster → Amplify Gen 2 with Web compute is easier
- Vercel is an option → it's the best Next.js hosting, zero config

## Stack / Dependencies
- Node.js 20
- Next.js 14+
- Docker
- AWS ECR

## The Pattern

### next.config.js — standalone output required
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',  // creates self-contained server in .next/standalone
  env: {
    NEXT_PUBLIC_API_URL: 'https://api.yourdomain.com',
  },
}
module.exports = nextConfig
```

### Dockerfile — multi-stage build
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install  # use npm install NOT npm ci (no lockfile needed)
COPY . .
ENV NEXT_PUBLIC_API_URL=https://api.yourdomain.com
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
ENV PORT=3000
CMD ["node", "server.js"]
```

### Kubernetes Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-frontend
  namespace: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp-frontend
  template:
    metadata:
      labels:
        app: myapp-frontend
    spec:
      containers:
        - name: frontend
          image: ECR_URI/myapp-frontend:latest
          ports:
            - containerPort: 3000
          env:
            - name: NEXT_PUBLIC_API_URL
              value: "https://api.yourdomain.com"
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          livenessProbe:
            httpGet:
              path: /
              port: 3000
            initialDelaySeconds: 15
          readinessProbe:
            httpGet:
              path: /
              port: 3000
            initialDelaySeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-frontend
  namespace: myapp
spec:
  selector:
    app: myapp-frontend
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP
```

### ALB Ingress — add frontend host rule
```yaml
# Add to existing ingress alongside backend
- host: app.yourdomain.com
  http:
    paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: myapp-frontend
            port:
              number: 80

# IMPORTANT: success-codes must include redirects
alb.ingress.kubernetes.io/success-codes: "200,301,302"
```

### ACM Certificate — must cover frontend domain
```bash
# Request cert that covers both domains
aws acm request-certificate \
  --domain-name app.yourdomain.com \
  --subject-alternative-names api.yourdomain.com \
  --validation-method DNS \
  --region eu-west-3

# Add both cert ARNs to ingress (comma-separated)
alb.ingress.kubernetes.io/certificate-arn: "ARN1,ARN2"
```

## Lessons Learned
- **`output: standalone` is required** — without it the Docker image can't run Next.js
- **`npm install` not `npm ci`** — `npm ci` requires package-lock.json. Generate it first or use `npm install`
- **Copy `.next/static` separately** — standalone output doesn't include static files
- **ALB health check needs 301/302** — Next.js root redirects, ALB marks pod unhealthy without success-codes override
- **Certificate must cover frontend domain** — separate cert or SAN on existing cert
- **Amplify Web platform = static only** — if you create Amplify app without SSR option, it's stuck. Delete and recreate, or use EKS.
- **Monorepo checkbox in Amplify hides SSR option** — don't check monorepo in Amplify if you need SSR

## Related Skills
- [eks-deployment.md](../infrastructure/eks-deployment.md)
- [github-actions-eks.md](../infrastructure/github-actions-eks.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
