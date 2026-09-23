# Lab 10.2: A Multi-Tier Application on Kubernetes

---

## Part 1 – Provision Your AWS Node

### Task 1: Confirm your Learner Lab credentials are active

Authenticated into AWS

<img width="497" height="116" alt="image" src="https://github.com/user-attachments/assets/d67dd76d-dac3-4dd9-b558-7bfd9d2f00c4" />


### Task 2: Write the Terraform configuration

Generated the `k8s-app-key`

<img width="491" height="312" alt="image" src="https://github.com/user-attachments/assets/66fc4f3d-bc69-447b-b7d6-4a364d755b29" />

`provider.tf`

<img width="334" height="215" alt="image" src="https://github.com/user-attachments/assets/a0e81763-082f-43fc-b05b-9b97e07a2f0b" />

`main.tf`

<img width="422" height="333" alt="image" src="https://github.com/user-attachments/assets/9a88a85a-943f-443a-b386-fe2f031dde26" />


### Task 3: Apply and connect

Applied and run

<img width="488" height="331" alt="image" src="https://github.com/user-attachments/assets/f7732d55-7f30-4920-9388-45d7fcf9e5e1" />


---

## Part 2 – Install Docker and MicroK8s

### Task 4: Install Docker and MicroK8s

<img width="425" height="371" alt="image" src="https://github.com/user-attachments/assets/e868728c-8aa6-40c9-841d-2053c9ca2e94" />


### Task 5: Enable the addons this lab needs

<img width="412" height="366" alt="image" src="https://github.com/user-attachments/assets/dbafb2ab-b0a4-4273-9bcb-a2976def16f8" />



---

## Part 3 – Build the Application

### Task 6: Create the build context

Created the `k8s-app`

<img width="492" height="38" alt="image" src="https://github.com/user-attachments/assets/401ecbcd-c5b7-40db-8dba-97ff1d3bd992" />


### 3.1 The Flask application

#### Task 7: Write app.py

<img width="429" height="270" alt="image" src="https://github.com/user-attachments/assets/8fc3d35f-92da-43c9-8019-900f95e039ca" />

#### Task 8: Write app_secrets.py

<img width="402" height="223" alt="image" src="https://github.com/user-attachments/assets/8b215439-4db9-4791-bfb2-4f3f24b41ad6" />

#### Task 9: Write wsgi.py

<img width="358" height="134" alt="image" src="https://github.com/user-attachments/assets/2bbe0d44-50f0-41d1-bc11-21e43053f67b" />

#### Task 10: Write requirements.txt

<img width="386" height="89" alt="image" src="https://github.com/user-attachments/assets/baba7012-5663-4ac8-95df-a2264efbbfaf" />

#### Task 11: Write templates/home.html

<img width="489" height="215" alt="image" src="https://github.com/user-attachments/assets/ffdfe6c3-8b8c-4fa5-8516-0888e695c748" />

### 3.2 Nginx

#### Task 12: Write deployment/nginx.conf

<img width="445" height="261" alt="image" src="https://github.com/user-attachments/assets/2c1d10fc-3384-40e0-8f31-3ca41f98a861" />

#### Task 13: Write deployment/Dockerfile.nginx

<img width="446" height="101" alt="image" src="https://github.com/user-attachments/assets/45e90d92-4078-4196-8ccf-f1159c48fdb9" />


#### Task 14: Write deployment/Dockerfile.web

<img width="492" height="232" alt="image" src="https://github.com/user-attachments/assets/9f7fd7c4-d649-4914-866d-4e2c452e0850" />

---

## Part 4 – Build and Publish the Images

### Task 15: Build both images

Built the web image

<img width="526" height="480" alt="image" src="https://github.com/user-attachments/assets/9ef1db07-256e-440f-a7bf-d190cb9ccb16" />

Built the Nginx image

<img width="531" height="463" alt="image" src="https://github.com/user-attachments/assets/ab28f0f3-ddb0-4707-9224-8b0b2a020d21" />

<img width="529" height="96" alt="image" src="https://github.com/user-attachments/assets/4087827a-ea2d-49fb-928e-ad29dd979366" />

### Task 16: Push both images to the MicroK8s registry

<img width="527" height="360" alt="image" src="https://github.com/user-attachments/assets/39a75253-e4e9-42a2-9850-03951e37eefb" />

---

## Part 5 – Define the Kubernetes Resources

### 5.1 The Secret

#### Task 17: Create the secret value and secret.yaml

<img width="533" height="85" alt="image" src="https://github.com/user-attachments/assets/3ffb45b4-2e89-4196-99d2-d85190b084c8" />

<img width="386" height="152" alt="image" src="https://github.com/user-attachments/assets/3fae87a3-7e52-47b2-a698-c136c53638c3" />


### 5.2 Redis

#### Task 18: Write redis-deployment.yaml

<img width="426" height="483" alt="image" src="https://github.com/user-attachments/assets/14e2631b-c368-4ba2-be13-e2fc8732331e" />

### 5.3 The web tier

#### Task 19: Write web-deployment.yaml

<img width="426" height="529" alt="image" src="https://github.com/user-attachments/assets/4753412a-7d13-4dc1-9464-fe1909ea9b1b" />



### 5.4 Nginx, the edge

#### Task 20: Write nginx-deployment.yaml

<img width="418" height="494" alt="image" src="https://github.com/user-attachments/assets/3b27185f-5036-47c9-99c9-4a29a4b399a6" />

---

## Part 6 – Deploy and Verify

### Task 21: Apply the manifests in dependency order

<img width="532" height="304" alt="image" src="https://github.com/user-attachments/assets/7c1ee8da-f053-48c5-94a8-2504e6fbc575" />

### Task 22: Watch everything come up

Received a few errors while pods were coming up

<img width="489" height="214" alt="image" src="https://github.com/user-attachments/assets/d93a643d-2b16-4977-8103-d4a3420d4852" />

Fixed indent in `wsgi.py`

<img width="470" height="75" alt="image" src="https://github.com/user-attachments/assets/6c2eec24-f54c-4b8d-afc6-be58b0c4f75f" />

Built a new version of the web `Dockerfile` pushed it to the local registry as `v2`

<img width="526" height="542" alt="image" src="https://github.com/user-attachments/assets/f98fa54a-fd72-42f6-bed9-498113e21efd" />

Verified all pods successfully showed up as running

<img width="512" height="303" alt="image" src="https://github.com/user-attachments/assets/e87bc030-80f3-49db-8d40-82fd08952412" />


### Task 23: Confirm the Secret arrived, both ways

Verified Kubernetes stored the encrypted password

<img width="509" height="204" alt="image" src="https://github.com/user-attachments/assets/1af511c8-3ea4-42ba-ba61-5e12b134cc3f" />

Decoded the password

<img width="465" height="44" alt="image" src="https://github.com/user-attachments/assets/7ce9e0fd-de75-4e39-93ae-4dbb49271cfe" />

Verified directory structure

<img width="272" height="203" alt="image" src="https://github.com/user-attachments/assets/5ab1489b-d7d4-43cc-9358-c21b5b3b32b5" />

Verified the container actually stored the plaintext password

<img width="528" height="82" alt="image" src="https://github.com/user-attachments/assets/4ca6f5a0-8b8e-4ebd-a5bf-76b0c8d13152" />


### Task 24: Confirm cluster DNS resolves the Service names

<img width="531" height="89" alt="image" src="https://github.com/user-attachments/assets/9702f9c5-7c0b-4dc9-af41-c75dab1116ee" />




### Task 25: Access the application

Confirmed public access of the application

<img width="356" height="800" alt="image" src="https://github.com/user-attachments/assets/53999ea6-58c1-4f1d-baeb-e7771508d7ad" />

---

## Part 7 – Scale and Observe

### Task 26: Scale the web tier

Scaled the web tier horizontially by 5 replicas

<img width="520" height="173" alt="image" src="https://github.com/user-attachments/assets/b99714df-5a8a-4fad-b7d8-59b64f4b45b8" />


### Task 27: Drive some load and count which pods answered

<img width="396" height="107" alt="image" src="https://github.com/user-attachments/assets/740aa3a0-2b09-445d-a853-d8401ad98fae" />

### Task 28: Scale back down

<img width="534" height="98" alt="image" src="https://github.com/user-attachments/assets/088a2e8d-08ef-439e-805f-d53c37a1c81f" />

---

## Part 8 – Clean Up

### Task 29: Remove the Kubernetes resources

<img width="534" height="341" alt="image" src="https://github.com/user-attachments/assets/13a9435d-c545-4c1d-9175-de7125d57635" />



### Task 30: Destroy the AWS node

<img width="522" height="291" alt="image" src="https://github.com/user-attachments/assets/6181298f-daa9-4afc-bdf5-10a6cbc392a4" />

---

## Wrap-up and Reflection

### Reflection

**1. Resolution chain for the hostname `redis` — what publishes it, what it resolves to, why it survives Pod recreation.**

The `dns` addon runs CoreDNS, which watches the Kubernetes API and publishes an A record for every Service, in the form `<service>.<namespace>.svc.cluster.local`. Creating the Service named `redis` produced `redis.default.svc.cluster.local`. Each Pod's `/etc/resolv.conf` points at CoreDNS and includes `default.svc.cluster.local` as a search domain, so the short name `redis` in `app.py` expands to the full name and resolves.

The record resolves to the Service's ClusterIP, not to a Pod IP. Task 24 confirmed this: `socket.gethostbyname('redis')` inside the web Pod returned the same address as `kubectl get service redis -o jsonpath='{.spec.clusterIP}'`.

The ClusterIP is allocated when the Service is created and stays fixed for the Service's lifetime. When the Redis Pod is deleted and recreated, it gets a new Pod IP, and the Service's endpoints update to that new IP. kube-proxy then rewrites traffic sent to the ClusterIP to the new endpoint. The DNS answer never changes because it only ever pointed at the stable virtual address.

**2. Why is the web Service ClusterIP rather than NodePort? (one security reason, one architectural reason)**

Security: NodePort would open the Flask tier directly on the node's public interface, and the security group already allows 30000–32767 from `0.0.0.0/0`. Anyone could bypass Nginx and reach gunicorn directly, skipping the proxy's timeouts, body-size limit and forwarded headers. ClusterIP makes the web tier unreachable from outside the cluster.

Architectural: the only consumer of `web` is Nginx, which runs inside the cluster. ClusterIP matches the tier's role as an internal backend and leaves Nginx as the single deliberate entry point. The web tier can then be scaled, replaced or renamed internally without changing anything a client sees.

**3. A concrete situation where the mounted Secret file behaves better than the env var.**

Rotating the database password: the Secret is updated with `kubectl apply`. An environment variable is fixed when the container starts, so every Pod keeps the old password until it is restarted. A mounted Secret volume is refreshed in place by the kubelet, so an application that re-reads the file, as `app_secrets.secret()` does on every request, picks up the new value without a restart.

Caveat: this lab mounts the file with `subPath`, and subPath mounts do not receive Secret updates. To get live rotation, the Secret would need to be mounted as a directory (e.g. at `/run/secrets`) without `subPath`.

A second case is leakage. Environment variables are inherited by child processes, readable from `/proc/<pid>/environ`, and commonly captured by crash reporters and debug pages that dump the environment. A file is only exposed if something explicitly reads it.

**4. Deployment selector `app: web` vs Service selector `app: webapp` — what fails, do Pods run, does Nginx error, fastest diagnostic command?**

The Pods run normally: the Deployment's selector still matches its own Pod template labels, so `kubectl get pods -l app=web` shows them `Running` and `1/1`. The failure is entirely in the Service. Its selector `app: webapp` matches no Pods, so its endpoints list is empty.

DNS still resolves `web` to the ClusterIP. But with no endpoints, connections to that IP are rejected, and Nginx returns 502 Bad Gateway. The Nginx readiness probe also hits `/`, so it would receive that 502, fail, and mark the Nginx Pod `0/1`. That removes Nginx from its own NodePort Service, so the browser would most likely get a refused connection rather than a visible 502. I saw the same cascade when the web Pods were in CrashLoopBackOff: Nginx sat at `0/1` although Nginx itself was healthy.

The fastest diagnostic is `kubectl get endpoints web`. An empty result while `kubectl get pods -l app=web` shows ready Pods points straight at a selector/label mismatch rather than a broken application. `kubectl describe svc web` then shows the wrong selector.

**5. Is Nginx accurately described as the load balancer? If not, what balances, and what does Nginx contribute?**

No. Nginx resolves `web` once at startup and gets a single address: the web Service's ClusterIP. Every proxied request goes to that one IP. The balancing happens in the kernel. kube-proxy programs rules on the node that rewrite each new connection addressed to the ClusterIP to one of the Service's current endpoints, chosen at random. That's why scaling to 5 replicas spread requests across all five Pods (Task 27) with no change to `nginx.conf`.

Task 27 output:
[paste `uniq -c` counts here]

Nginx genuinely contributes reverse-proxy functions: a single public entry point, client connection termination, `X-Forwarded-For`/`X-Real-IP`/`Host` headers, connect/read timeouts, and a request body limit. It is also the natural place to add TLS, caching, rate limiting or static file serving.

**6. DaemonSet vs Deployment — why DaemonSet suits Nginx, why it's a poor fit for Flask.**

A Deployment runs a chosen number of replicas anywhere in the cluster. A DaemonSet runs exactly one Pod per node and has no `replicas` field; the node count determines the Pod count.

For an edge proxy this is correct. Every node exposes the NodePort, so every node gets its own proxy, and a new node automatically gets one with no manifest change. The same pattern is used for per-node agents such as log collectors and metrics exporters.

For Flask it is wrong, because web capacity should follow load, not node count. On this single-node cluster a DaemonSet could never run the 5 replicas used in Task 26. On a 50-node cluster it would force 50 Flask Pods regardless of demand. It also can't be scaled with `kubectl scale` or a HorizontalPodAutoscaler, which target Deployments.

**7. What makes the web tier safe to scale, and what must change before Redis could scale?**

The web tier is stateless: no Pod holds data that another Pod needs. The request counter lives in Redis, and `INCR` is atomic, so any replica can serve any request and the count stays correct across 2 or 5 Pods. Adding or removing Pods loses nothing.

Redis holds the only copy of the state. Raising its Deployment's `replicas` would create independent Redis instances, each with its own separate counter. The Service would spread requests across them, and the count shown would jump between unrelated values. Before Redis could scale it would need:
- a StatefulSet for stable Pod identity
- PersistentVolumeClaims so data survives restarts
- a replication topology (primary with replicas, plus Sentinel for failover, or Redis Cluster)
- separate Services, so writes go to the primary and reads can go to replicas

### Discussion

**Service abstraction: when is the indirection worth it, and when is it overkill?**

It's worth it whenever Pods churn: multiple replicas, rolling updates, rescheduling after node failure, or autoscaling. In this lab the web tier went from 2 to 5 Pods, and from v1 to v2 during a rolling update, without any consumer changing an address. Without Services, every one of those events would need something to re-discover Pod IPs.

The cost is an extra layer to debug. When the web Pods were crash-looping, the first visible symptom was Nginx at `0/1`, which pointed at the wrong component. Finding the real cause took `get endpoints` and `logs --previous`.

For a small application with one container per tier, no scaling and no rolling updates, the abstraction mostly adds overhead. A single host with Docker Compose gives the same name-based service discovery with far less machinery.

**What does the in-cluster Nginx proxy earn its keep doing? Could an Ingress controller replace it, and what would you lose?**

Here it provides a single entry point, forwarded client headers, timeouts that fail fast when the backend is down, and a request size limit. It is also where TLS termination, caching, rate limiting and static file serving would go.

An Ingress controller could replace it, and on a real cluster it usually would. MicroK8s ships one (`microk8s enable ingress`), and it is itself Nginx-based. It adds:
- declarative `Ingress` resources for host- and path-based routing across many Services
- TLS integration with cert-manager
- routing to Pod endpoints directly, so it balances traffic itself rather than relying on the ClusterIP

What you lose is direct control. Configuration moves from a plain `nginx.conf` into Ingress resources and controller-specific annotations. The proxy is no longer versioned and shipped alongside the app as its own image, and you depend on a cluster-wide component that a single application can't customise freely.

---

## Stretch Goals

### 1. Prove who is really load balancing


### 2. Perform a rolling update


### 3. Try LoadBalancer


### 4. Break the Secret on purpose


### 5. Kill a Pod and time the recovery