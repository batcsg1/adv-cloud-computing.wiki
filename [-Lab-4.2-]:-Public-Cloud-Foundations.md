# Lab 4.2 - Public Cloud Foundations

## Part A - Launch Your First VM with the Console

### A1 - Launch an instance with the console wizard

#### Task 1: Walk the launch wizard, reading every field

Created a EC2 instance with the following configuration:
- Name: `sb-console-web`
- Application and OS Image (AMI): Amazon Linux 2023
- Type: `t3.micro`
- Key Pair: An ED25519 key pair called `sb-console-key` and saved the private key as `.pem` file.
- Network settings:
  - VPC ID: `vpc-08109c6caf4b6187d`
  - Auto-assigned a public IP
  - Subnet ID: `subnet-0c86630c9e417d047`
  - Security Group: `sb-console-sg`
  - SSH rule: Source: `My IP`
- Storage:
  - Volume size: 8 GiB
- Summary:

<img width="626" height="626" alt="image" src="https://github.com/user-attachments/assets/352127b9-8fe2-4565-bdea-b4a62d3748bf" />

### A2 - Study the machine you just made
#### Task 2: Record the key attributes of your instance

<img width="663" height="740" alt="image" src="https://github.com/user-attachments/assets/cf7a99f5-33ac-4bb3-99d6-c26c15256d04" />

| Attribute | Category | Value |
|---|---|---|
| Instance ID | Details | i-008d596aa5c837fe4 |
| Instance state | Details | Running |
| Instance type | Details | t3.micro |
| AMI ID | Details | ami-0bdc7d025135d7b49 |
| AMI name | Details | al2023-ami-2023.12.20260803.3-kernel-6.18-x86_64 |
| Architecture | Details | x86_64 (per AMI name/kernel) |
| Platform details | Details | Linux/UNIX |
| Availability Zone | Details | us-east-1f |
| VPC ID | Networking | vpc-08109c6caf4b6187d |
| Subnet ID | Networking | subnet-0c86630c9e417d047 |
| Public IPv4 address | Networking | 13.222.12.4 |
| Private IPv4 address | Networking | 172.31.67.58 |
| Public IPv4 DNS | Networking | ec2-13-222-12-4.compute-1.amazonaws.com |
| Key pair name | Details | sb-console-key |
| Security groups | Security | sg-034557de05368c029 (sb-console-sg) |
| IAM role | Security | – (none attached) |
| Root device name / type | Storage | /dev/xvda, EBS |
| EBS volume ID | Storage | vol-0a81a1852a61ca42b |
| Network interface (ENI) | Networking | Not visible in provided screenshots |
| Launch time | Details | Mon Aug 17 2026 20:43:33 GMT+1200 (NZST) |
| Tags | Tags | Name: sb-console-web |

### A3 - From console fields to CLI parameters

### Reflection

**1. Wizard defaults and production risks**

| Default | What was chosen | Risk if accepted blindly in production |
|---|---|---|
| VPC | Default VPC (vpc-08109c6caf4b6187d) | Default VPCs are flat, permissive, and shared across the account — no proper network segmentation between workloads |
| Subnet | subnet-0c86630c9e417d047 | Could be a public subnet, unintentionally exposing instances that should be internal-only |
| Availability Zone | us-east-1f | Single-AZ placement means no fault tolerance — an AZ outage takes the instance down with no failover |
| Root volume size | 8 GiB | May be undersized for a real workload, forcing an emergency resize later |
| Public IP setting | Auto-assign enabled (13.222.12.4) | Instance gets a public IP by default, increasing attack surface if it wasn't meant to be internet-facing |

**2. Public vs. private IPv4 after stop/start**

The **private IPv4 (172.31.67.58)** stays the same after a stop/start, since it's tied to the ENI within the subnet. The **public IPv4** is released back to AWS's pool on stop and a new one is assigned on start (unless an Elastic IP is attached). This matters because anything hardcoded to connect via the old public IP — DNS records, SSH configs, bookmarks — breaks after a restart unless an Elastic IP or DNS name is used instead.

**3. Root volume as a separate `vol-` resource**

Listing the root volume as its own EBS resource (`vol-0a81a1852a61ca42b`) shows that compute and storage are decoupled — the volume is network-attached storage with its own lifecycle, independent of the instance. It can persist after termination (if "delete on termination" is off), be detached, snapshotted, or reattached elsewhere. This differs from a typical Xen setup, where the virtual disk is often a local file-backed or LVM-backed image tied more tightly to the host and VM — EBS instead behaves like SAN-style storage that can move between hosts.


## Part B - Connect to Your VM

### B1 - Option 1: SSH from macOS, Linux, or Windows with OpenSSH

#### Step 1: Connect with the .pem key

<img width="685" height="316" alt="image" src="https://github.com/user-attachments/assets/1e5e9a1d-b861-44d8-a768-a68ff50ef843" />

### B4 - The same facts from inside the machine

#### Step 3: Query the instance metadata service

<img width="570" height="620" alt="image" src="https://github.com/user-attachments/assets/44cda2ba-1327-4f77-8610-e838b9cc4b3b" />

## Part C - Configure the AWS CLI on Your VM

#### Step 4: Install the AWS CLI (if it is not already there)

Verified AWS CLI was installed:

<img width="570" height="58" alt="image" src="https://github.com/user-attachments/assets/139b54b3-2d84-4b80-b2d7-0933623b71eb" />

#### Step 5: Give the CLI your credentials

<img width="443" height="75" alt="image" src="https://github.com/user-attachments/assets/cbbd66ed-c9b6-4797-9ea7-88fcfc172ebc" />

<img width="645" height="119" alt="image" src="https://github.com/user-attachments/assets/cfa6e06b-acfa-4190-9bb1-a71bf6bbb3ee" />

#### Step 6: Inspect the files you just created, then verify

<img width="373" height="152" alt="image" src="https://github.com/user-attachments/assets/f69d5b7c-bd0e-4e2e-8b0c-a1c31023e100" />

<img width="648" height="108" alt="image" src="https://github.com/user-attachments/assets/1da385c9-7b0f-4cca-8b85-60f70ac48e4b" />

#### Step 7: Read your instance’s attributes back a third way

<img width="898" height="269" alt="image" src="https://github.com/user-attachments/assets/69233ae0-026f-453f-97d4-f194f93cbc8b" />

The root device is placed at `/dev/xvda` is the virtual disk containing the instance's file-system. And it is similar to the layout of the Xen VMs we made.

## Part D - Identity: Exploring IAM in the Console and the CLI

### Task 3: Observe IAM configuration in the AWS Management Console

<img width="686" height="358" alt="image" src="https://github.com/user-attachments/assets/640cf8be-7a24-4630-8860-516c7f5d28c2" />

This policy allows all us (students) to perform the tasks on AWS specified in this lab such as creating, launching and modifying EC2 instances.
It explicitly denies us to access or modify the policies themselves as shown below:

<img width="752" height="237" alt="image" src="https://github.com/user-attachments/assets/d568f2ce-cbda-44ca-93c4-c1eebf4a5b91" />


### Task 4: See the same identity information from the CLI

<img width="925" height="238" alt="image" src="https://github.com/user-attachments/assets/2345e9bb-f543-4897-8a6b-3971a977126c" />

`aws sts get-caller-identity` shows I'm operating as an **assumed role** (`assumed-role/voclabs/user4376801=Samuel_Batchelor`), not an IAM user — matching the console. This explains the earlier errors: `list-users` was empty because no IAM users exist, and `list-attached-user-policies` failed because "Samuel_Batchelor" is a session name, not a real user. The refusal confirms the lab uses temporary role-based credentials rather than long-lived IAM users.

### Challenge Task: Retrieve a policy document with the CLI

Listed the policies as text output

```bash
aws iam list-policies --scope Local \
  --query 'Policies[].[PolicyName,Arn,DefaultVersionId]' --output text
```

<img width="909" height="101" alt="image" src="https://github.com/user-attachments/assets/e6ec8213-e40c-4df7-b59b-b6d511b860a7" />


Retrived a policy document and output it to a JSON file

```bash
aws iam get-policy-version \
  --policy-arn arn:aws:iam::642562149745:policy/c220907a5570868l15921351t1w642562149745-VocLabPolicy3-XBJGFlxmnyhl \
  --version-id v1 \
  --query 'PolicyVersion.Document' \
  --output json > vocLabPolicy1.json
```

<img width="950" height="92" alt="image" src="https://github.com/user-attachments/assets/1a0eb4ff-b98d-4c66-b5db-2cfd58e70ce9" />


## Part E - Launching a Second Instance from the CLI

### Step 8: Create a key pair

<img width="419" height="79" alt="image" src="https://github.com/user-attachments/assets/ac67fb22-8153-44f8-b731-ac01aea54209" />

<img width="418" height="21" alt="image" src="https://github.com/user-attachments/assets/3987d495-13b8-4b0c-9bed-2fabdf253ea9" />


### Step 9: Find a current Amazon Linux AMI ID

<img width="625" height="122" alt="image" src="https://github.com/user-attachments/assets/30bdcd87-42ac-4d5b-9eb9-d64bcdc4ce5e" />

AMI ID mentioned in Task 2: `ami-0bdc7d025135d7b49`

### Step 10: Launch the instance via the CLI

```bash
aws ec2 run-instances \
  --image-id ami-0260fb21be1fd50db \
  --instance-type t3.micro \
  --key-name ab12-labkey \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ab12-cli-web}]' \
  --query 'Instances[0].InstanceId' \
  --output text
```

<img width="652" height="159" alt="image" src="https://github.com/user-attachments/assets/5549b2e2-66e3-477a-a064-45f56ccb06ed" />

### Step 11: Check instance status and get its public IP

```bash
aws ec2 describe-instances \
  --instance-ids i-03177e74b0601b577 \
  --query 'Reservations[0].Instances[0].[State.Name,PublicIpAddress]' \
  --output text
```

<img width="559" height="99" alt="image" src="https://github.com/user-attachments/assets/c55ba83e-099e-4699-b691-6010361a9ee1" />

### Challenge Task: Match your console instance exactly

```bash
aws ec2 run-instances \
  --image-id ami-0bdc7d025135d7b49 \
  --instance-type t3.micro \
  --key-name sb-console-key \
  --network-interfaces '[{"DeviceIndex":0,"SubnetId":"subnet-0c86630c9e417d047","Groups":["sg-034557de05368c029"],"AssociatePublicIpAddress":true}]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ab12-cli-web-clone}]' \
  --query 'Instances[0].InstanceId' \
  --output text
```

<img width="932" height="196" alt="image" src="https://github.com/user-attachments/assets/648ba8b7-0a84-45a8-acdb-61a9c9126e6b" />


## Part F - Security Groups: Your First Network Boundary

### Step 12: Find your public IP and create a scoped security group

```bash
curl -s https://checkip.amazonaws.com
```

<img width="498" height="46" alt="image" src="https://github.com/user-attachments/assets/0e4dbd2e-fb8b-4f2a-82e4-c93d05d37de0" />

- Create security group

```bash
aws ec2 create-security-group \
  --group-name ab12-cli-sg \
  --description "Lab - SSH from my IP only" \
  --query 'GroupId' --output text
```

<img width="461" height="103" alt="image" src="https://github.com/user-attachments/assets/b1e1d149-5da4-4de7-9679-5f7f512e42f4" />

- Added allow inbound SSH rule

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-05cd6b497ad5576b3 \
  --protocol tcp --port 22 \
  --cidr 13.222.12.4/32
```

<img width="832" height="389" alt="image" src="https://github.com/user-attachments/assets/568c68dd-a1e3-42b1-91f4-9a4a1fae78b6" />

### Step 13: Attach the security group to your instance

```bash
aws ec2 modify-instance-attribute \
  --instance-id i-03177e74b0601b577 \
  --groups sg-05cd6b497ad5576b3
```

### Step 14: Connect over SSH

<img width="608" height="346" alt="image" src="https://github.com/user-attachments/assets/2c9a3a07-8d2d-497d-8949-eaed76f4f956" />


## Part G - Tagging, Cost Hygiene, and Cleanup

### Task 5: Tag your resources consistently

### Instance

```bash
aws ec2 create-tags \
  --resources i-03177e74b0601b577 \
  --tags Key=Name,Value=ab12-cli-web Key=Owner,Value=SB Key=Lab,Value=lab4-foundations
```

<img width="648" height="100" alt="image" src="https://github.com/user-attachments/assets/58f7836c-334c-41b1-96d5-7fa520da2675" />

### Key Pair

```bash
aws ec2 create-tags \
  --resources key-0df78ec72d5f57b23 \
  --tags Key=Name,Value=ab12-labkey Key=Owner,Value=SB Key=Lab,Value=lab4-foundations
```
<img width="670" height="93" alt="image" src="https://github.com/user-attachments/assets/901c65ac-4bea-4445-bfe5-424dffab7819" />

### Security Group

```bash
aws ec2 create-tags \
  --resources sg-05cd6b497ad5576b3 \
  --tags Key=Name,Value=ab12-cli-sg Key=Owner,Value=SB Key=Lab,Value=lab4-foundations
```

<img width="654" height="99" alt="image" src="https://github.com/user-attachments/assets/5c97b18a-0ec9-43d2-a4d2-c4769e3b2401" />

## Reflection

**1. Port 22 open to 0.0.0.0/0**
Any IP on the internet could try to connect, triggering constant automated brute-force login attempts from botnets scanning for open port 22. A `/32` rule blocks these before they ever reach the OS.

**2. What the default VPC hides**
It auto-picks a CIDR range, public subnets with auto-assigned public IPs, an attached internet gateway, and a permissive route table — all set up for convenience. Later I'd want private subnets, custom CIDR ranges, and controlled routing instead.

**3. Console vs CLI — first time vs tenth time**
Console was faster the first time — no syntax needed, defaults visible. CLI would be faster by the tenth time — one command reproduces the exact setup instantly. Console suits exploration; CLI suits repeatable, known configurations.

**4. CLI on the EC2 instance vs. my laptop**
Advantage: credentials never touch my laptop, so a compromised laptop leaks nothing. Disadvantage: temporary credentials expire and must be re-pasted each session, and I lose my local files/editor.



### Step 15: Tear everything down

- Removed second instance

<img width="725" height="306" alt="image" src="https://github.com/user-attachments/assets/2b86fd48-7752-47c7-b3a9-81cf84520a2b" />

- Removed first instance

<img width="851" height="382" alt="image" src="https://github.com/user-attachments/assets/b026427e-5606-4176-ba1d-50028beeb28e" />

- Deleted security group

<img width="969" height="505" alt="image" src="https://github.com/user-attachments/assets/8ddaecff-6170-4fca-9122-6cdfa19c8061" />

- Deleted key pair

<img width="927" height="619" alt="image" src="https://github.com/user-attachments/assets/74fd41c0-024b-472f-991c-6f858a2345dd" />

