### For Windows OS only:

1. Download **WSL** and make sure that Ubuntu terminal is working:

      https://ubuntu.com/desktop/wsl

2. Get Kubernetes running through Docker Desktop (enable Kubernetes on Docker Desktop)

3. Enable WSL integration on Docker Desktop/Kubernetes

   3.1 On WSL, make sure that default kubernetes cluster is accessible from docker desktop


*** 


### General tutorial for any OS unless specified:

**1. Download Docker Desktop**
    
   1.1 Make sure to verify your email address, otherwise Kubernetes will fail to start

   1.2 Go to settings > Kubernetes > Enable Kubernetes

   * At the bottom of docker desktop, status of Kubernetes will be shown

**2. Install and set up kubectl on macOS (Apple Silicon)**

         brew install kubectl

   2.2 Test to ensure version installed is the updated version 
   
         kubectl version

**3. Install Kind and create cluster with more than one nodes. By default, only one node will be created per cluster (this node acts as master control plane node, as well as a worker node). Hence, a a config yaml file is required to specify the creation of more than one nodes**

         brew install kind

   3.2 In any of your specified directory, have the following:
 
   kind-config.yaml and content: 

      kind: Cluster
      apiVersion: kind.x-k8s.io/v1alpha4
      nodes:
      - role: control-plane
      - role: worker
      - role: worker

   3.3 In any of your specified directory, have the following: 
	
      kind create cluster --name <your-cluster-name> --config ./kind-config.yaml

   e.g. kind create cluster --name autopilot-cluster1 --config ./kind-config.yaml

   3.4 Check status of created nodes:

      kubectl get nodes

   Output should look like the following:

   ![kubectl get nodes example](https://github.com/EC528-Fall-2024/autopilot-dashboard/blob/main/images/example_output_kubectl_get_nodes.png)

      
Now, please go to the following page to install Autopilot and bypass the requirement of needing to have a GPU to get the Autopilot services to run on the “fake” nodes + manually query Autopilot services: 2 - Autopilot set up with "fake" nodes on local machines	
