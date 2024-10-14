In this how-to we'll deploy starter application on Minikube. Furthermore this setup is useful as an all around playground for understanding, developing and operating micro-services against Kubernetes. 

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

If you haven't already, install Terraform. It's used to managed the deployment of the service(s) in this repo.

```
brew install terraform
```

#### Start Minikube

Due to the limitations of [Docker Desktop for Mac](https://docs.docker.com/desktop/mac/networking/#known-limitations-use-cases-and-workarounds) you cannot see a `docker0` interface on the host. This interface is actually within the virtual machine. 

1. Run `minikube start --kubernetes-version=latest --memory=4096 --driver=docker --container-runtime=docker --alsologtostderr`. 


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

4. Last, we'll setup the Minikube dashboard, which is a useful UI for checking in on everything Minikube. Run `minikube addons enable dashboard`. On completion you should see output like this,

    ```
    🌟  The 'dashboard' addon is enabled
    ```

For more on Minikube checkout the [Minikube Handbook](https://minikube.sigs.k8s.io/docs/handbook/)


#### Setting Up Ingress

We'll set up the [ingress controller for Minikube](https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/) with ngnix which will allow is to access services from the host, outside Minikube, by providing hostnames and running only `minikube tunnel`. If we don't setup the ingress, we need to run the `minikube service` command for each service we want to externally access. And that's a little cumbersome, but a tradeoff I've decided to make. 

1. Run `minikube addons enable ingress`. Let the command run for about thirty seceonds.

2. Next, validate the status of the setup by running `kubectl get pods -n ingress-nginx`. On completion you should see output like this,

```
NAME                                        READY   STATUS      RESTARTS   AGE
ingress-nginx-admission-create-lh7ff        0/1     Completed   0          44s
ingress-nginx-admission-patch-v47rs         0/1     Completed   1          44s
ingress-nginx-controller-7c6974c4d8-s6hnv   1/1     Running     0          44s
```
#### Using Ingress for Dashboard Access

The most common way to access the dashboard is by running the command `minikube dashboard`. However we can setup an ingress controller to have a consistent and short hostname. In a terminal

1. From the project root run `terraform -chdir=infra apply -auto-approve`

2. Next, add a hostname

```
sudo bash -c 'echo "127.0.0.1 dashboard.minikube" >> /etc/hosts'
```
3. In terminal window run `minikube tunnel`

4. Lastly, browse to http://dashboard.minikube and et voilà!

#### Deploy the Service

And finally, what we've all been waiting for. Let's see our service in action on Minikube.

1. Run `./gradlew jibBuildDocker;minikube image load ktor-starter-app:latest`. This loads our service image into the Minikube image registry.

2. From the project root run `terraform -chdir=app/deploy apply -auto-approve`

3. Append the hostname of the service to the `/etc/hosts` file by running,

```
sudo bash -c 'echo "127.0.0.1 ktor-starter-app.minikube" >> /etc/hosts'
```

4. If the tunnel isn't already running, go ahead and start it by executing `minikube tunnel`

5. Finally, [browse to the service](http://ktor-starter-app.minikube) and et voilà! You should see "Hello, world!"


## Cleaning Up

If you'd like to purge everything run,

```
minikube stop
minikube delete --all --purge
```

## References

* https://minikube.sigs.k8s.io/docs/handbook/
* [Pushing images to Minikube](https://minikube.sigs.k8s.io/docs/handbook/pushing/#1-pushing-directly-to-the-in-cluster-docker-daemon-docker-env)
* [Set up Ingress on Minikube](https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/)
