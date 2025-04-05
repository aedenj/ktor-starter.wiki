In this how-to we'll deploy the Ktor service to Minikube using Terragrunt & Terraform. Furthermore this setup is a useful all-around playground for understanding, developing and operating micro-services against Kubernetes. 

## Pre-requisites
This setup was developed on Apple Silicon running **MacOs Sonoma 14.4.1** using the docker driver. This choice brings limitations because on [Docker Desktop for Mac](https://docs.docker.com/desktop/mac/networking/#known-limitations-use-cases-and-workarounds) you cannot see a docker0 interface on the host. This interface is actually within the virtual machine, which means the Minikube IP is not visible to the host. Because I prefer convenient hostnames for accessing services via Ingress this requires running `minikube tunnel` and modifying the `/etc/hosts` file. Well'll see this in action below. There are other setups one can explore that eliminate this, but I have yet to do that. 

#### Resources
For Minikube itself we'll need,
* Version: >= 1.33.0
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

If you haven't already, install Terraform and Terragrunt. It's used to managed the deployment of the service(s) in this repo.

```
brew install terraform
brew install terragrunt
```

#### Start Minikube


1. Run `make minikube-up`. This command will,
    * Set up a Minikube cluster meeting the specifications above.
    * Enable the following addons: `metrics-server, dashboard, default-storageclass, storage-provisioner, ingress`. 
    * Set up an ingress for the Kube dashboard at the hostname `dashboard.minikube`. There will be one more step
      to complete before accessing it by this hostname, which is explained below.
  
    Once the terraform setup is complete you should see the following lines in the log output, 

    ```
    ...
    ...
    14:02:28.670 STDOUT [cluster] terraform: minikube_cluster.docker: Creation complete after 1m8s [id=minikube]
    14:02:28.686 STDOUT [cluster] terraform:
    14:02:28.686 STDOUT [cluster] terraform: Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
    ...
    ...    
    14:02:29.175 STDOUT [setup] terraform: Plan: 1 to add, 0 to change, 0 to destroy.
    14:02:29.175 STDOUT [setup] terraform:
    14:02:29.217 STDOUT [setup] terraform: kubernetes_ingress_v1.dashboard_ingress: Creating...
    14:02:29.246 STDOUT [setup] terraform: kubernetes_ingress_v1.dashboard_ingress: Creation complete after 0s [id=kubernetes-dashboard/dashboard-ingress]
    ...
    ...
    ```
    
For more on Minikube checkout the [Minikube Handbook](https://minikube.sigs.k8s.io/docs/handbook/)


#### Using Ingress to Access the Dashboard

Above we setup the [ingress controller for Minikube](https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/) with ngnix which will allow us to access services from the host, outside Minikube, by adding hostnames to `/etc/hosts` and running only `minikube tunnel`. If we don't setup the ingress, we need to run the `minikube service` command for each service we want to externally access. I find the latter more cumbersome so here we setup the hostname and run the tunnel. 

The most common way to access the dashboard is by running the command `minikube dashboard`. However we can setup an ingress controller to have a consistent and short hostname. In a terminal run,

1. Add the hostname: `sudo bash -c 'echo "127.0.0.1 dashboard.minikube" >> /etc/hosts'`
2. Run the tunnel with `minikube tunnel`
3. Lastly, browse to http://dashboard.minikube and et voilà!

#### Deploy the Service

And finally, what we've all been waiting for. Let's see our service in action on Minikube.

1. From the project root run `make app-up`

2. Append the hostname of the service to the `/etc/hosts` file by running,

```
sudo bash -c 'echo "127.0.0.1 ktor-starter-app.minikube" >> /etc/hosts'
```

3. If the tunnel isn't already running, go ahead and start it by executing `minikube tunnel`

4. Finally, [browse to the service](http://ktor-starter-app.minikube) and et voilà! You should see "Hello, world!"

If you would like to destroy the app, just run `make app-down`

## Cleaning Up

If you'd like to purge everything in the Minikube cluster run,

```
make minikube-down
```

## References

* https://minikube.sigs.k8s.io/docs/handbook/
* [Pushing images to Minikube](https://minikube.sigs.k8s.io/docs/handbook/pushing/#1-pushing-directly-to-the-in-cluster-docker-daemon-docker-env)
* [Set up Ingress on Minikube](https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/)
