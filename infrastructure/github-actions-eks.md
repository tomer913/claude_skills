# Skill: GitHub Actions CI/CD for EKS

## What this solves
Automatically build Docker images, push to ECR, and deploy to EKS on every push to main — with zero-downtime rolling deploys and automatic DB migrations.

## When to use
- Any app deployed to EKS
- Want auto-deploy on git push
- Need DB migrations to run automatically

## When NOT to use
- Manual deployments are fine → skip CI/CD for now
- Using a different CI provider → adapt the patterns

## Stack / Dependencies
- GitHub Actions
- AWS ECR
- kubectl
- eksctl

## The Pattern

### Full backend pipeline
```yaml
name: Backend CI/CD

on:
  push:
    branches: [main]
    paths: ['backend/**']

env:
  AWS_REGION: eu-west-3
  ECR_REPOSITORY: myapp-api
  EKS_CLUSTER: my-cluster
  K8S_NAMESPACE: myapp

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push image
        id: build-image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
                       -t $ECR_REGISTRY/$ECR_REPOSITORY:latest \
                       ./backend
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
          echo "image=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG" >> $GITHUB_OUTPUT

      - name: Update kubeconfig
        run: aws eks update-kubeconfig --region ${{ env.AWS_REGION }} --name ${{ env.EKS_CLUSTER }}

      - name: Apply k8s manifests
        run: kubectl apply -f k8s/

      - name: Pause HPA during rollout
        run: |
          kubectl patch hpa myapp-hpa -n ${{ env.K8S_NAMESPACE }} \
            --patch '{"spec":{"minReplicas":1,"maxReplicas":1}}'

      - name: Update deployment image
        env:
          IMAGE: ${{ steps.build-image.outputs.image }}
        run: |
          kubectl set image deployment/myapp-api \
            api=$IMAGE -n ${{ env.K8S_NAMESPACE }}

      - name: Wait for rollout
        run: |
          kubectl rollout status deployment/myapp-api \
            -n ${{ env.K8S_NAMESPACE }} --timeout=300s

      - name: Resume HPA
        run: |
          kubectl patch hpa myapp-hpa -n ${{ env.K8S_NAMESPACE }} \
            --patch '{"spec":{"minReplicas":1,"maxReplicas":3}}'

      - name: Run DB migrations
        env:
          IMAGE: ${{ steps.build-image.outputs.image }}
        run: |
          kubectl run alembic-migrate \
            --image=$IMAGE \
            --restart=Never --rm --attach \
            -n ${{ env.K8S_NAMESPACE }} \
            --overrides='{
              "spec": {
                "containers": [{
                  "name": "migrate",
                  "image": "'$IMAGE'",
                  "command": ["alembic", "upgrade", "head"],
                  "envFrom": [
                    {"configMapRef": {"name": "myapp-config"}},
                    {"secretRef": {"name": "myapp-secrets"}}
                  ]
                }]
              }
            }'
```

### Required GitHub secrets
```
AWS_ACCESS_KEY_ID      → IAM user access key
AWS_SECRET_ACCESS_KEY  → IAM user secret key
```

### Required IAM permissions for GitHub Actions user
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": "ecr:*", "Resource": "*"},
    {"Effect": "Allow", "Action": "eks:*", "Resource": "*"},
    {"Effect": "Allow", "Action": "ec2:*", "Resource": "*"}
  ]
}
```

## Lessons Learned
- **HPA must be paused during rollout** — HPA scaling up mid-rollout causes timeout. Always pause → deploy → resume.
- **Use 300s timeout not 120s** — 120s is too short when HPA is involved
- **`--timeout=300s` on rollout status** — default has no timeout, will hang forever if something is wrong
- **Migrations as one-off pod** — never run migrations in the app startup, always as a separate job
- **Path filters matter** — use `paths: ['backend/**']` so frontend changes don't trigger backend pipeline
- **`--overrides` JSON for env injection** — `--env-from` flag doesn't exist on `kubectl run`, use `--overrides` with full JSON spec

## Related Skills
- [eks-deployment.md](eks-deployment.md)
- [aws-secrets-manager.md](aws-secrets-manager.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
