# ID72001 Lab 11: Deploying a Flask Application as Microservices

## Part 1 – Provision Your AWS Node

### Task 1: Confirm your Learner Lab credentials are active

### Task 2: Create the key pair and apply the Terraform configuration

### Task 3: Connect to the node

## Part 2 – Install MicroK8s and Prepare the Registry

### Task 4: Install Docker and MicroK8s

### Task 5: Enable DNS and the image registry

## Part 3 – The Application Code

### 3.1 The catalog service

### 3.2 The order service

### 3.3 The frontend

## Part 4 – Build and Push Three Images

### Task 6: Build and push all three services

### Task 7: Confirm the registry holds all three

## Part 5 – Deploy to Kubernetes

### Task 8: Apply all four manifests

### Task 9: Inspect what you created

### Task 10: Verify cluster DNS is doing its job

### Task 11: Open the application

## Part 6 – Scale One Service Independently

### Task 12: Scale only the catalog service

### Task 13: Count which catalog Pods answered

### Task 14: Scale back down

## Part 7 – Redeploy One Service Without Touching the Others

### Task 15: Change the catalog, and only the catalog

### Task 16: Confirm nothing else restarted

## Part 8 – Break Things on Purpose

### Task 17: Experiment A — kill the catalog service

### Task 18: Experiment B — bring it back

### Task 19: Experiment C — kill the datastore, not the service

### Task 20: Experiment D — restore, and confirm what was lost

## Part 9 – Clean Up

### Task 21: Remove the Kubernetes resources

### Task 22: Destroy the AWS node

## Wrap-up and Reflection

### Reflection

1. The frontend connects to `http://catalog:5000` and never to an IP address. Explain the full chain: what publishes that name, what it resolves to, and why the answer stays valid when every catalog Pod is deleted and replaced.

2. In Part 6 you scaled the catalog to five replicas while everything else stayed at two. State one concrete benefit of this that Lab 9.1's single-image deployment could not have delivered.

3. In Part 7 the AGE column showed only catalog Pods were replaced. Why does this matter more as an application and the team maintaining it grow larger?

4. Experiments A and C both removed a component, but the page reported them differently. Explain the difference, and why accurate reporting depended on the order service's Redis timeout settings.

5. Service addresses are injected as environment variables rather than written into the images. Describe a concrete situation where this saves you a rebuild.

6. Why are catalog, orders and redis all ClusterIP while only frontend is NodePort? Give one security reason and one architectural reason.

7. The order service validates products by calling the catalog over HTTP. List two failure modes this introduces that a simple function call in a monolith would not have, and state how the supplied code handles each.

8. After Experiment D your orders had vanished. What property of the Redis Deployment caused this, and what would you change?

### Discussion

- This application needs three processes healthy to render one page, where Lab 9.1 needed one. What did that complexity buy, and at what size of system does the trade start to pay off? Would you build a four-person startup's first product this way?

- Each service owns its own data here — the catalog holds products, Redis holds orders, and neither reaches into the other. What would go wrong if two services shared one database, and why is that considered an anti-pattern despite being easier?

- You observed graceful degradation when the catalog died. Which parts of that behaviour came from Kubernetes, and which came from how the application code was written? What does that tell you about what an orchestrator can and cannot give you for free?

- Every service-to-service call in this lab is unauthenticated: any Pod in the cluster could call the order service and place orders. Research NetworkPolicy briefly and suggest what you would restrict first, and why that problem barely existed in the monolith.