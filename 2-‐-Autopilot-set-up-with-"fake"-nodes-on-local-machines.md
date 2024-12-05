The following setup is necessary because the Autopilot daemon is configured to work only when there is a GPU present. The following steps are to bypass this requirement, such that Autopilot can run on these created fake nodes.

After installing Autopilot, follow these steps: 

1. 

      helm uninstall autopilot

   * https://helm.sh/docs/intro/install/

2. 

      helm install autopilot autopilot/autopilot --namespace=default

   Or: 

      helm upgrade autopilot autopilot/autopilot --install --namespace=default \ --set serviceMonitor.enabled=false

   if installation fails try:
 
      kubectl apply -f

   * https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/v0.49.0/bundle.yaml

   For: WARNING: Kubernetes configuration file is world-readable. This is insecure.

      chmod 600 ~/.kube/config


3. Copy+paste and enter the following into the terminal:
   
   3.1

         kubectl patch daemonset autopilot -n autopilot --patch '{"spec": {"template": {"spec": {"nodeSelector": null}}}}'

   3.2

       kubectl patch daemonset autopilot -n autopilot --patch '{
       "spec": {
       "template": {
       "spec": {
         "initContainers": [{
          "name": "device-plugin-validation",
          "securityContext": {
            "runAsNonRoot": false
             }
           }]
          }
         }
        }
       }'

   3.3

       kubectl patch daemonset autopilot -n autopilot --patch '{
        "spec": {
          "template": {
            "spec": {
              "containers": [{
                 "name": "autopilot",
                "securityContext": {
                  "runAsNonRoot": false
                }
              }]
            }
          }
        }
       }'


   3.4
 
       kubectl patch daemonset autopilot -n autopilot --patch '{
        "spec": {
          "template": {
            "spec": {
              "initContainers": null
            }
          }
        }
       }'

   3.5

       kubectl patch daemonset autopilot -n autopilot --patch '{
        "spec": {
          "template": {
           "spec": {
              "containers": [{
               "name": "autopilot",
                "command": [
                  "sh",
                  "-c",
                  "iperf3 -s -p 6310 -D; /usr/local/bin/autopilot --port 3333 --loglevel=2 --bw 4 --w 1 --intrusive-check-timer 4"
                ]
              }]
            }
          }
         }
       }'

   3.6

       kubectl patch daemonset autopilot -n autopilot --type='json' -p='[
       {
          "op": "replace",
          "path": "/spec/template/spec/containers/0/livenessProbe",
          "value": {
           "exec": {
             "command": ["sh", "-c", "echo Liveness check passed"]
            },
            "initialDelaySeconds": 15,
            "periodSeconds": 120
          }
        },
        {
          "op": "replace",
          "path": "/spec/template/spec/containers/0/readinessProbe",
          "value": {
            "exec": {
              "command": ["sh", "-c", "echo Readiness check passed"]
             },
            "initialDelaySeconds": 15,
            "periodSeconds": 120
          }
        }
       ]'


After doing the steps above, do the following to observe the status of pods/created fake nodes and manually querying the Autopilot services:

4. 
 
      kubectl get pods -n autopilot

This will give the following. It takes a while for it to stabilize. After stabilization (Status will be Running and Ready 1/1), we can then manually query autopilot service: 
![kubectl get pods](https://github.com/EC528-Fall-2024/autopilot-dashboard/blob/main/images/example_kubectl_get_pods.png)


5. Set up forward connection:

         kubectl port-forward service/autopilot-healthchecks 3333:3333 -n autopilot

   It will say -> Forwarding from 127.0.0.1:3333 -> 3333

6. Set up proxy

         kubectl proxy

7. In a new terminal, do the following query to health checks:

         curl "http://localhost:3333/status?check=pciebw&host=<name-of-your-node(s)>"

   e.g.
   curl "http://localhost:3333/status?check=pciebw&host=autopilot-cluster1-worker"


Output looks like the following. It shows health checks failing. It is expected because these fake nodes do not contain GPU:
![health check on fake nodes](https://github.com/EC528-Fall-2024/autopilot-dashboard/blob/main/images/example_healthcheck_fake_nodes.png)
