- **Create a Pod** using YAML (`kubectl apply`).
- **Check Pod status** with `kubectl get` and `kubectl describe`.
- **Debug Pods** using logs and exec into containers.
- **Expose Pods** with a Service to access them.
- **Delete Pods** when no longer needed.

# Create a Pod
kubectl apply -f pod.yaml

# Check Pods
kubectl get pods
kubectl describe pod <pod-name>

# View Logs
kubectl logs <pod-name>

# Exec into Pod
kubectl exec -it <pod-name> -- /bin/bash

# Expose Pod (create Service)
kubectl expose pod <pod-name> --type=NodePort --port=80

# Get Services
kubectl get svc

# Delete Pod
kubectl delete pod <pod-name>
