# Lab: Deploying and Exploring Your First Kubernetes Pod

## Objective

In this lab, you'll deploy an Nginx web server inside a Kubernetes Pod using Minikube. You'll then explore the Pod, access its container, install software, and investigate what happens when a Pod is deleted and recreated.

## Step 1: Start Kubernetes with Minikube

First, make sure your local Kubernetes cluster is running.

```
minikube start
```

Verify that Kubernetes is available:

```
kubectl get nodes
```

You should see your Minikube node with a status of `Ready`.

## Step 2: Create Your Kubernetes Configuration

1. Create a new folder named `k8s` on your local machine and navigate into it.
   ```
   mkdir k8s
   cd k8s
   ```
2. Open the following file on GitHub:

   [[pod.yaml — Kubernetes Pod Configuration](https://github.com/varoonsahgal/k8s/blob/main/pod.yaml?utm_source=chatgpt.com)](https://github.com/varoonsahgal/k8s/blob/main/pod.yaml?utm_source=chatgpt.com)
3. Copy its contents into a new local file named `pod.yaml`.
4. Examine the YAML configuration. Notice how it defines a Pod named `my-nginx-pod` containing an Nginx container.

Question: What does the `image` property specify, and why does Kubernetes need it?

## Step 3: Deploy Your Pod

Apply the Kubernetes configuration:

```
kubectl apply -f pod.yaml
```

This instructs Kubernetes to create the Pod defined in your YAML file.

Check the status of your Pod:

```
kubectl get pods
```

You can also view additional Kubernetes resources:

```
kubectl get all
```

Wait until your Pod shows a status of `Running`.

Next, inspect the Pod in greater detail:

```
kubectl describe pod my-nginx-pod
```

Question: What information does `kubectl describe` provide that `kubectl get pods` does not?

## Step 4: Open a Shell Inside Your Container

Now let's explore the container running inside your Pod.

Run:

```
kubectl exec -it my-nginx-pod -- /bin/bash
```

This opens an interactive Bash shell inside the Nginx container.

Once inside, try accessing the Nginx web server:

```
curl http://localhost
```

You'll likely receive an error:

```
bash: curl: command not found
```

This happens because the container image doesn't include the `curl` utility.

## Step 5: Install Software Inside the Container

Let's install `curl` so we can test our web server.

The Nginx image used in this lab is Debian-based, so we can use `apt-get`, the Advanced Package Tool, to manage software packages.

First, update the available package information:

```
apt-get update
```

Next, install `curl`:

```
apt-get install -y curl
```

Now try accessing Nginx again:

```
curl http://localhost
```

You should see the default Nginx HTML page, including something similar to:

```
<h1>Welcome to nginx!</h1>
```

Question: Why does `localhost` work inside the container even though we haven't exposed our application outside Kubernetes?

Exit the container:

```
exit
```

## Step 6: Investigate Container Ephemerality

Now let's investigate what happens to software installed directly inside a running container when its Pod is deleted.

Delete your Pod:

```
kubectl delete pod my-nginx-pod
```

Recreate it using the same configuration:

```
kubectl apply -f pod.yaml
```

Wait until the new Pod is running:

```
kubectl get pods
```

Open a shell inside the new container:

```
kubectl exec -it my-nginx-pod -- /bin/bash
```

Try running:

```
curl http://localhost
```

Questions:

1. Is `curl` still installed?
2. Why did the software you installed disappear?
3. What does this tell us about the ephemeral nature of containers?
4. If you wanted `curl` to always be available, how could you modify the Docker image to include it?

Exit the container when finished:

```
exit
```

## Key Takeaways

- Pods: Kubernetes uses Pods to run and manage one or more containers.
- Declarative configuration: YAML files describe the desired state of Kubernetes resources.
- kubectl: The command-line tool used to interact with Kubernetes.
- Container access: `kubectl exec` lets you run commands inside an existing container.
- Ephemeral containers: Changes made to a container's writable filesystem generally disappear when the container is replaced. Permanent software dependencies should be included in the container image.

### What's Next?

We've successfully deployed an Nginx web server inside Kubernetes and confirmed that it works from within its container.

But there's one problem: We haven't made it accessible from our own web browser!

In the next lab, we'll introduce Kubernetes Services, which provide a way to expose applications running inside Pods.