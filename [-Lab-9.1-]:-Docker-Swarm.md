## Part 1 — Set Up AWS and Terraform Environment

### Task 1: Prepare AWS environment

Created a new instance called `batcsg1-instance` with a key-pair called `batcsg1-keypair`

Got the `.pem` file for the key-pair and saved it to my User's SSH directory

<img width="862" height="216" alt="image" src="https://github.com/user-attachments/assets/6a3f7915-08f1-4ae2-80bf-8e8de6432b0c" />

SSHed into the machine using the `.pem` file for authentication

<img width="746" height="18" alt="image" src="https://github.com/user-attachments/assets/6605ed56-2219-4362-8a5b-e103c756f276" />

<img width="628" height="513" alt="image" src="https://github.com/user-attachments/assets/8261ab61-9f37-4459-baea-5d025f113548" />

Installed the AWS CLI

```bash
sudo apt install -y awscli
```

<img width="423" height="42" alt="image" src="https://github.com/user-attachments/assets/5d2d2c4b-8eb3-48ab-88d1-2923a3666bc1" />

Created my AWS credentials and config files

<img width="302" height="67" alt="image" src="https://github.com/user-attachments/assets/cf9c85ad-e49d-4eea-bc76-b60402a418fb" />

Authenticated into AWS with my AWS account using:
```bash
aws sts get-caller-identity
```


### Task 2: Prepare Terraform

Had to install Terraform manually

```bash
sudo apt update
sudo apt install -y gnupg software-properties-common curl lsb-release

curl -fsSL https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update
sudo apt install -y terraform
terraform -version
```
Verified I installed Terraform

<img width="245" height="43" alt="image" src="https://github.com/user-attachments/assets/76d7743e-0e5c-48c2-8248-09b6e0077bcc" />


---

## Part 2 — Provision a Three-Node Cluster with Terraform

### Task 3: Create the Terraform project

Created the directory for the Terraform project

<img width="295" height="55" alt="image" src="https://github.com/user-attachments/assets/9c867cf6-f0f6-4607-9319-8f5093a60ce7" />

### Task 4: Generate and register an SSH key pair

<img width="392" height="77" alt="image" src="https://github.com/user-attachments/assets/b3e13a89-9739-4d4a-a1df-91b840d264d0" />

### Task 5: Configure the AWS provider

Created `provider.tf`

<img width="509" height="190" alt="image" src="https://github.com/user-attachments/assets/efbeaf44-5f97-482f-b789-e73cbc055a91" />


### Task 6: Look up Ubuntu AMI and default network

Created `main.tf` with two data sources

<img width="490" height="208" alt="image" src="https://github.com/user-attachments/assets/4e36f156-b6b2-4eb2-87e9-eafd84225a80" />


### Task 7: Import key pair and create security group

Imported the key pair and created a security group 

<img width="438" height="565" alt="image" src="https://github.com/user-attachments/assets/f50ec685-9dec-47b5-a632-a1ae5764d101" />



### Task 8: Define the three instances

Defined three instances: 1 manager and two workers.

<img width="399" height="394" alt="image" src="https://github.com/user-attachments/assets/bfd716f5-5950-4da9-a49a-7613e18fc134" />


### Task 9: Apply

```bash
terraform init
terraform plan
terraform apply
```

Initializing the Terraform backend

<img width="431" height="238" alt="image" src="https://github.com/user-attachments/assets/b1e39bbe-cb1d-4bef-89d6-4c00430e3c61" />

Showing the Terraform plan

<img width="367" height="567" alt="image" src="https://github.com/user-attachments/assets/d9f9d7dc-687b-4150-8e20-6b11af34561e" />

Applying the Terraform config

<img width="445" height="172" alt="image" src="https://github.com/user-attachments/assets/65264a45-ec73-4380-92c1-2f7c5a56db01" />

<img width="352" height="107" alt="image" src="https://github.com/user-attachments/assets/c7908981-3fcb-4280-bf65-29bd58e95b0a" />

---

## Part 3 — Install Docker on Every Node

### Task 10: Install Docker on manager, then each worker

SSH'ed into the manager and installed Docker

Installed Docker across the manager and 2 worker machines.

<img width="322" height="95" alt="image" src="https://github.com/user-attachments/assets/d65bcb76-2134-4377-872f-cd036ad9d10d" />

<img width="854" height="681" alt="image" src="https://github.com/user-attachments/assets/f26a765f-45ee-4f82-b631-1ac44bb4500c" />

---

## Part 4 — Initialise the Swarm

### Task 11: Initialise on the manager

Created the Docker Swarm on the manager

<img width="443" height="102" alt="image" src="https://github.com/user-attachments/assets/684e9c99-b333-4d18-9c9d-85c51be1e372" />


### Task 12: Join each worker

<img width="847" height="353" alt="image" src="https://github.com/user-attachments/assets/347e940b-5c1c-4b8c-bb6f-1caec5c3ee01" />

### Task 13: Verify on the manager

<img width="457" height="170" alt="image" src="https://github.com/user-attachments/assets/7de181a0-4590-427e-b21a-344be6d31445" />

---

## Part 5 — Secrets and the Stack File

### Task 14: Create the secret

<img width="432" height="71" alt="image" src="https://github.com/user-attachments/assets/0a61a0dd-5cd0-4176-b1f6-3207bfdaf2e4" />

### Task 15: Write / obtain the stack file

SCPed the `lab9.1.zip` to my management instance

<img width="733" height="90" alt="image" src="https://github.com/user-attachments/assets/a8ec0a2c-5917-4277-8a50-128753eaf582" />

SCPed the `lab9.1.zip` to my Docker Swarm manager

<img width="596" height="47" alt="image" src="https://github.com/user-attachments/assets/e791798c-159a-4397-95fc-79082de7345d" />

<img width="245" height="49" alt="image" src="https://github.com/user-attachments/assets/4fe6a25c-94cd-4910-b1ae-91907d2eeae8" />

Installed `unzip` on the Docker management node and extracted the contents of the ZIP file

<img width="531" height="481" alt="image" src="https://github.com/user-attachments/assets/04ac7f78-f9d4-4153-a397-039b9a357874" />

Verified the extracted directory was on the Docker master

<img width="378" height="120" alt="image" src="https://github.com/user-attachments/assets/eb079e65-8df8-42d1-beb2-6b8b892ed3da" />


### Task 17: Build the application images

Built the web Docker Swarm image

<img width="574" height="311" alt="image" src="https://github.com/user-attachments/assets/55aaa841-beb2-4ec0-88ad-d8f80525128c" />

Built the custom Nginx reverse proxy Docker image

<img width="572" height="454" alt="image" src="https://github.com/user-attachments/assets/5defa1a0-5a20-4f7b-a6f5-902de3728b04" />


### Task 18: Make images available to Swarm nodes

Authenticated into Docker Hub using:

```bash
docker login
```

<img width="530" height="184" alt="image" src="https://github.com/user-attachments/assets/8746a341-be34-408f-b643-89fd508eb448" />

Uploaded the web and Nginx images to Docker Hub

<img width="542" height="301" alt="image" src="https://github.com/user-attachments/assets/a9b1ab45-1625-4eda-88a5-2d365c31bf51" />


### Task 19: Deploy the stack

<img width="514" height="47" alt="image" src="https://github.com/user-attachments/assets/ea0037ef-c361-4161-8149-baadab3382a4" />

Changed the values of the images to contain my username

<img width="302" height="173" alt="image" src="https://github.com/user-attachments/assets/ed9db91d-cc17-4098-ae49-e217a1e26ae0" />

Deployed, and verified the newly created Swarm stack.

<img width="593" height="286" alt="image" src="https://github.com/user-attachments/assets/64253d40-3605-4a82-ba7a-24ec6a065cc9" />


---

## Part 6 — Inspecting Placement

### Task 20: See where each service's tasks landed

<img width="604" height="496" alt="image" src="https://github.com/user-attachments/assets/79b307e6-f76c-471a-aaff-d81552644aca" />

### Task 21: Confirm from the containers themselves

<img width="833" height="56" alt="image" src="https://github.com/user-attachments/assets/81542f7d-aaa7-4134-a6b0-36fc77401cb1" />

---

## Part 7 — Placement Constraints and Preferences

### Task 22: Label the idle node

Labelled the node IDs from the manager

<img width="556" height="54" alt="image" src="https://github.com/user-attachments/assets/bc27b7bb-731e-4538-ac2e-1c78202cc4bf" />

<img width="539" height="71" alt="image" src="https://github.com/user-attachments/assets/7554a9e1-4271-4fa4-bee3-5c763a854556" />


### Task 23: Add a placement constraint

Added a placement constraint inside of the `docker-compose.yml` file

<img width="273" height="164" alt="image" src="https://github.com/user-attachments/assets/e02d1cc1-6dfc-4de3-ac4b-f7b312ac54da" />

<img width="755" height="188" alt="image" src="https://github.com/user-attachments/assets/6e028cfc-0353-47c0-88e5-dd3c2f2dcec9" />


---

## Part 8 — Access, Verify, and Investigate

### Task 24: Load the app in a browser

Verified I could access the web application from the manager and 2 worker nodes via their Public IPs

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/002b92a6-9789-4846-a68a-f99b0cf79005" />

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/8dbbc6e4-6766-4ecb-b83c-0fe61f11df4c" />

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/8cdf39cb-1d2f-44e2-8f83-76b97a61dce2" />

Verified I could access the application via one of the AWS public DNS names.

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/3be9d3a4-2125-423a-83b0-26b3af390af4" />

---

## Part 9 — Clean Up

### Task 25: Tear down the stack and leave the swarm

Killed the swarm on the manager

<img width="293" height="81" alt="image" src="https://github.com/user-attachments/assets/b989acc1-6d78-4808-83f1-e77437a82726" />

Left the swarm on the workers

<img width="807" height="361" alt="image" src="https://github.com/user-attachments/assets/b30f0347-fa0c-4d89-bd6b-633def4abb78" />

Manager left the swarm

<img width="334" height="32" alt="image" src="https://github.com/user-attachments/assets/0a0b0a95-3dae-4f42-ab84-a5cd419c5ce9" />


### Task 26: Destroy every AWS resource


---

## Reflection

**1. What specifically would have broken if you had used each instance's public IP, rather than its private IP, for `--advertise-addr`?**

The command would have failed immediately. An EC2 public IP is a NAT mapping at the VPC
edge, not an address configured on the instance's interface, so the Docker daemon cannot
bind to it. Even if it could, the advertise address is what the manager gives workers as
the cluster endpoint, so join, gossip and overlay traffic would route out to the internet
and back — arriving from a public source address that the `self = true` security group
rules do not match, so it would be dropped. Public IPs also change on stop/start, leaving
a stale address baked into the cluster.

**2. Contrast how this lab obtained network connectivity between nodes (AWS's default VPC) with how the OpenStack version did (an explicitly created network, subnet, and router). What did the default VPC do for you that you would otherwise have had to configure yourself?**

OpenStack required building it by hand: a network, a subnet, a router, an external gateway
attachment, and floating IPs for outside access. AWS's default VPC ships all of that
pre-wired — a subnet per AZ, an internet gateway, a default route to it, DNS, and
auto-assigned public IPs. Putting all three instances in the same default subnet was the
entire networking requirement. The only network resource I still had to define was the
security group, because that is a workload-specific policy rather than generic plumbing.
The trade-off is that the default VPC is shared and permissive; a real deployment would
build a dedicated one to control what AWS decided here.

**3. Why does Docker mount secrets as files under `/run/secrets/` rather than as environment variables, given that an image can already declare environment variables at build time?**

Environment variables leak: they show up in `docker inspect`, in `/proc/<pid>/environ`,
in every child process, and in crash dumps and logs. A build-time `ENV` is worse — it is
baked into an image layer, visible via `docker history` to anyone who pulls the image, and
can only be rotated by rebuilding. The file mechanism keeps the secret encrypted in the
manager's Raft store, sends it only to nodes running a service explicitly granted access,
and mounts it on in-memory tmpfs that never touches the host disk or the image. Access is
scoped per service, and rotation needs only a redeploy. The cost is that the application
must read a file path instead of an environment variable.

**4. Contrast a placement constraint with a placement preference, using Part 7's task and its stretch goal as your two concrete examples.**

A constraint is a hard filter applied before scheduling — non-matching nodes are removed
from the candidate set, and if none qualify the tasks stay `Pending`. In Part 7 I labelled
the idle worker `mylabel=true` and constrained web with `node.labels.mylabel == true`;
both replicas moved onto that one node and nothing ran elsewhere. That guarantees location
but destroys the redundancy two replicas were meant to provide, since no other node can
take over.

A preference is a soft weighting applied after filtering. A `spread` preference over a
label asks Swarm to balance tasks across the label's distinct values but never makes a
node ineligible — if the distribution is unachievable, the task is scheduled anyway.
In short: a constraint decides where a task is *allowed* to run, a preference only decides
how tasks are *balanced* among the places already allowed.

**5. What did the demo application's own on-page password message reveal about the limits of Docker's secret management, even when used correctly?**

The page printed the password in plain text to any visitor, despite Docker having done
everything correctly — encrypted at rest, scoped to the granted service, delivered as a
tmpfs file, never in the image or an environment variable. Docker's guarantee ends the
moment the application reads the file; from there the secret is ordinary data in process
memory and the platform has no say in what happens to it. Secret management is controlled
delivery, not containment: the weakest link is the code consuming the secret, not the
mechanism supplying it.

**6. Expired AWS credentials mid-session break every subsequent `terraform` and `aws` command with an authentication error, not a networking error. Why is it useful to know that distinction when something suddenly stops working mid-lab?**

Learner Lab credentials are short-lived, so when they lapse every AWS call fails at once —
a pattern that looks like an infrastructure fault and invites the wrong diagnosis. Reading
the error type settles it: `ExpiredToken` or `UnauthorizedOperation` means refresh the
session, a thirty-second fix; timeouts or DNS failures mean a real network problem.
Confusing the two wastes time on VPC configuration that was never broken, and risks a
destructive `destroy`/`apply` cycle to solve a credentials issue. It also tells you what
is still fine — expired credentials break only the AWS control plane, while the running
instances, SSH sessions and Swarm cluster are untouched. The one-command check is
`aws sts get-caller-identity`.



---
