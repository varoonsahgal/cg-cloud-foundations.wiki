<html><head></head><body><div><div></div><div><div><h1><span>Lab </span><span>2: </span><span>Exposing </span><span>Kubernetes </span><span>Applications </span><span>with </span><span>Services</span></h1><p><span><span>Duration:</span></span> <span>60–75 </span><span>minutes</span><span>
</span><span><span>Environment:</span></span> <span>Kubernetes, </span><span>Minikube, </span><span>kubectl</span><span>
</span><span><span>Difficulty:</span></span> <span>Beginner </span><span>to </span><span>Intermediate, </span><span>with </span><span>advanced </span><span>challenges</span></p><h2><span>The </span><span>Scenario</span></h2><p><span>In </span><span>the </span><span>previous </span><span>lab, </span><span>you </span><span>deployed </span><span>an </span><span>Nginx </span><span>web </span><span>server </span><span>inside </span><span>a </span><span>Kubernetes </span><span>Pod. </span><span>You </span><span>even </span><span>opened </span><span>a </span><span>shell </span><span>inside </span><span>the </span><span>container </span><span>and </span><span>accessed </span><span>the </span><span>application </span><span>using </span><code><span>curl </span><span>localhost</span></code><span>.</span></p><p><span>But </span><span>there's </span><span>a </span><span>problem!</span></p><p><span><span>Your </span><span>Nginx </span><span>application </span><span>is </span><span>running, </span><span>but </span><span>how </span><span>can </span><span>someone </span><span>outside </span><span>the </span><span>Pod </span><span>access </span><span>it?</span></span></p><p><span>Imagine </span><span>your </span><span>Nginx </span><span>server </span><span>is </span><span>hosting </span><span>a </span><span>company </span><span>website. </span><span>Other </span><span>applications </span><span>and </span><span>users </span><span>need </span><span>a </span><span>reliable </span><span>way </span><span>to </span><span>reach </span><span>it.</span></p><p><span>In </span><span>this </span><span>lab, </span><span>you'll </span><span>discover </span><span>how </span><span>Kubernetes </span><span>Services </span><span>solve </span><span>this </span><span>problem.</span></p><h2><span>Learning </span><span>Objectives</span></h2><p><span>By </span><span>the </span><span>end </span><span>of </span><span>this </span><span>lab, </span><span>you'll </span><span>be </span><span>able </span><span>to:</span></p><ul><li><div><div><p><span>Explain </span><span>why </span><span>Pods </span><span>need </span><span>Kubernetes </span><span>Services.</span></p></div></div></li><li><div><div><p><span>Create </span><span>and </span><span>configure </span><span>a </span><span>Service </span><span>using </span><span>YAML.</span></p></div></div></li><li><div><div><p><span>Understand </span><code><span>ClusterIP</span></code><span>, </span><code><span>NodePort</span></code><span>, </span><span>and </span><code><span>LoadBalancer</span></code> <span>Services.</span></p></div></div></li><li><div><div><p><span>Access </span><span>an </span><span>Nginx </span><span>application </span><span>through </span><span>your </span><span>browser.</span></p></div></div></li><li><div><div><p><span>Explore </span><span>how </span><span>Services </span><span>use </span><span>labels </span><span>and </span><span>selectors </span><span>to </span><span>discover </span><span>Pods.</span></p></div></div></li><li><div><div><p><span>Experiment </span><span>with </span><span>what </span><span>happens </span><span>when </span><span>Pods </span><span>are </span><span>deleted </span><span>or </span><span>replaced.</span></p></div></div></li><li><div><div><p><span>Troubleshoot </span><span>common </span><span>Service </span><span>configuration </span><span>problems.</span></p></div></div></li></ul><div></div><h1><span>Part </span><span>1: </span><span>Deploy </span><span>Your </span><span>Nginx </span><span>Application</span></h1><h2><span>Step </span><span>1: </span><span>Start </span><span>Minikube</span></h2><p><span>Ensure </span><span>Minikube </span><span>is </span><span>running:</span></p><div><div><pre dir="ltr"><code>minikube start</code></pre></div></div><p><span>Verify </span><span>your </span><span>cluster:</span></p><div><div><pre dir="ltr"><code>kubectl get nodes</code></pre></div></div><p><span>Your </span><span>node </span><span>should </span><span>show </span><span>a </span><span>status </span><span>of </span><code><span>Ready</span></code><span>.</span></p><h2><span>Step </span><span>2: </span><span>Deploy </span><span>Nginx</span></h2><p><span>We'll </span><span>reuse </span><span>the </span><span>Pod </span><span>configuration </span><span>from </span><span>the </span><span>previous </span><span>lab.</span></p><p><span>Navigate </span><span>to </span><span>your </span><code><span>k8s</span></code> <span>folder, </span><span>which </span><span>contains </span><code><span>pod.yaml</span></code><span>.</span></p><p><span>If </span><span>you </span><span>don't </span><span>have </span><span>the </span><span>file, </span><span>download </span><span>it </span><span>from:</span></p><p><span><span><a href="https://github.com/varoonsahgal/k8s/blob/main/pod.yaml?utm_source=chatgpt.com"><span><span>https://github.com/varoonsahgal/k8s/blob/main/pod.yaml</span></span><span></span></a></span></span></p><p><span>Your </span><span>configuration </span><span>should </span><span>look </span><span>like </span><span>this:</span></p><div><div><pre dir="ltr"><code>apiVersion: v1
kind: Pod
metadata:
  name: my-nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx-container
      image: nginx:1.17.0</code></pre></div></div><p><span>Deploy </span><span>it:</span></p><div><div><pre dir="ltr"><code>kubectl apply -f pod.yaml</code></pre></div></div><p><span>Wait </span><span>until </span><span>it's </span><span>ready:</span></p><div><div><pre dir="ltr"><code>kubectl wait --for=condition=Ready pod/my-nginx-pod --timeout=120s</code></pre></div></div><p><span>Inspect </span><span>your </span><span>Pod:</span></p><div><div><pre dir="ltr"><code>kubectl get pods -o wide</code></pre></div></div><p><span>Notice </span><span>the </span><span>Pod </span><span>has </span><span>its </span><span>own </span><span>IP </span><span>address.</span></p><p><span><span>Discussion </span><span>Questions:</span></span></p><ol><li><div><div><p><span>Could </span><span>you </span><span>simply </span><span>use </span><span>this </span><span>IP </span><span>address </span><span>to </span><span>access </span><span>the </span><span>application?</span></p></div></div></li><li><div><div><p><span>Why </span><span>might </span><span>relying </span><span>on </span><span>Pod </span><span>IP </span><span>addresses </span><span>be </span><span>problematic </span><span>in </span><span>production?</span></p></div></div></li><li><div><div><p><span>What </span><span>happens </span><span>to </span><span>the </span><span>Pod's </span><span>IP </span><span>address </span><span>if </span><span>Kubernetes </span><span>replaces </span><span>the </span><span>Pod?</span></p></div></div></li></ol><div></div><h1><span>Part </span><span>2: </span><span>Create </span><span>Your </span><span>First </span><span>Kubernetes </span><span>Service</span></h1><h2><span>Step </span><span>3: </span><span>Understand </span><span>How </span><span>Services </span><span>Work</span></h2><p><span>A </span><span>Kubernetes </span><span>Service </span><span>provides </span><span>a </span><span>stable </span><span>network </span><span>endpoint </span><span>for </span><span>accessing </span><span>one </span><span>or </span><span>more </span><span>Pods.</span></p><p><span>Conceptually:</span></p><div><div><pre dir="ltr"><code>           Your Browser
                |
                |
       Kubernetes Service
          (NodePort)
                |
                |
           Nginx Pod
                |
         Nginx Container
            Port 80</code></pre></div></div><p><span>The </span><span>Service </span><span>acts </span><span>as </span><span>a </span><span>stable </span><span>entry </span><span>point, </span><span>forwarding </span><span>traffic </span><span>to </span><span>the </span><span>appropriate </span><span>Pods.</span></p><h2><span>Step </span><span>4: </span><span>Create </span><span>a </span><span>NodePort </span><span>Service</span></h2><p><span>Create </span><span>a </span><span>new </span><span>file </span><span>named </span><code><span>service.yaml</span></code><span>:</span></p><div><div><pre dir="ltr"><code>apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080</code></pre></div></div><p><span>Before </span><span>deploying, </span><span>examine </span><span>the </span><span>configuration.</span></p><div>
Property | Purpose
-- | --
type: NodePort | Exposes the Service through a port on a Kubernetes node
selector: app: nginx | Finds Pods with matching labels
port: 80 | Port exposed by the Service inside the cluster
targetPort: 80 | Port on which Nginx listens inside the Pod
nodePort: 30080 | Port exposed on the Kubernetes node

</div><h2><span>Challenge </span><span>4: </span><span>Convert </span><span>Your </span><span>Service </span><span>to </span><span>ClusterIP</span></h2><p><span><span>Difficulty: </span><span>Intermediate</span></span></p><p><span>Modify </span><span>your </span><code><span>service.yaml</span></code> <span>so </span><span>that </span><span>it </span><span>uses </span><code><span>ClusterIP</span></code> <span>instead </span><span>of </span><code><span>NodePort</span></code><span>.</span></p><p><span>Remove </span><span>the </span><code><span>nodePort</span></code> <span>property </span><span>and </span><span>apply </span><span>the </span><span>updated </span><span>configuration.</span></p><p><span>Then </span><span>test </span><span>the </span><span>Service </span><span>from </span><span>inside </span><span>the </span><span>cluster </span><span>without </span><span>relying </span><span>on </span><span>external </span><span>access.</span></p><p><span><span>Hint:</span></span> <span>Create </span><span>a </span><span>temporary </span><span>testing </span><span>Pod.</span></p><p><span>Run </span><span>a </span><span>temporary </span><span>container </span><span>with </span><span>curl </span><span>installed:</span></p><div><div><pre dir="ltr"><code>kubectl run curl-test --rm -it --restart=Never --image=curlimages/curl -- curl http://nginx-service</code></pre></div></div><p><span>Notice </span><span>how </span><span>you </span><span>can </span><span>reach </span><span>the </span><span>Service </span><span>using </span><span>its </span><span>DNS </span><span>name, </span><code><span>nginx-service</span></code><span>, </span><span>instead </span><span>of </span><span>an </span><span>IP </span><span>address.</span></p><p><span>This </span><span>works </span><span>because </span><span>the </span><span>testing </span><span>Pod </span><span>and </span><span>Service </span><span>are </span><span>in </span><span>the </span><span>same </span><span>namespace.</span></p><p><span><span>Discussion </span><span>Questions:</span></span></p><ol><li><div><div><p><span>Why </span><span>does </span><span>the </span><span>Service </span><span>work </span><span>from </span><span>inside </span><span>the </span><span>cluster </span><span>but </span><span>not </span><span>directly </span><span>from </span><span>your </span><span>browser?</span></p></div></div></li><li><div><div><p><span>Why </span><span>might </span><span>a </span><span>company </span><span>want </span><span>a </span><span>database </span><span>Service </span><span>to </span><span>use </span><code><span>ClusterIP</span></code> <span>rather </span><span>than </span><code><span>NodePort</span></code><span>?</span></p></div></div></li><li><div><div><p><span>Can </span><span>you </span><span>think </span><span>of </span><span>a </span><span>scenario </span><span>where </span><span>one </span><span>microservice </span><span>needs </span><span>to </span><span>communicate </span><span>with </span><span>another </span><span>microservice </span><span>through </span><span>a </span><span>ClusterIP </span><span>Service?</span></p></div></div></li></ol><div></div><h1><span>Part </span><span>7: </span><span>Advanced </span><span>Challenge </span><span>— </span><span>Troubleshoot </span><span>a </span><span>Production </span><span>Incident</span></h1><p><span><span>Difficulty: </span><span>Advanced</span></span></p><h2><span>The </span><span>Incident</span></h2><p><span>Your </span><span>team </span><span>reports </span><span>that </span><span>the </span><span>Nginx </span><span>application </span><span>has </span><span>suddenly </span><span>become </span><span>unavailable.</span></p><p><span>You </span><span>investigate </span><span>and </span><span>discover:</span></p><ul><li><div><div><p><span>The </span><span>Nginx </span><span>Pod </span><span>is </span><span>running.</span></p></div></div></li><li><div><div><p><span>The </span><span>Kubernetes </span><span>Service </span><span>exists.</span></p></div></div></li><li><div><div><p><span>The </span><span>Service </span><span>has </span><span>a </span><span>valid </span><span>ClusterIP.</span></p></div></div></li><li><div><div><p><span>Requests </span><span>to </span><span>the </span><span>Service </span><span>fail.</span></p></div></div></li></ul><p><span><span>Your </span><span>mission:</span></span> <span>Diagnose </span><span>the </span><span>problem </span><span>systematically.</span></p><p><span>Start </span><span>by </span><span>investigating:</span></p><div><div><pre dir="ltr"><code>kubectl get pods -o wide
kubectl get svc
kubectl describe svc nginx-service
kubectl get pods --show-labels
kubectl get endpointslices -l kubernetes.io/service-name=nginx-service</code></pre></div></div><p><span>Consider </span><span>these </span><span>possible </span><span>causes:</span></p><ul><li><div><div><p><span>The </span><span>Service </span><span>selector </span><span>doesn't </span><span>match </span><span>any </span><span>Pods.</span></p></div></div></li><li><div><div><p><span>The </span><span>Pod </span><span>isn't </span><span>ready.</span></p></div></div></li><li><div><div><p><span>The </span><span>Service's </span><code><span>targetPort</span></code> <span>is </span><span>incorrect.</span></p></div></div></li><li><div><div><p><span>Nginx </span><span>isn't </span><span>listening </span><span>on </span><span>the </span><span>expected </span><span>port.</span></p></div></div></li></ul><p><span><span>Hint:</span></span> <span>Isolate </span><span>the </span><span>failure.</span></p><p><span>Test </span><span>the </span><span>application </span><span>directly </span><span>from </span><span>inside </span><span>its </span><span>container:</span></p><div><div><pre dir="ltr"><code>kubectl exec my-nginx-pod -- wget -qO- http://localhost</code></pre></div></div><p><span>If </span><span>that </span><span>works </span><span>but </span><span>Service </span><span>requests </span><span>fail, </span><span>investigate </span><span>Service </span><span>selectors, </span><span>endpoints, </span><span>and </span><span>ports.</span></p><p><span><span>Bonus </span><span>Challenge:</span></span> <span>Deliberately </span><span>introduce </span><span>each </span><span>of </span><span>these </span><span>failures </span><span>into </span><span>your </span><span>environment, </span><span>observe </span><span>the </span><span>symptoms, </span><span>and </span><span>repair </span><span>them.</span></p><div></div><h1><span>Part </span><span>8: </span><span>Cleanup</span></h1><p><span>When </span><span>finished, </span><span>delete </span><span>the </span><span>resources </span><span>created </span><span>during </span><span>the </span><span>lab:</span></p><div><div><pre dir="ltr"><code>kubectl delete -f service.yaml
kubectl delete -f pod.yaml</code></pre></div></div><p><span>If </span><span>you </span><span>created </span><code><span>pod2.yaml</span></code><span>, </span><span>delete </span><span>that </span><span>resource </span><span>too:</span></p><div><div><pre dir="ltr"><code>kubectl delete -f pod2.yaml</code></pre></div></div><p><span>Verify:</span></p><div><div><pre dir="ltr"><code>kubectl get pods
kubectl get svc</code></pre></div></div><p><span>You </span><span>should </span><span>still </span><span>see </span><span>the </span><span>default </span><code><span>kubernetes</span></code> <span>Service.</span></p><div></div><h1><span>Final </span><span>Knowledge </span><span>Check</span></h1><p><span>Answer </span><span>the </span><span>following </span><span>questions:</span></p><ol><li><div><div><p><span>What </span><span>problem </span><span>does </span><span>a </span><span>Kubernetes </span><span>Service </span><span>solve?</span></p></div></div></li><li><div><div><p><span>What's </span><span>the </span><span>difference </span><span>between </span><code><span>port</span></code><span>, </span><code><span>targetPort</span></code><span>, </span><span>and </span><code><span>nodePort</span></code><span>?</span></p></div></div></li><li><div><div><p><span>How </span><span>does </span><span>a </span><span>Service </span><span>know </span><span>which </span><span>Pods </span><span>to </span><span>send </span><span>traffic </span><span>to?</span></p></div></div></li><li><div><div><p><span>What </span><span>happens </span><span>to </span><span>a </span><span>Service </span><span>when </span><span>its </span><span>only </span><span>Pod </span><span>is </span><span>deleted?</span></p></div></div></li><li><div><div><p><span>Why </span><span>would </span><span>you </span><span>choose </span><span>a </span><code><span>ClusterIP</span></code> <span>Service </span><span>instead </span><span>of </span><span>a </span><code><span>NodePort</span></code> <span>Service?</span></p></div></div></li><li><div><div><p><span>Can </span><span>one </span><span>Service </span><span>route </span><span>traffic </span><span>to </span><span>multiple </span><span>Pods?</span></p></div></div></li><li><div><div><p><span>If </span><span>you </span><span>create </span><span>a </span><span>new </span><span>Pod </span><span>with </span><span>the </span><span>correct </span><span>labels, </span><span>does </span><span>the </span><span>Service </span><span>need </span><span>to </span><span>be </span><span>restarted?</span></p></div></div></li><li><div><div><p><span>Why </span><span>is </span><span>relying </span><span>directly </span><span>on </span><span>Pod </span><span>IP </span><span>addresses </span><span>generally </span><span>a </span><span>bad </span><span>idea?</span></p></div></div></li></ol><h2><span>Lab </span><span>Takeaways</span></h2><p><span>You </span><span>now </span><span>know </span><span>how </span><span>Kubernetes </span><span>Services </span><span>allow </span><span>applications </span><span>to </span><span>communicate </span><span>without </span><span>depending </span><span>on </span><span>individual </span><span>Pod </span><span>IP </span><span>addresses.</span></p><p><span>Most </span><span>importantly, </span><span>you've </span><span>seen </span><span>that </span><span><span>Pods </span><span>can </span><span>come </span><span>and </span><span>go </span><span>while </span><span>a </span><span>Service </span><span>provides </span><span>a </span><span>stable </span><span>endpoint</span></span><span>.</span></p><p><span>In </span><span>real-world </span><span>Kubernetes </span><span>environments, </span><span>Services </span><span>are </span><span>typically </span><span>used </span><span>alongside </span><span><span>Deployments</span></span><span>, </span><span>which </span><span>manage </span><span>the </span><span>desired </span><span>number </span><span>of </span><span>Pods </span><span>and </span><span>automatically </span><span>replace </span><span>Pods </span><span>when </span><span>necessary.</span></p><p><span><span>Next </span><span>Lab: </span><span>Kubernetes </span><span>Deployments </span><span>— </span><span>Scaling </span><span>Nginx, </span><span>Self-Healing, </span><span>Rolling </span><span>Updates, </span><span>and </span><span>Zero-Downtime </span><span>Application </span><span>Releases.</span></span></p></div></div></div></body></html># Lab 2: Exposing Kubernetes Applications with Services

Duration: 60–75 minutes Environment: Kubernetes, Minikube, kubectl Difficulty: Beginner to Intermediate, with advanced challenges

## The Scenario

In the previous lab, you deployed an Nginx web server inside a Kubernetes Pod. You even opened a shell inside the container and accessed the application using `curl localhost`.

But there's a problem!

Your Nginx application is running, but how can someone outside the Pod access it?

Imagine your Nginx server is hosting a company website. Other applications and users need a reliable way to reach it.

In this lab, you'll discover how Kubernetes Services solve this problem.

## Learning Objectives

By the end of this lab, you'll be able to:

- Explain why Pods need Kubernetes Services.
- Create and configure a Service using YAML.
- Understand `ClusterIP`, `NodePort`, and `LoadBalancer` Services.
- Access an Nginx application through your browser.
- Explore how Services use labels and selectors to discover Pods.
- Experiment with what happens when Pods are deleted or replaced.
- Troubleshoot common Service configuration problems.

# Part 1: Deploy Your Nginx Application

## Step 1: Start Minikube

Ensure Minikube is running:

```
minikube start
```

Verify your cluster:

```
kubectl get nodes
```

Your node should show a status of `Ready`.

## Step 2: Deploy Nginx

We'll reuse the Pod configuration from the previous lab.

Navigate to your `k8s` folder, which contains `pod.yaml`.

If you don't have the file, download it from:

[[https://github.com/varoonsahgal/k8s/blob/main/pod.yaml](https://github.com/varoonsahgal/k8s/blob/main/pod.yaml?utm_source=chatgpt.com)](https://github.com/varoonsahgal/k8s/blob/main/pod.yaml?utm_source=chatgpt.com)

Your configuration should look like this:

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

Deploy it:

```
kubectl apply -f pod.yaml
```

Wait until it's ready:

```
kubectl wait --for=condition=Ready pod/my-nginx-pod --timeout=120s
```

Inspect your Pod:

```
kubectl get pods -o wide
```

Notice the Pod has its own IP address.

Discussion Questions:

1. Could you simply use this IP address to access the application?
2. Why might relying on Pod IP addresses be problematic in production?
3. What happens to the Pod's IP address if Kubernetes replaces the Pod?

# Part 2: Create Your First Kubernetes Service

## Step 3: Understand How Services Work

A Kubernetes Service provides a stable network endpoint for accessing one or more Pods.

Conceptually:

```
           Your Browser
                |
                |
       Kubernetes Service
          (NodePort)
                |
                |
           Nginx Pod
                |
         Nginx Container
            Port 80
```

The Service acts as a stable entry point, forwarding traffic to the appropriate Pods.

## Step 4: Create a NodePort Service

Create a new file named `service.yaml`:

```
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

Before deploying, examine the configuration.

| Property               | Purpose                                                 |
| ---------------------- | ------------------------------------------------------- |
| `type: NodePort`       | Exposes the Service through a port on a Kubernetes node |
| `selector: app: nginx` | Finds Pods with matching labels                         |
| `port: 80`             | Port exposed by the Service inside the cluster          |
| `targetPort: 80`       | Port on which Nginx listens inside the Pod              |
| `nodePort: 30080`      | Port exposed on the Kubernetes node                     |

Discussion Questions:

1. Why do we need both `port` and `targetPort`?
2. What would happen if we changed `targetPort` to `8080`?
3. How does Kubernetes know which Pod should receive the traffic?

## Step 5: Deploy Your Service

Run:

```
kubectl apply -f service.yaml
```

View your Services:

```
kubectl get services
```

Expected output will resemble:

```
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)
kubernetes      ClusterIP   10.96.0.1       <none>        443/TCP
nginx-service   NodePort    10.96.100.20    <none>        80:30080/TCP
```

Your ClusterIP may be different.

Inspect the Service:

```
kubectl describe service nginx-service
```

Look for the `Endpoints` field. It should identify your Nginx Pod's IP address and port 80.

You can also inspect the EndpointSlice:

```
kubectl get endpointslices -l kubernetes.io/service-name=nginx-service
```

# Part 3: Access Nginx from Your Browser

## Step 6: Open Your Application

With Minikube, the easiest way to access a NodePort Service is:

```
minikube service nginx-service
```

Minikube should open a browser or display a URL to access your Nginx application.

If you're using a remote Ubuntu VM without a graphical browser, use:

```
minikube service nginx-service --url
```

You should see the default Nginx welcome page when you open the URL from a machine that can reach it.

Important: If Minikube is running on a remote VM, a URL containing `127.0.0.1` refers to that VM, not your laptop. Depending on the Minikube driver, you may need SSH port forwarding to access it from your local browser. Keep the `minikube service --url` command running if it creates a tunnel.

## Challenge 1: Find the Application Without `minikube service`

Difficulty: Beginner

Can you figure out how to access Nginx using the node's IP address and NodePort?

Try investigating:

```
minikube ip
```

And:

```
kubectl get svc nginx-service
```

Hint: A NodePort Service can be accessed using the node's IP address and the allocated port.

Try:

```
http://<node-ip>:30080
```

Direct access depends on the Minikube driver and network configuration. If it doesn't work, continue using `minikube service`.

# Part 4: Explore Service Discovery and Labels

## Step 7: Break Your Service on Purpose

Open `service.yaml` and change:

```
selector:
  app: nginx
```

To:

```
selector:
  app: apache
```

Apply the updated configuration:

```
kubectl apply -f service.yaml
```

Now inspect the Service:

```
kubectl describe service nginx-service
```

Try accessing the application again.

Discussion Questions:

1. Why is the application no longer reachable through the Service?
2. Is the Nginx Pod still running?
3. What happened to the Service's endpoints?
4. Does Kubernetes select Pods by their names or labels?

## Challenge 2: Fix the Broken Service

Difficulty: Intermediate

Your Nginx Pod is healthy, but your Service isn't routing traffic to it.

Your mission: Restore connectivity without deleting or restarting the Pod.

Hint: Investigate the Pod labels.

```
kubectl get pods --show-labels
```

Compare the Pod's labels against the Service's selector.

Update the selector to match and reapply the YAML.

Key Lesson: Kubernetes Services don't discover Pods by name. They select Pods based on labels.

# Part 5: What Happens When a Pod Disappears?

## Step 8: Delete the Nginx Pod

First, make sure your Service selector is restored to `app: nginx`.

Now delete the Pod:

```
kubectl delete pod my-nginx-pod
```

Inspect the Service:

```
kubectl get svc nginx-service
```

Notice the Service still exists.

However, your application is no longer accessible because the Service has no matching, ready Pod to route traffic to.

Check:

```
kubectl describe service nginx-service
```

Discussion Questions:

1. Why does the Service still exist?
2. What happened to the Service's endpoints?
3. Does Kubernetes automatically recreate the Pod we manually deleted?

## Step 9: Recreate the Pod

Run:

```
kubectl apply -f pod.yaml
```

Wait for the Pod to become ready:

```
kubectl wait --for=condition=Ready pod/my-nginx-pod --timeout=120s
```

Now try accessing Nginx again through the Service.

Discussion Questions:

1. Did you have to recreate the Service?
2. Did the new Pod receive the same IP address?
3. How did Kubernetes know to route traffic to the recreated Pod?

## Challenge 3: Add a Second Nginx Pod

Difficulty: Intermediate

Can you modify your environment so that two Nginx Pods are accessible through the same Service?

Your tasks:

1. Create a second Pod named `my-nginx-pod-2`.
2. Ensure it uses the same Nginx image.
3. Configure it so the existing Service discovers both Pods.
4. Verify that the Service has two ready endpoints.

Hint: The secret is in the labels.

Copy `pod.yaml` to `pod2.yaml`, change `metadata.name` to `my-nginx-pod-2`, and retain `app: nginx`.

Then apply it and inspect the Service endpoints.

Bonus Challenge: Modify the HTML served by each Nginx container so that one displays "Server 1" and the other displays "Server 2".

Then make repeated requests through the Service to observe traffic distribution.

Remember that Kubernetes Services distribute connections, not necessarily individual HTTP requests. Use separate `curl` processes or connections to test.

# Part 6: Understand the Three Service Types

Kubernetes supports several Service types. The three you'll commonly encounter are:

| Service Type | Accessible From                                   | Typical Use                                      |
| ------------ | ------------------------------------------------- | ------------------------------------------------ |
| ClusterIP    | Inside the cluster                                | Internal microservice communication              |
| NodePort     | Through a port on a node                          | Development, testing, simple external access     |
| LoadBalancer | Through an external load balancer, when supported | Public-facing applications in cloud environments |

## Challenge 4: Convert Your Service to ClusterIP

Difficulty: Intermediate

Modify your `service.yaml` so that it uses `ClusterIP` instead of `NodePort`.

Remove the `nodePort` property and apply the updated configuration.

Then test the Service from inside the cluster without relying on external access.

Hint: Create a temporary testing Pod.

Run a temporary container with curl installed:

```
kubectl run curl-test --rm -it --restart=Never --image=curlimages/curl -- curl http://nginx-service
```

Notice how you can reach the Service using its DNS name, `nginx-service`, instead of an IP address.

This works because the testing Pod and Service are in the same namespace.

Discussion Questions:

1. Why does the Service work from inside the cluster but not directly from your browser?
2. Why might a company want a database Service to use `ClusterIP` rather than `NodePort`?
3. Can you think of a scenario where one microservice needs to communicate with another microservice through a ClusterIP Service?

# Part 7: Advanced Challenge — Troubleshoot a Production Incident

Difficulty: Advanced

## The Incident

Your team reports that the Nginx application has suddenly become unavailable.

You investigate and discover:

- The Nginx Pod is running.
- The Kubernetes Service exists.
- The Service has a valid ClusterIP.
- Requests to the Service fail.

Your mission: Diagnose the problem systematically.

Start by investigating:

```
kubectl get pods -o wide
kubectl get svc
kubectl describe svc nginx-service
kubectl get pods --show-labels
kubectl get endpointslices -l kubernetes.io/service-name=nginx-service
```

Consider these possible causes:

- The Service selector doesn't match any Pods.
- The Pod isn't ready.
- The Service's `targetPort` is incorrect.
- Nginx isn't listening on the expected port.

Hint: Isolate the failure.

Test the application directly from inside its container:

```
kubectl exec my-nginx-pod -- wget -qO- http://localhost
```

If that works but Service requests fail, investigate Service selectors, endpoints, and ports.

Bonus Challenge: Deliberately introduce each of these failures into your environment, observe the symptoms, and repair them.

# Part 8: Cleanup

When finished, delete the resources created during the lab:

```
kubectl delete -f service.yaml
kubectl delete -f pod.yaml
```

If you created `pod2.yaml`, delete that resource too:

```
kubectl delete -f pod2.yaml
```

Verify:

```
kubectl get pods
kubectl get svc
```

You should still see the default `kubernetes` Service.

# Final Knowledge Check

Answer the following questions:

1. What problem does a Kubernetes Service solve?
2. What's the difference between `port`, `targetPort`, and `nodePort`?
3. How does a Service know which Pods to send traffic to?
4. What happens to a Service when its only Pod is deleted?
5. Why would you choose a `ClusterIP` Service instead of a `NodePort` Service?
6. Can one Service route traffic to multiple Pods?
7. If you create a new Pod with the correct labels, does the Service need to be restarted?
8. Why is relying directly on Pod IP addresses generally a bad idea?

## Lab Takeaways

You now know how Kubernetes Services allow applications to communicate without depending on individual Pod IP addresses.

Most importantly, you've seen that Pods can come and go while a Service provides a stable endpoint.

In real-world Kubernetes environments, Services are typically used alongside Deployments, which manage the desired number of Pods and automatically replace Pods when necessary.

Next Lab: Kubernetes Deployments — Scaling Nginx, Self-Healing, Rolling Updates, and Zero-Downtime Application Releases.