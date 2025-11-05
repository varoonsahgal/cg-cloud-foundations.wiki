# Minikube startup
Run these 2 commands: 

```
minikube delete --all --purge
sudo rm -rf ~/.minikube ~/.kube
```

put in `password` for the password

Then restart fresh with a newer Kubernetes version:

```
minikube start --driver=docker --kubernetes-version=v1.30.0
```
Note that if this is your first time using Kubernetes on the VM, please run the command `minikube start` in order to start up Minikube, which is the software that we use to make it possible and easier to run Kubernetes locally within the virtual machines.

# Kubernetes Create a Pod 

The following is an example of a Pod which consists of a container running the image nginx:1.17.0 

* Open your terminal and create a directory using the syntax `mkdir k8s`
* Get inside the directory using the syntax `cd k8s`
* Create a configuration file using the syntax `touch sample-pod.yaml`
* Open the file using an text editor - For example use `vi sample-pod.yaml`
* Add the following set of instructions 

```
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx-container
    image: nginx:1.17.0
```
* Run the command `kubectl apply -f sample-pod.yaml`
* To check the pod creation - use syntax `kubectl get all` or `kubectl get pods` 
* To get more details about the pod using the name - use syntax ` kubectl describe pod/my-nginx-pod`
* To launch the shell inside our pod use syntax - `kubectl exec -it my-nginx-pod -- /bin/bash`
* Once inside the pod, try running `curl http://localhost`
* But, it will complain that curl is not found.
* Think: If we wanted to install curl, would this be the right place to do that??
