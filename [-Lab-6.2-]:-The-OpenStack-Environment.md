## Part 2 – Launch a VM Instance (Dashboard)

### Task 3: Walk through the Launch Instance wizard

Named the VM: `sb-vm`

<img width="943" height="658" alt="image" src="https://github.com/user-attachments/assets/c71b5e4b-2bf1-4e74-a9d2-8cc880354b2b" />

Selected a 10GB Ubuntu 20.04 image

<img width="663" height="383" alt="image" src="https://github.com/user-attachments/assets/55a5e0e3-8416-412c-9791-fa60039ce588" />

Added 1GB of ram

<img width="659" height="200" alt="image" src="https://github.com/user-attachments/assets/986f557a-bf57-4ef5-a0e4-0ae4b4f9de40" />

Created a private network `sb-private-net` with a private subnet `sb-private-subnet` using the `10.0.0.0/24` CIDR

<img width="525" height="379" alt="image" src="https://github.com/user-attachments/assets/a9a9e4d4-d7bd-493a-8ad6-fd1cd5694937" />

<img width="539" height="252" alt="image" src="https://github.com/user-attachments/assets/0dfae497-5abe-4b8a-93c2-d37fb8a98fe3" />

Set DHCP pools and DNS nameservers

<img width="540" height="404" alt="image" src="https://github.com/user-attachments/assets/340178d6-9a08-45a9-b1a6-1159499e6c6d" />

<img width="725" height="203" alt="image" src="https://github.com/user-attachments/assets/c909d7ff-64a4-4768-a8fd-77d1025cb244" />

Attached my VM to my created security group

<img width="671" height="236" alt="image" src="https://github.com/user-attachments/assets/2917e091-e0a7-45e0-8856-46a013def684" />

Created an SSH key

<img width="692" height="314" alt="image" src="https://github.com/user-attachments/assets/e339d70b-7aa0-4883-bc70-76a95b50dbbf" />

Launched my new VM: `sb-vm`

<img width="744" height="505" alt="image" src="https://github.com/user-attachments/assets/2a8485ee-886d-4a09-a167-1cd2917591cc" />

---

## Part 3 – Associate a Floating IP and Connect

### Task 4: Associate a floating IP

Switched to the `nz-hlz-1` availability region

Had to recreate my private network and subnet with the same prior configuration

Allocated a new Floating IP from the `public-net` pool

<img width="520" height="274" alt="image" src="https://github.com/user-attachments/assets/1ff86c0f-b10c-4db0-b820-5c82ab1de931" />

### Task 5: Connect over SSH

Deleted the original dedicated subnet and attached to the existing `private-net` subnet

<img width="593" height="364" alt="image" src="https://github.com/user-attachments/assets/a902db20-85e1-410a-ba07-05e10a67c213" />

Successfully associated a Public IP address with my new VM

<img width="752" height="454" alt="image" src="https://github.com/user-attachments/assets/125a5a3a-b022-4bf9-b360-48682f3b0265" />

Successfully SSHed into my new VM using the private key from my new key pair

<img width="648" height="533" alt="image" src="https://github.com/user-attachments/assets/475d4444-f43b-4e2d-8143-47261db2cda0" />

---

## Part 4 – Create, Attach, and Mount a Volume

### Task 6: Create a volume

Created the volume `batcsg1-vol`

### Task 7: Attach it to your instance

Attached the `batcsg1-vol` to my instance

<img width="682" height="276" alt="image" src="https://github.com/user-attachments/assets/a1afdfb5-4eea-4f14-9714-ba6ab6b2d72c" />


### Task 8: Initialise and mount the volume, inside the instance

Found the new volume and mounted to the `/mnt/data` directory on my instance.

<img width="560" height="501" alt="image" src="https://github.com/user-attachments/assets/c9a4fa88-bce5-465f-975a-badfabb00641" />

---

## Part 5 – Setting Up the OpenStack CLI

### Task 9: Create and activate a Python virtual environment

Pulled in the fresh list of APT repo's using `sudo apt update`

Installed the `python3-virtualenv` package

Created and activated the virtual environment

<img width="678" height="593" alt="image" src="https://github.com/user-attachments/assets/2ff1f964-6572-4f44-81b6-8f5f82880147" />


### Task 10: Install the OpenStack client tools

Got Claude to fix the install command for installing the OpenStack tools

```bash
pip install python-openstackclient python-ceilometerclient python-heatclient python-neutronclient python-swiftclient python-octaviaclient
```

<img width="684" height="512" alt="image" src="https://github.com/user-attachments/assets/e1a4a87f-ab18-40fe-800d-3b0091335b60" />


### Task 11: Download and source your credentials (RC file)

Downloaded and used SCP to copy the script to my VM

<img width="969" height="74" alt="image" src="https://github.com/user-attachments/assets/b2d6a9df-f0da-4d0d-b690-f5000a374b99" />

Sourced from the script

<img width="501" height="155" alt="image" src="https://github.com/user-attachments/assets/3e430718-53c9-4b13-b3fd-3933a33c2fd7" />


## Part 6 – Recreate Your Environment via the CLI

### Task 12: Find a free subnet range

Authenticated when sourcing into my virtual environment

<img width="686" height="238" alt="image" src="https://github.com/user-attachments/assets/18b93ad3-119d-4932-bf16-6bcf9be0786a" />


### Task 14: Launch your VM

Created the instance like this:

```bash
openstack server create \
  --image ubuntu-20.04-x86_64 \
  --security-group lab6-secgrp \
  --key-name sb-vm-key \
  --flavor c1.c1r1 \
  --network sb-private-net \
  batcsg1-server
```

<img width="677" height="536" alt="image" src="https://github.com/user-attachments/assets/bdbee31b-9d89-45ae-ac70-90b7dc9c16d0" />


### Task 15: Verify the instance came up

Verified the instance was running

<img width="691" height="534" alt="image" src="https://github.com/user-attachments/assets/cf6e492c-c7d6-47e9-8055-50ff48fdab59" />


### Task 16: Allocate and associate a floating IP

Created and associated a floating static IP

<img width="463" height="307" alt="image" src="https://github.com/user-attachments/assets/8af3da2f-8375-4c3a-9940-0a8130cef8ec" />

<img width="544" height="37" alt="image" src="https://github.com/user-attachments/assets/d9a173af-d5fe-45f3-b667-8c5af9278cef" />

Verified the public IP association using `openstack floating ip list`

<img width="601" height="36" alt="image" src="https://github.com/user-attachments/assets/77bc238a-181d-4b76-aef5-5d9ea6a9b2ca" />

### Task 17: Log in to your CLI-created VM

Succesfully SSHed into my new CLI-created VM: `batcsg1-server`

<img width="600" height="513" alt="image" src="https://github.com/user-attachments/assets/b815f544-589a-44d7-80a3-a4e3b12af753" />


## Part 7 – The OpenStack SDK: Querying Your Environment in Python

### 7.1 Set Up Credentials



#### Task 18: Create a working directory

Created a working directory called `~/openstack`

<img width="399" height="116" alt="image" src="https://github.com/user-attachments/assets/1b422f3d-c73d-42bc-a90b-967297d32db0" />


#### Task 19: Download a `clouds.yaml` file

Downloaded and SCPed the `clouds.yaml` onto the `batcsg1-server`

<img width="646" height="410" alt="image" src="https://github.com/user-attachments/assets/8585d133-9fa5-4046-88c4-fd9e83406910" />

### 7.2 Connect and List Servers

#### Task 20: Write a first connection script

Created the `connect.py` connection script in the `~/openstack` directory on the `batcsg1-server`

<img width="453" height="189" alt="image" src="https://github.com/user-attachments/assets/ee99b796-f475-4fc7-aa92-b71fac932d15" />

<img width="463" height="201" alt="image" src="https://github.com/user-attachments/assets/6039320d-308a-432a-a702-e712a1883547" />

Ran the script

<img width="393" height="176" alt="image" src="https://github.com/user-attachments/assets/c1b1f8f7-0220-456c-884a-c9a0aa5a6433" />


#### Task 21: Search for one specific server by name

<img width="454" height="270" alt="image" src="https://github.com/user-attachments/assets/a1f029a9-45c7-4cfe-a37a-38392236c725" />

<img width="463" height="294" alt="image" src="https://github.com/user-attachments/assets/49c4335f-f266-4677-966a-9b2cc68f372e" />

### 7.3 Look Up One Server in Detail

#### Task 22: Find your server and read its addresses

<img width="464" height="85" alt="image" src="https://github.com/user-attachments/assets/7cd39e31-7600-4fcc-858f-e80732a8a47c" />


---

## Part 8 – Cleaning Up

### Task 23: Delete the CLI-created resources, in dependency order

```bash
openstack server delete batcsg1-server
```



### Task 24: Delete the dashboard-created resources



### Task 25: Secure or remove your credentials file

<img width="693" height="78" alt="image" src="https://github.com/user-attachments/assets/c03b76b0-ae18-4de4-b966-1ec179c48ced" />

---

## Wrap-up and Reflection

**1. Dashboard vs CLI**
Horizon hides multiple steps behind "Launch Instance": network selection, port creation, security group attachment, floating IP assignment. The CLI forced each as a separate command — create/select network, launch with `--nic`, create + associate floating IP, attach security group. Nothing implicit; everything named explicitly.

**2. Floating IPs and NAT**
A floating IP is a public IP 1:1 NAT-mapped to an instance's private fixed IP. The instance never sees it — only its private IP. The Neutron router does the same DNAT/SNAT translation as Lab 3.1's manual NAT/masquerade setup, just automated: inbound traffic to the floating IP is DNAT'd to the fixed IP; outbound is SNAT'd back out.

**3. Why CLI had to run from inside a VM**
The OpenStack API endpoints were only reachable on the internal/management network — not exposed to your laptop. Only VMs inside the environment could route to the API, so they acted as a jump point.

**4. Python virtualenv (Part 5)**
Isolates the OpenStack client/SDK and its dependencies from system Python packages. Installing system-wide risks version conflicts with OS tools that depend on Python, and locks you to whatever versions the OS Python allows.

**5. RC file vs clouds.yaml**
Same: both supply auth URL, project/domain, credentials, region to authenticate against Keystone and get a token. Different mechanism: the RC file is sourced into shell env vars, which the CLI reads at runtime; `clouds.yaml` is a structured file read directly by the SDK/CLI, supporting multiple named clouds via `--os-cloud`. Same underlying Keystone auth flow either way.

**6. Deletion order (Part 8)**
Resources depend on each other — you can't delete a network/subnet with an attached router interface, a port in use by an instance, or a floating IP still associated. Deletion must reverse creation order: instance → floating IP → router interface → subnet/network → router. Wrong order throws "resource in use" errors.



### Discussion

- In a real job, when would you reach for the dashboard, the CLI, or a script built on the SDK?



- Security groups here are conceptually the same as the iptables rules you wrote by hand in Lab 3.1. What do you gain by having the cloud provider enforce this instead of your own guest?



- This lab is a small example of Infrastructure as a Service. Part 6's stretch goal and Part 7's scripts both gesture at Infrastructure as Code. Where do you see that distinction mattering most in practice?



- This lab restricted you to read-only SDK code. What would change about how carefully you would need to write, test, and review a script once it is allowed to create or delete real resources?