In this how-to we'll deploy starter application on Minikube. Furthermore this setup is useful as an all around playground for understanding, developing and operating micro-services against Kubernetes. 

## Pre-requisites
This setup was developed on Apple Silicon running **Sonoma 14.4.1**. As a results some steps may be different if you're running on an Intel Mac still.


#### Resources
For Minikube itself we'll need,

* 2 CPUs or more (default)
* 4GB of free memory. The default it 2GB.
* 20GB of free disk space (default)

However given everything we'll be doing this is a fairly memory intensive setup. I'd recommend no less than 32GB of RAM. 


#### Install Minikube & Terrafrom
We'll be running everything on MiniKube so let's get that installed.

```
brew install minikube
brew install kubernetes-cli
brew link --overwrite kubernetes-cli
```

If you haven't already, install Terraform. It's used to managed the deployment of the service(s) in this repo.

```
brew install terraform
```

#### Start Minikube

Due to the limitations of [Docker Desktop for Mac](https://docs.docker.com/desktop/mac/networking/#known-limitations-use-cases-and-workarounds) you cannot see a `docker0` interface on the host. This interface is actually within the virtual machine. 

1. Run `minikube start --kubernetes-version=latest --memory=4096 --alsologtostderr --v=2 --container-runtime=docker`. 


2. Next let's verify the cluster status by running `minikube status`. If everything went well you should see output similar to,
    ```
    minikube
    type: Control Plane
    host: Running
    kubelet: Running
    apiserver: Running
    kubeconfig: Configured
    ```

3. Run `minikube addons enable metrics-server`. While using running Minikube it's helpful to be generally aware what kind of resources the deployments are taking up. On completion you should see output like this,

   
    ```
    ▪ Using image k8s.gcr.io/metrics-server/metrics-server:v0.4.2
    🌟  The 'metrics-server' addon is enabled
    ```
For more on Minikube checkout the [Minikube Handbook](https://minikube.sigs.k8s.io/docs/handbook/)

#### Setting Up Ingress


