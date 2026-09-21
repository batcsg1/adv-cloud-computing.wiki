## Part 1 – Provision Your AWS Node

### Task 1: Confirm Learner Lab credentials


### Task 2: Terraform configuration (one instance)


### Task 3: Apply and connect

---

## Part 2 – Install Docker and MicroK8s

### Task 4: Install Docker (Snap)


### Task 5: Install MicroK8s

---

## Part 3 – Deploy a Bare Pod

### Task 6: Pod manifest (`hello-pod.yml`)


### Task 7: Deploy it


### Task 8: Inspect and log it

### Task 9: Remove the pod

---

## Part 4 – Custom Flask App as a Deployment

### Task 10: Flask application


### Task 11: Dockerfile and build


### Task 12: Push to MicroK8s registry


### Task 13: Deployment manifest (`deployment.yml`)


### Task 14: Service manifest (`service.yml`)


### Task 15: Apply and verify


### Task 16: Access from outside

### Task 17: Scale the deployment

---

## Part 5 – Clean Up

### Task 18: Remove Kubernetes resources


### Task 19: Destroy the AWS node



---

## Reflection
1. Why did the bare Pod need no Service for logs/describe, but the Deployment needed one for HTTP?
   -
2. Why was `docker build` alone not enough for MicroK8s?
   -
3. What breaks if `selector.matchLabels` (Deployment) and `selector` (Service) differ?
   -
4. Swarm scaling (Lab 8.1) vs Kubernetes scaling (Part 4) — what must stay the same?
   -

## Discussion
- Deployment/Service separation vs Swarm's single `deploy:` block — gains and losses:
  -
- "Full Kubernetes" on a single host — what changes on a multi-node cluster?
  -
- What Ingress does, and why defer it:
  -