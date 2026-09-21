## Part 1 – Provision Your AWS Node

Setup a new EC2 instance

### Task 1: Confirm Learner Lab credentials

Authenticated into AWS using `aws sts get-caller-identity`

### Task 2: Terraform configuration (one instance)

<img width="369" height="240" alt="image" src="https://github.com/user-attachments/assets/a484e8e9-d392-44fd-8a80-18e2240250d1" />

Created `provider.tf`

<img width="396" height="202" alt="image" src="https://github.com/user-attachments/assets/480872aa-81ac-4e0e-b1c1-c6389ca7e866" />

Created `main.tf`

<img width="456" height="333" alt="image" src="https://github.com/user-attachments/assets/5c04fcb6-cf6c-461a-aae9-44db448444c3" />



### Task 3: Apply and connect

Initialized Terraform and applied the config

<img width="286" height="100" alt="image" src="https://github.com/user-attachments/assets/029d0e51-4c7b-4b46-9853-f9325181f98d" />

<img width="404" height="163" alt="image" src="https://github.com/user-attachments/assets/e1adcb95-2b2b-4319-a751-2a34bb67b14a" />

SSHed into the new node

<img width="418" height="476" alt="image" src="https://github.com/user-attachments/assets/d52e028e-7381-401a-bf69-42e562bed2ba" />


---

## Part 2 – Install Docker and MicroK8s

### Task 4: Install Docker (Snap)

Installed Docker

<img width="396" height="348" alt="image" src="https://github.com/user-attachments/assets/741a27b9-ebd9-4184-8ebe-4003f89cdf49" />

### Task 5: Install MicroK8s

Installed `microk8s` from Snap

<img width="361" height="93" alt="image" src="https://github.com/user-attachments/assets/477a087e-7da9-4e3a-9882-2a94119ad5c7" />

Added my user the `microk8s` group

<img width="346" height="163" alt="image" src="https://github.com/user-attachments/assets/be980452-010b-4c90-8da0-65cbf1599c8b" />

---

## Part 3 – Deploy a Bare Pod

### Task 6: Pod manifest (`hello-pod.yml`)

<img width="392" height="132" alt="image" src="https://github.com/user-attachments/assets/8a6209e6-ac6e-4fed-87d4-dd1a6e597a73" />

### Task 7: Deploy it

Applied the YAML file and got my new pod showing up

<img width="346" height="86" alt="image" src="https://github.com/user-attachments/assets/d43c93ff-62c9-4c5c-89ea-3c3f43f410e2" />


### Task 8: Inspect and log it

Inspected the pod using:

```bash
microk8s kubectl describe pods hello-pod
```

<img width="575" height="449" alt="image" src="https://github.com/user-attachments/assets/f963c062-9dff-4aa2-8302-491126e9431f" />


### Task 9: Remove the pod

<img width="386" height="55" alt="image" src="https://github.com/user-attachments/assets/75ecfad0-7fc8-4382-a5fb-2cabf0e0b746" />


---

## Part 4 – Custom Flask App as a Deployment

### Task 10: Flask application

Created `app.py` inside of `~/flask-k8s`

<img width="381" height="166" alt="image" src="https://github.com/user-attachments/assets/47c6b305-42bd-44f0-9d3f-ca8269f74621" />


### Task 11: Dockerfile and build

Created the `Dockerfile`

<img width="421" height="146" alt="image" src="https://github.com/user-attachments/assets/34ac0ac9-21bc-478f-9308-8455ff53773b" />

Failed to build when running: `docker build -t my-python-app:latest .`

<img width="603" height="429" alt="image" src="https://github.com/user-attachments/assets/c09e3824-db3d-4872-a22e-6af2e1947ced" />

Had to add `flask` to a `requirements.txt` file, and rebuilt the Flask Docker image.

<img width="595" height="261" alt="image" src="https://github.com/user-attachments/assets/9c92f9a9-bee8-4061-9211-eef03b66cc72" />


### Task 12: Push to MicroK8s registry

Enabled the local `microk8s` registry

<img width="463" height="279" alt="image" src="https://github.com/user-attachments/assets/3b009246-a7ff-41b2-8079-38ef36d2bc9b" />

Tagged and pushed the custom Flask image to the local `microk8s` registry

<img width="563" height="210" alt="image" src="https://github.com/user-attachments/assets/b1df4e98-f093-4147-9774-078853d593d2" />


### Task 13: Deployment manifest (`deployment.yml`)

<img width="403" height="264" alt="image" src="https://github.com/user-attachments/assets/cfd9c3d6-2556-48a5-9f45-42afa637f314" />

### Task 14: Service manifest (`service.yml`)

<img width="411" height="198" alt="image" src="https://github.com/user-attachments/assets/82ad0e01-887e-4a80-898c-910de180297f" />

### Task 15: Apply and verify

Applied and verified the app service was present

<img width="429" height="126" alt="image" src="https://github.com/user-attachments/assets/c6f1277c-46f0-400c-9485-df291134cb17" />


### Task 16: Access from outside

Couldn't access from outside using the public IP or the public DNS because I didn't have mobile data

### Task 17: Scale the deployment

<img width="602" height="128" alt="image" src="https://github.com/user-attachments/assets/97ad41dd-a23f-425c-a59c-5bf132f6afa0" />


---

## Part 5 – Clean Up

### Task 18: Remove Kubernetes resources

<img width="546" height="177" alt="image" src="https://github.com/user-attachments/assets/d11f9fc4-4e79-43bb-b322-eb9d1fec8853" />

### Task 19: Destroy the AWS node

<img width="383" height="471" alt="image" src="https://github.com/user-attachments/assets/2fe9a82a-6c38-4b5a-84a7-0e8e20c9399e" />

Verified the node and associated key pair were destroyed successfully

<img width="472" height="215" alt="image" src="https://github.com/user-attachments/assets/7a854f93-3d8e-4418-841d-c93fdf2da14a" />


---

## Reflection

1. **Why did the bare Pod need no Service for logs/describe, but the Deployment needed one for HTTP?**
   `logs` and `describe` go through the Kubernetes API server, which reads Pod info directly, so no network path to the Pod is needed. HTTP traffic from outside needs a stable address and an open port on the node, which only a Service provides.

2. **Why was `docker build` alone not enough for MicroK8s?**
   Docker and MicroK8s use separate image stores. `docker build` only saves the image to Docker's cache, which MicroK8s's containerd can't see. The image has to be pushed to the MicroK8s registry (or imported) first.

3. **What breaks if `selector.matchLabels` (Deployment) and `selector` (Service) differ?**
   The Service would match no Pods, so it would have no endpoints. The Deployment would still run its Pods fine, but requests to port 30000 would fail because the Service has nothing to route to.

4. **Swarm scaling (Lab 8.1) vs Kubernetes scaling (Part 4) — what must stay the same?**
   Swarm scales by changing `deploy.replicas` on a service, and routing is built into the same object. Kubernetes scales the Deployment, and the separate Service picks up the new Pods through labels. In Swarm the service name and published port must stay the same. In Kubernetes the Pod labels must keep matching the Service selector.

## Discussion

- **Deployment/Service separation vs Swarm's single `deploy:` block — gains and losses:**
  **Gains:** each part can be managed separately. You can change or replace how Pods run without touching how they're reached, and one Service can front Pods from different Deployments. **Losses:** more files and more YAML, and more room for mismatches like label typos. Swarm's single block is quicker for simple apps.

- **"Full Kubernetes" on a single host — what changes on a multi-node cluster?**
  MicroK8s runs the real Kubernetes components, not a cut-down version. On a multi-node cluster the same manifests would work unchanged, but Pods would be spread across nodes, NodePort would open on every node, and you'd get real failover if a node died. The container images would also need to be in a registry that all nodes can reach, since `localhost:32000` only works on one machine.

- **What Ingress does, and why defer it:**
  Ingress routes external HTTP/HTTPS traffic to different Services based on hostname or URL path, using one entry point instead of many NodePorts. It's deferred because it needs an Ingress controller installed and adds another layer. It's easier to learn once Pods, Deployments and Services are understood.