# Lab 9.1 — Docker Swarm on AWS

**Paper:** ID72001 Advanced Cloud Computing
**Name:**
**Date:**

---

## Part 1 — Set Up AWS and Terraform Environment

### Task 1: Prepare AWS environment

### Task 2: Prepare Terraform

---

## Part 2 — Provision a Three-Node Cluster with Terraform

### Task 3: Create the Terraform project

### Task 4: Generate and register an SSH key pair

### Task 5: Configure the AWS provider

### Task 6: Look up Ubuntu AMI and default network

### Task 7: Import key pair and create security group

### Task 8: Define the three instances

### Task 9: Apply

---

## Part 3 — Install Docker on Every Node

### Task 10: Install Docker on manager, then each worker

---

## Part 4 — Initialise the Swarm

### Task 11: Initialise on the manager

### Task 12: Join each worker

### Task 13: Verify on the manager


---

## Part 5 — Secrets and the Stack File

### Task 14: Create the secret


### Task 15: Write / obtain the stack file


### Task 16: Copy the application to the manager


### Task 17: Build the application images


### Task 18: Make images available to Swarm nodes


### Task 19: Deploy the stack


---

## Part 6 — Inspecting Placement

### Task 20: See where each service's tasks landed


---

## Part 7 — Placement Constraints and Preferences

### Task 22: Label the idle node


### Task 23: Add a placement constraint


---

## Part 8 — Access, Verify, and Investigate

### Task 24: Load the app in a browser


---

## Part 9 — Clean Up

### Task 25: Tear down the stack and leave the swarm


### Task 26: Destroy every AWS resource


---

## Reflection

**1. What specifically would have broken if you had used each instance's public IP, rather than its private IP, for `--advertise-addr`?**



**2. Contrast how this lab obtained network connectivity between nodes (AWS's default VPC) with how the OpenStack version did (an explicitly created network, subnet, and router). What did the default VPC do for you that you would otherwise have had to configure yourself?**



**3. Why does Docker mount secrets as files under `/run/secrets/` rather than as environment variables, given that an image can already declare environment variables at build time?**



**4. Contrast a placement constraint with a placement preference, using Part 7's task and its stretch goal as your two concrete examples.**



**5. What did the demo application's own on-page password message reveal about the limits of Docker's secret management, even when used correctly?**



**6. Expired AWS credentials mid-session break every subsequent `terraform` and `aws` command with an authentication error, not a networking error. Why is it useful to know that distinction when something suddenly stops working mid-lab?**



---
