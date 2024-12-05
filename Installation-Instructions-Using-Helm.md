1. Download autopilot-dashboard repo
2. Enter the app folder in the autopilot-dashboard repo
3. Run “helm install autopilot-dashboard ./autopilot-dashboard”
4. Run “kubectl get pods” to find the name of the pod
5. Run “kubectl port-forward pod/$POD_NAME 8080:8080 to forward the container image of the Autopilot Dashboard to your localhost.
