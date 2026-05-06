# kubectl Quick Reference

Common commands for managing apps on Kubernetes. Replace `myapp` with your namespace and app name.

---

## Pods

```bash
# List all pods
kubectl get pods -n myapp

# Watch pods (live)
kubectl get pods -n myapp -w

# Describe pod (events, errors)
kubectl describe pod POD_NAME -n myapp

# Exec into pod
kubectl exec -it POD_NAME -n myapp -- /bin/sh

# Exec one-liner (no shell)
kubectl exec -n myapp \
  $(kubectl get pod -n myapp -l app=myapp -o jsonpath='{.items[0].metadata.name}') \
  -- python3 -c "import os; print(os.getenv('MY_VAR'))"
```

## Logs

```bash
# Last 50 lines
kubectl logs -n myapp -l app=myapp --tail=50

# Live streaming
kubectl logs -n myapp -l app=myapp -f

# Previous crashed pod
kubectl logs -n myapp -l app=myapp --previous

# Filter for errors
kubectl logs -n myapp -l app=myapp --tail=200 | grep -i "error\|exception\|500"

# Get logs around a specific request
kubectl logs -n myapp -l app=myapp --tail=200 | grep -A 30 "POST /api/v1/endpoint"
```

## Deployments

```bash
# Restart all pods (picks up new secrets/config)
kubectl rollout restart deployment/myapp -n myapp

# Watch rollout progress
kubectl rollout status deployment/myapp -n myapp

# Scale manually
kubectl scale deployment/myapp -n myapp --replicas=2

# Update image
kubectl set image deployment/myapp container=NEW_IMAGE -n myapp

# Rollback to previous version
kubectl rollout undo deployment/myapp -n myapp
```

## Secrets

```bash
# View all secret keys (not values)
kubectl get secret myapp-secrets -n myapp -o jsonpath='{.data}' | python3 -c "import sys,json; [print(k) for k in json.load(sys.stdin).keys()]"

# View specific secret value
kubectl get secret myapp-secrets -n myapp -o jsonpath='{.data.KEY_NAME}' | base64 -d

# Update single secret value
kubectl patch secret myapp-secrets -n myapp --type='json' \
  -p='[{"op":"replace","path":"/data/KEY_NAME","value":"'$(echo -n "new_value" | base64)'"}]'

# Create secret from scratch
kubectl create secret generic myapp-secrets \
  --namespace myapp \
  --from-literal=KEY1="value1" \
  --from-literal=KEY2="value2"
```

## ConfigMaps

```bash
# View configmap
kubectl get configmap myapp-config -n myapp -o yaml

# Update single value
kubectl patch configmap myapp-config -n myapp \
  --patch '{"data":{"KEY":"new_value"}}'
```

## HPA (Autoscaling)

```bash
# View HPA status
kubectl get hpa -n myapp

# Pause HPA (set min=max=1)
kubectl patch hpa myapp-hpa -n myapp \
  --patch '{"spec":{"minReplicas":1,"maxReplicas":1}}'

# Resume HPA
kubectl patch hpa myapp-hpa -n myapp \
  --patch '{"spec":{"minReplicas":1,"maxReplicas":3}}'
```

## Ingress

```bash
# View ingress and ALB address
kubectl get ingress -n myapp

# Get ALB hostname
kubectl get ingress -n myapp \
  -o jsonpath='{.items[0].status.loadBalancer.ingress[0].hostname}'
```

## External Secrets

```bash
# Check sync status
kubectl get externalsecret -n myapp

# Force immediate sync
kubectl annotate externalsecret myapp-secrets -n myapp \
  force-sync=$(date +%s) --overwrite
```

## Namespace

```bash
# View everything in namespace
kubectl get all -n myapp

# Delete stuck pod
kubectl delete pod POD_NAME -n myapp --force --grace-period=0
```

## One-off Jobs (e.g. DB migrations)

```bash
kubectl run migration-job \
  --image=YOUR_IMAGE \
  --restart=Never \
  --rm \
  --attach \
  -n myapp \
  --overrides='{
    "spec": {
      "containers": [{
        "name": "migrate",
        "image": "YOUR_IMAGE",
        "command": ["alembic", "upgrade", "head"],
        "envFrom": [
          {"configMapRef": {"name": "myapp-config"}},
          {"secretRef": {"name": "myapp-secrets"}}
        ]
      }]
    }
  }'
```

## Useful one-liners

```bash
# Get first pod name
kubectl get pod -n myapp -l app=myapp -o jsonpath='{.items[0].metadata.name}'

# Check env var in running pod
kubectl exec -n myapp \
  $(kubectl get pod -n myapp -l app=myapp -o jsonpath='{.items[0].metadata.name}') \
  -- printenv | grep MY_VAR

# Copy file from pod
kubectl cp myapp/POD_NAME:/app/file.txt ./local-file.txt

# Port forward a service
kubectl port-forward svc/myapp-service 8080:80 -n myapp
```
