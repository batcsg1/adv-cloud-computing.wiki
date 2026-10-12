# ID72001 Lab 11: Deploying a Flask Application as Microservices

## Part 1 – Provision Your AWS Node

### Task 1: Confirm your Learner Lab credentials are active

Extracted my new AWS credentials and successfully authenticated

<img width="548" height="111" alt="image" src="https://github.com/user-attachments/assets/76a22372-6d00-4abd-9db3-c3aa2b4be843" />

### Task 2: Create the key pair and apply the Terraform configuration

Securely copied the microservices code ZIP file from my local machine to my dedicated AWS management machine

<img width="609" height="551" alt="image" src="https://github.com/user-attachments/assets/fbb66f10-5156-4228-9cc7-be1b5a045896" />

Extracted and unzipped the K8s code, and generated the SSH key-pair

<img width="554" height="300" alt="image" src="https://github.com/user-attachments/assets/88f9f0f0-a90b-4da9-b2a7-2efae0760f5a" />

Moved the nested k8s code directory to the correct directory

<img width="632" height="311" alt="image" src="https://github.com/user-attachments/assets/dcade974-715d-42ed-a9b0-e20397665ca4" />

Applied the terraform config

<img width="397" height="358" alt="image" src="https://github.com/user-attachments/assets/67c486c5-0569-45d7-916e-59f73206796f" />

### Task 3: Connect to the node

Connected to the node over SSH

<img width="539" height="354" alt="image" src="https://github.com/user-attachments/assets/c69ff19c-b44f-4a97-8b9e-438d9c6fb1a6" />


## Part 2 – Install MicroK8s and Prepare the Registry


### Task 4: Install Docker and MicroK8s

Installed Docker and microk8s

<img width="356" height="263" alt="image" src="https://github.com/user-attachments/assets/db6d4889-224d-4463-9abb-8c2833763b45" />

<img width="495" height="65" alt="image" src="https://github.com/user-attachments/assets/4338060b-7e9e-4c96-8255-ba9279d26542" />


### Task 5: Enable DNS and the image registry

Enabled local DNS and the local container registry

<img width="539" height="418" alt="image" src="https://github.com/user-attachments/assets/a4792c2e-edf2-4f36-b4da-6d47696280df" />

## Part 4 – Build and Push Three Images

### Task 6: Build and push all three services

SCPed the Flask microservices directory from the management machine to the K8s machine

<img width="328" height="99" alt="image" src="https://github.com/user-attachments/assets/33497514-7eb5-41ae-b059-fd17c7e20345" />

Built all the specified Docker images for the catalog, order and frontend services

<img width="811" height="437" alt="image" src="https://github.com/user-attachments/assets/c95e7d9b-f66a-4009-aade-4f443098fb22" />

Verified the local registry held all three service repos

<img width="553" height="40" alt="image" src="https://github.com/user-attachments/assets/84b5c852-5e01-45a4-938b-83de647d4c6a" />


### Task 7: Confirm the registry holds all three

## Part 5 – Deploy to Kubernetes

### Task 8: Apply all four manifests

Applied the K8s config and retrieved the status of the new K8s pods.

### Task 9: Inspect what you created

Inspected the K8s deployments, services and endpoints

<img width="533" height="268" alt="image" src="https://github.com/user-attachments/assets/2d22f5e8-576b-405a-b96d-57c8f0f46c9d" />


### Task 10: Verify cluster DNS is doing its job

Verified the cluster DNS is working

<img width="822" height="104" alt="image" src="https://github.com/user-attachments/assets/f7a5feac-263d-4346-88df-e140ea57ea28" />

### Task 11: Open the application

Verified I could access the application from my phone

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/c38ef56f-2c7b-47e3-9808-e91e3021fe9b" />

## Part 6 – Scale One Service Independently

### Task 12: Scale only the catalog service

Scaled the catalog service to 5 replicas

<img width="679" height="208" alt="image" src="https://github.com/user-attachments/assets/fc4235e5-2cd9-4c0f-ac71-1ae9f6c4a50c" />

### Task 13: Count which catalog Pods answered

<img width="823" height="154" alt="image" src="https://github.com/user-attachments/assets/4128f2fb-175e-4802-ae77-46f90c38e819" />

### Task 14: Scale back down

Scaled the catalog service back down to 2 replicas

<img width="585" height="233" alt="image" src="https://github.com/user-attachments/assets/227018ab-876e-4a08-a0a4-347a283689bc" />


## Part 7 – Redeploy One Service Without Touching the Others

### Task 15: Change the catalog, and only the catalog

Added a new catalogue

<img width="504" height="331" alt="image" src="https://github.com/user-attachments/assets/4bc7452d-620a-468a-9fdd-9a57f777c612" />

Built and pushed a new version of the Catalog service Docker image

<img width="794" height="493" alt="image" src="https://github.com/user-attachments/assets/d1cdc354-a067-448d-8122-fd3f1b6cab5f" />

Set the replicas with the new Docker image

<img width="770" height="92" alt="image" src="https://github.com/user-attachments/assets/6edcc517-a461-4abe-bcbb-0ac9c1f7b79a" />

### Task 16: Confirm nothing else restarted

<img width="483" height="110" alt="image" src="https://github.com/user-attachments/assets/8681c149-f512-4a2b-b8f9-a815e6756163" />

## Part 8 – Break Things on Purpose

### Task 17: Experiment A — kill the catalog service

<img width="646" height="170" alt="image" src="https://github.com/user-attachments/assets/187b1c31-f59b-406e-9ab0-0146513493a9" />

Verified the catalogue was shown as non-functioning on the frontend.

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/0dcbf231-28f1-4c0e-bebd-f0767ca81503" />

### Task 18: Experiment B — bring it back

<img width="667" height="208" alt="image" src="https://github.com/user-attachments/assets/ff91d236-ac20-440c-8af9-018d1ba246ce" />


### Task 19: Experiment C — kill the datastore, not the service

<img width="537" height="58" alt="image" src="https://github.com/user-attachments/assets/c36cc2bf-2d87-4d9f-a85b-c257e27b4dbf" />

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/68fd6805-a834-4ecc-b0c6-6a24b19f5910" />

### Task 20: Experiment D — restore, and confirm what was lost

Verified the orders showed as gone

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/65bbe73c-a92f-42ba-982d-dae080e62bed" />

## Part 9 – Clean Up

### Task 21: Remove the Kubernetes resources

- Deleted the manifests
- Disabled the local container registry

<img width="674" height="331" alt="image" src="https://github.com/user-attachments/assets/e140ff1e-a7f6-4a64-b6e6-a79c85b13bef" />


### Task 22: Destroy the AWS node

<img width="607" height="551" alt="image" src="https://github.com/user-attachments/assets/b2fc2390-2818-41a4-b233-cfc379c199ea" />

## Wrap-up and Reflection

### Reflection

1. **The frontend connects to `http://catalog:5000` and never to an IP address. Explain the full chain: what publishes that name, what it resolves to, and why the answer stays valid when every catalog Pod is deleted and replaced.**

   Creating the `catalog` Service object makes CoreDNS (the `dns` addon) publish a DNS record for it, `catalog.default.svc.cluster.local`. Each Pod's `/etc/resolv.conf` includes the namespace search domain, so the short name `catalog` resolves too. The name resolves to the Service's ClusterIP, which is a stable virtual IP owned by the Service and not by any Pod. kube-proxy programs iptables rules on the node so that traffic sent to the ClusterIP on port 5000 is forwarded to one of the Service's current ready endpoints. The Service selects those endpoints by label (`app=catalog`). When every catalog Pod is deleted and replaced, the new Pods get new IPs, but they carry the same labels. The Endpoints object updates automatically while the ClusterIP and DNS record stay the same, so the frontend never needs to know about the change.

2. **In Part 6 you scaled the catalog to five replicas while everything else stayed at two. State one concrete benefit of this that Lab 9.1's single-image deployment could not have delivered.**

   Resources can go only where the load is. If product browsing is the hot path, five catalog replicas absorb that load while orders and frontend stay at two. In Lab 9.1's monolith the only option was to scale the whole application, so getting five copies of the catalog logic would also have meant five copies of the order logic and web tier, using memory and CPU for nothing.

3. **In Part 7 the AGE column showed only catalog Pods were replaced. Why does this matter more as an application and the team maintaining it grow larger?**

   As the system grows, more teams own different services. Independent deployability lets each team release on its own schedule without coordinating a whole-application release, re-testing code it didn't change, or risking downtime for unrelated features. A bad release is limited to one service and can be rolled back on its own (`rollout undo deployment/catalog`). Deployments also get smaller and more frequent, which lowers risk per change. In a large monolith every change, however small, redeploys everything and needs everyone to coordinate.

4. **Experiments A and C both removed a component, but the page reported them differently. Explain the difference, and why accurate reporting depended on the order service's Redis timeout settings.**

   - **Experiment A** (catalog at 0 replicas): the catalog Service had no endpoints, so the frontend's request to `catalog:5000` failed. The page marked the catalog unreachable and disabled ordering. The order service, if called, returned `503 catalog service unavailable`.
   - **Experiment C** (redis at 0 replicas): the order service itself was healthy. It answered promptly with HTTP 200 and `store_available: false`, so the page could say "order service healthy, datastore unreachable".

   This difference depended on the Redis client config: 1-second socket timeouts and `Retry(NoBackoff(), retries=0)`. These settings make a dead Redis fail fast, in milliseconds. If redis-py had retried with exponential backoff, the order service could have taken longer than 3 seconds to answer. The frontend's own 3-second timeout would then have fired, and it would have reported "order service not responding", blaming a healthy service. A caller's timeout has to exceed the callee's worst-case response time for errors to point at the real fault.

5. **Service addresses are injected as environment variables rather than written into the images. Describe a concrete situation where this saves you a rebuild.**

   Say you deploy a canary `catalog-v2` Service alongside the existing catalog and want to point one frontend Deployment at it. You change `CATALOG_URL=http://catalog-v2:5000` in the frontend manifest and run `kubectl apply`. Kubernetes rolls the Pods with the new env var, using the exact same `frontend:v1` image. The same applies when promoting an image from staging to production where the hostnames differ. The tested artefact is what gets deployed, with no rebuild that could introduce differences.

6. **Why are catalog, orders and redis all ClusterIP while only frontend is NodePort? Give one security reason and one architectural reason.**

   - **Security:** this minimises the attack surface. Redis has no authentication, and the order and catalog APIs have no access control. Exposing them would let anyone on the internet read or write orders directly, bypassing the frontend. With ClusterIP they can only be reached from inside the cluster.
   - **Architectural:** the frontend is the single entry point, an edge or gateway pattern. Internal services are implementation details that clients shouldn't couple to. Internal APIs can then be changed, split or replaced without breaking external clients, and only one edge component needs external concerns such as TLS or rate limiting.

7. **The order service validates products by calling the catalog over HTTP. List two failure modes this introduces that a simple function call in a monolith would not have, and state how the supplied code handles each.**

   - **Callee down or unreachable** (no endpoints, connection refused, DNS failure): `requests.get` raises `RequestException`. The code catches it and returns `503 {"error": "catalog service unavailable"}` instead of crashing, so it never records an order it can't validate.
   - **Callee slow or hung** (overloaded, network stall): `timeout=3` bounds the wait. The resulting `Timeout` is also a `RequestException`, so it is caught and returns the same 503. Without the timeout, the request thread would block indefinitely, and the order service could stall and cascade the failure up to the frontend.

   A third failure mode is a dropped request or partial network failure, which is handled by the same exception path.

8. **After Experiment D your orders had vanished. What property of the Redis Deployment caused this, and what would you change?**

   Redis ran as a Deployment with no persistent volume, so its data lived only in the container's memory and writable layer. Scaling to 0 destroyed the Pod and the data with it, and the new Pod started empty. I would run Redis as a StatefulSet with a `volumeClaimTemplate` (PersistentVolumeClaim) mounted at `/data`, and enable persistence (AOF with `appendonly yes`, and/or RDB snapshots) so the data survives Pod restarts and rescheduling.

### Discussion

- **This application needs three processes healthy to render one page, where Lab 9.1 needed one. What did that complexity buy, and at what size of system does the trade start to pay off? Would you build a four-person startup's first product this way?**

  It bought independent scaling, independent deployment and rollback, fault isolation through graceful degradation, and per-service dependencies. The costs are network calls that can fail, timeout budgeting, distributed debugging, more images and manifests, and more operational overhead. The trade usually pays off when several teams work on the same system and get in each other's way on releases, or when parts of the system have very different scaling or reliability needs. For a four-person startup's first product, I wouldn't build it this way. A well-structured modular monolith is faster to build and change while the domain boundaries are still unclear. Services can be split out later along boundaries that have proven stable.

- **Each service owns its own data here — the catalog holds products, Redis holds orders, and neither reaches into the other. What would go wrong if two services shared one database, and why is that considered an anti-pattern despite being easier?**

  A shared database couples the services through the schema. If one team renames a column or changes a table, the other service breaks, so deployments have to be coordinated again and independent deployability is lost. Neither service fully owns its data's invariants, because either can write rows that bypass the other's validation logic. The database also becomes a shared bottleneck and a single point of failure, which undoes fault isolation. It's easier in the short term because joins and transactions are simple, but it produces a distributed monolith: all the operational cost of microservices without the independence.

- **You observed graceful degradation when the catalog died. Which parts of that behaviour came from Kubernetes, and which came from how the application code was written? What does that tell you about what an orchestrator can and cannot give you for free?**

  - **From Kubernetes:** stable Service names and ClusterIPs, endpoint updates as Pods come and go, load balancing, restarting failed Pods, and automatic recovery once the catalog was scaled back up, with no frontend restart needed.
  - **From the application code:** timeouts on every call, catching exceptions and returning success flags instead of raising, rendering partial pages and disabling only the affected feature, returning a meaningful 503, and fast-failing Redis settings.

  An orchestrator manages infrastructure-level availability: keeping processes running and routing traffic to them. It can't decide what the application should do when a dependency is missing. Resilience has to be designed into the code. Without that handling, Kubernetes would have kept the frontend running perfectly while it returned 500 errors.

- **Every service-to-service call in this lab is unauthenticated: any Pod in the cluster could call the order service and place orders. Research NetworkPolicy briefly and suggest what you would restrict first, and why that problem barely existed in the monolith.**

  NetworkPolicy objects define allowed ingress and egress for Pods using label selectors, and once a Pod is selected by a policy, any traffic not explicitly allowed is denied. Enforcement needs a CNI that supports policies; MicroK8s uses Calico by default. I would restrict the following first:
  1. **Redis:** allow ingress on 6379 only from `app=orders`. It holds the data and has no authentication, so it's the highest-value target.
  2. **Orders:** allow ingress on 5000 only from `app=frontend`.
  3. **Catalog:** allow ingress only from `app=frontend` and `app=orders`.
  4. Then apply a default-deny ingress policy for the namespace.

  In the monolith, the order logic and the validation logic were function calls inside one process, with no network endpoint for anything else to reach. Only the public HTTP port was exposed. Splitting the application into services turned internal function calls into network APIs, and each one is now an attack surface that has to be secured explicitly.