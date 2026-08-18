## Part B – The Addressing Plan

### Task 1

#### Designing the VPC

```
1. VPC CIDR: 10.0.0.0/16
```

2. Subnets

The VPC has room for 2^16 (65,536) addresses.
 
| Name | CIDR | AZ | Tier |
|---|---|---|---|
| public-a | 10.0.1.0/24 | us-east-1a | public |
| public-b | 10.0.2.0/24 | us-east-1b | public |
| private-a | 10.0.11.0/24 | us-east-1a | private |
| private-b | 10.0.12.0/24 | us-east-1b | private |

3. Target Diagram

<img height="400" alt="image" src="https://github.com/user-attachments/assets/25a80184-f3e8-4d50-9ea8-3b92333c046b" />


## Part C - Build Network Using AWS CLI

### Step 1: Create the VPC and capture its ID

```bash
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab5-vpc}]' \
  --query 'Vpc.VpcId' --output text)
```
```bash
echo $VPC_ID
```
```bash
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames
```
Created the VPC, echoed the VPC ID and enabled DNS hostnames

<img width="808" height="174" alt="image" src="https://github.com/user-attachments/assets/cf7cfcd8-2c99-4304-835a-de4a5c1b1262" />

### Step 2: Create the four subnets (2 Public and 2 Private Subnets)

Declare availability zones

```bash
AZ_A=us-east-1a ; AZ_B=us-east-1b
```
<img width="396" height="24" alt="image" src="https://github.com/user-attachments/assets/1042af33-8e74-409b-b297-7c90716cef8b" />

Declaring the public subnets

```bash
PUB_A=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 --availability-zone $AZ_A \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-public-a}]' \
  --query 'Subnet.SubnetId' --output text)
```

```bash
PUB_B=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.2.0/24 --availability-zone $AZ_B \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-public-b}]' \
  --query 'Subnet.SubnetId' --output text)
```

<img width="862" height="180" alt="image" src="https://github.com/user-attachments/assets/8c7107b9-33ca-4a8b-b8ea-3207d6a0e180" />


Declaring the private subnets

```bash
PRIV_A=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.11.0/24 --availability-zone $AZ_A \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-private-a}]' \
  --query 'Subnet.SubnetId' --output text)
```

```bash
PRIV_B=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.12.0/24 --availability-zone $AZ_B \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-private-b}]' \
  --query 'Subnet.SubnetId' --output text)
```

<img width="873" height="181" alt="image" src="https://github.com/user-attachments/assets/57dcaffd-11e8-4bea-8798-5a0e3569821a" />

Launching the public subnets with public IPs upon launch.

```bash
aws ec2 modify-subnet-attribute --subnet-id $PUB_A --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id $PUB_B --map-public-ip-on-launch
```

<img width="689" height="31" alt="image" src="https://github.com/user-attachments/assets/f034913b-c1c8-4cc2-b165-f1ca6bb7defc" />

### Step 3: Internet gateway and the public route table

Creating the internet gateway

```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=lab5-igw}]' \
  --query 'InternetGateway.InternetGatewayId' --output text)
```
<img width="743" height="50" alt="image" src="https://github.com/user-attachments/assets/be2d68a5-2168-40fc-b715-7dd0834e49a7" />

Attach the IGW to the VPC

```bash
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID
```

<img width="698" height="25" alt="image" src="https://github.com/user-attachments/assets/195c7e01-9e43-40be-991d-f3b6a86ba411" />


Create a public route table for the VPC

```bash
PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab5-public-rt}]' \
  --query 'RouteTable.RouteTableId' --output text)
```

<img width="764" height="61" alt="image" src="https://github.com/user-attachments/assets/feadb591-3451-4da8-ae11-6361402c3224" />

Create a default route for the VPC

```bash
aws ec2 create-route --route-table-id $PUB_RT \
  --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
```

<img width="510" height="81" alt="image" src="https://github.com/user-attachments/assets/35c3c133-fb99-4b1e-ae9a-d3fb78ee5bb1" />

Associate the public routing table with the two public subnets `PUB_A` and `PUB_B`

```bash
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_A
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_B
```

Confirmed and verified the association of the route tables to the public subnets

<img width="680" height="217" alt="image" src="https://github.com/user-attachments/assets/b1c80af1-d759-4f64-8b96-5113aa8085c8" />

### Step 4: Security groups, including the group-as-source rule

Obtain my Public IP

```bash
MY_IP=$(curl -s https://checkip.amazonaws.com)
```

<img width="451" height="67" alt="image" src="https://github.com/user-attachments/assets/e88c8acb-c2f4-49d9-88a0-10e5fc37a9fd" />

Create a security group for web servers

```bash
WEB_SG=$(aws ec2 create-security-group --vpc-id $VPC_ID \
  --group-name lab5-web-sg --description "Web tier" \
  --query 'GroupId' --output text)
```
<img width="526" height="58" alt="image" src="https://github.com/user-attachments/assets/2a846ad2-98d6-4363-a22b-c6846f47da8d" />

Create a security group for database servers

```bash
DB_SG=$(aws ec2 create-security-group --vpc-id $VPC_ID \
  --group-name lab5-db-sg --description "DB tier" \
  --query 'GroupId' --output text)
```

<img width="519" height="58" alt="image" src="https://github.com/user-attachments/assets/502605aa-cf8f-40f5-ba37-d376b12d4088" />

Create an inbound rule for allowing all HTTP traffic within the web SG

```bash
aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
```

<img width="450" height="341" alt="image" src="https://github.com/user-attachments/assets/34e533de-e72e-4f0c-812a-6d0d6efffa69" />

Create an inbound rule allowing SSH connections only from my public IP for the Web SG

```bash
aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 22 --cidr ${MY_IP}/32
```

<img width="438" height="342" alt="image" src="https://github.com/user-attachments/assets/fb8af29e-946a-4196-aa88-03338719aa28" />

Created an inbound rule for allowing MYSQL database traffic to the database servers only from the web servers

```bash
aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 3306 --source-group $WEB_SG
```

<img width="772" height="355" alt="image" src="https://github.com/user-attachments/assets/6568f486-1099-4680-b685-ade1190464c0" />

Creating an inbound rule allowing SSH traffic to the database servers only from the web servers.

```bash
aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 22 --source-group $WEB_SG
```

### Step 5: NAT gateway and the private route table

Allocate an Elastic IP (EIP) to our VPC

```bash
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc --query 'AllocationId' --output text)
```

<img width="753" height="55" alt="image" src="https://github.com/user-attachments/assets/69e65db6-5a74-49f8-8d93-d47c792eaf9a" />

Creating a NAT gateway and allocating the created EIP to it

```bash
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB_A \
  --allocation-id $EIP_ALLOC \
  --query 'NatGateway.NatGatewayId' --output text)
```

<img width="544" height="52" alt="image" src="https://github.com/user-attachments/assets/25bc8fae-cf95-47ed-84d0-e009c3579a4f" />

Waiting for the availbility of the newly created NAT gateway

```bash
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID
```

Creating a private routing table

```bash
PRIV_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab5-private-rt}]' \
  --query 'RouteTable.RouteTableId' --output text)
```

<img width="768" height="60" alt="image" src="https://github.com/user-attachments/assets/da3078f5-e790-42a4-a9a5-ed865754ed5f" />

Created a default route through the NAT gateway allowing devices on the private subnets to access the internet.

```bash
aws ec2 create-route --route-table-id $PRIV_RT \
  --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID
```

<img width="543" height="85" alt="image" src="https://github.com/user-attachments/assets/977e6df1-df7a-4d3a-8552-9943fc581f2c" />

Associating the private route table to the private subnets

```bash
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_A
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_B
```

<img width="667" height="221" alt="image" src="https://github.com/user-attachments/assets/92efdafd-ec53-4651-b391-d78fb00e28fb" />


### Step 6: Launch both tiers

Selecting an the Amazon Linux 2023 AMI

```bash
AMI_ID=$(aws ec2 describe-images --owners amazon \
  --filters "Name=name,Values=al2023-ami-2023.*-x86_64" "Name=state,Values=available" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' --output text)
```

<img width="746" height="54" alt="image" src="https://github.com/user-attachments/assets/43a60a01-ae0a-47ce-bd5a-d109a4befe2d" />

Created the key pair for using key based SSH to remote into the new instances

```bash
aws ec2 create-key-pair --key-name lab5-key \
  --query 'KeyMaterial' --output text > lab5-key.pem
```
Setting read-only access to the key for my user and blocking other users

```bash
chmod 400 lab5-key.pem
```
<img width="471" height="104" alt="image" src="https://github.com/user-attachments/assets/88a0bd54-f961-458e-a906-b6e61e60004c" />

#### Web tier

Creating a custom MariaDB and Apache install script called `web-userdata.sh`

```bash
tee web-userdata.sh << 'EOF'
#!/bin/bash
dnf install -y httpd mariadb105
systemctl enable --now httpd
echo "<h1>Web tier: $(hostname)</h1>" > /var/www/html/index.html
EOF
```

<img width="546" height="163" alt="image" src="https://github.com/user-attachments/assets/4c5ff4e9-167b-4d3b-9040-3583d36d2f26" />
Made the script executable with:

```bash
chmod +x web-userdata.sh
```

Creating a web server EC2 instance

```bash
WEB_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t2.micro \
  --subnet-id $PUB_A --security-group-ids $WEB_SG --key-name lab5-key \
  --user-data file://web-userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab5-web}]' \
  --query 'Instances[0].InstanceId' --output text)
```

<img width="547" height="133" alt="image" src="https://github.com/user-attachments/assets/8b94ca48-b9ab-47f8-b145-3cc5f6d81868" />

Verifying the public IP address on the new web server instance

```
aws ec2 describe-instances --instance-ids $WEB_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
```

<img width="551" height="84" alt="image" src="https://github.com/user-attachments/assets/086af2f1-8c64-4ac7-8fb5-6a8f521fdf37" />

#### Database tier

Creating a MariaDB install script called `db-userdata.sh`

```bash
tee db-userdata.sh << 'EOF'
#!/bin/bash
dnf install -y mariadb105-server
systemctl enable --now mariadb
mysql -e "CREATE USER 'app'@'10.0.%' IDENTIFIED BY 'labpass123';
GRANT ALL ON test.* TO 'app'@'10.0.%';"
EOF
```

Made the script executable using:

```bash
chmod +x db-userdata.sh
```

<img width="547" height="269" alt="image" src="https://github.com/user-attachments/assets/e478f605-4bbe-4517-9c84-e2e9c248a8bd" />

Creating the database instance

```bash
DB_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t2.micro \
  --subnet-id $PRIV_A --security-group-ids $DB_SG --key-name lab5-key \
  --user-data file://db-userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab5-db}]' \
  --query 'Instances[0].InstanceId' --output text)
```

<img width="554" height="135" alt="image" src="https://github.com/user-attachments/assets/fd739ca0-4ed9-461b-b408-47e78511c8a6" />

Waiting for both instances until they are successfully running

```bash
aws ec2 wait instance-running --instance-ids $WEB_ID $DB_ID
```

Web and DB Script contents:

`web-userdata.sh`:

```bash
#!/bin/bash
dnf install -y httpd mariadb105
systemctl enable --now httpd
echo "<h1>Web tier: $(hostname)</h1>" > /var/www/html/index.html
```

`db-userdata.sh`:

```bash
#!/bin/bash
dnf install -y mariadb105-server
systemctl enable --now mariadb
mysql -e "CREATE USER 'app'@'10.0.%' IDENTIFIED BY 'labpass123';
GRANT ALL ON test.* TO 'app'@'10.0.%';"
```

## Part D – Deploy the Whole Topology with One Script

### Task 2 — `deploy-vpc.sh`

Created the `deploy-vpc.sh` script and made it executable using
```bash
chmod +x deploy-vpc.sh
```

Ran the script with the default parameters:

```bash
./deploy-vpc.sh
```

<img width="598" height="356" alt="image" src="https://github.com/user-attachments/assets/10f0d159-50ba-4c36-9b95-a3c9cb7b3f63" />

<img width="674" height="525" alt="image" src="https://github.com/user-attachments/assets/8faa35c8-563d-43e8-aab7-bfb34ca4cc54" />

<img width="662" height="211" alt="image" src="https://github.com/user-attachments/assets/b42afe0f-23fb-42d2-b09c-ba33e52073c8" />

Ran into problem with the WEB_IP variable at the end

<img width="454" height="412" alt="image" src="https://github.com/user-attachments/assets/e96cf2d6-9458-4b31-b9db-46c422ac59ab" />

Realized I hadn't set the Web machines public IP to the `WEB_IP` variable

<img width="405" height="60" alt="image" src="https://github.com/user-attachments/assets/b2283582-c59e-418a-a35e-975f999550ce" />

Assigned the public ip to the `WEB_IP` variable

<img width="454" height="38" alt="image" src="https://github.com/user-attachments/assets/59ec263f-d27e-4ff9-8d93-9282b7603bc3" />

Re-ran the script and got an issue with the key pair:

<img width="358" height="43" alt="image" src="https://github.com/user-attachments/assets/0a747a4d-3638-4e6f-bdb8-d8c369f6bb94" />

Found that the issue was because of the key already existing, as this script on its second run tried to create the key again but got denied.

Added line to remove the key just in case

<img width="363" height="93" alt="image" src="https://github.com/user-attachments/assets/9d5b35df-e334-4800-b081-c86f457ce433" />

Ran the script for a third time and got an error saying the key pair already exists on AWS

<img width="788" height="106" alt="image" src="https://github.com/user-attachments/assets/5a6eddcf-e396-4499-9b22-55bc38be9450" />

Added if statement to check if the key exists or not

<img width="577" height="169" alt="image" src="https://github.com/user-attachments/assets/f4ea1a99-8ccd-4695-8e6d-7de0b370659e" />

Reached an error saying I have reached the limit of the VPCs I can create.

<img width="744" height="51" alt="image" src="https://github.com/user-attachments/assets/36f704f9-fde6-4433-ba30-b62b35482c3e" />

Had to move to task 3 to create the destroy vpc script to clear out the VPCs I had created previously.

I realised the destroy scripts needs more variables in the `.env` file produced from the deploy script.

<img width="178" height="180" alt="image" src="https://github.com/user-attachments/assets/bb2e8bf6-3574-407d-b07f-91127bae94e1" />

Final script:

```bash
#!/bin/bash
# deploy-vpc.sh - build a two-tier VPC
set -euo pipefail
# Note that you will need to source or export your AWS credential to make your script work

PREFIX="${1:-cli}"
CIDR="${2:-10.1.0.0/16}"
BASE=$(echo "$CIDR" | cut -d. -f1-2)

AZ_A="us-east-1a"; AZ_B="us-east-1b"

KEY_NAME="key-pair"

## Creating VPC

echo "==> Creating VPC ${PREFIX} (${CIDR})"
VPC_ID=$(aws ec2 create-vpc --cidr-block "$CIDR" \
--tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=${PREFIX}-vpc}]" \
--query 'Vpc.VpcId' --output text)
echo " VPC_ID=$VPC_ID"

## Enable DNS hostnames on the VPC

echo "==> Enabling DNS hostnames on ${CIDR}"

if aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames; then
  echo "succeeded"
else
  echo "failed"
  exit 1
fi

## Creating the public subnets

echo "==> Creating the public subnets"

PUB_A_CIDR="${BASE}.1.0/24"

PUB_A=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block $PUB_A_CIDR --availability-zone $AZ_A \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=${PREFIX}-public-a}]" \
  --query 'Subnet.SubnetId' --output text)

echo "Public Subnet A: ${PUB_A} (${PUB_A_CIDR})"

PUB_B_CIDR="${BASE}.2.0/24"

PUB_B=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block $PUB_B_CIDR --availability-zone $AZ_B \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=${PREFIX}-public-b}]" \
  --query 'Subnet.SubnetId' --output text)

echo "Public Subnet B: ${PUB_B} (${PUB_B_CIDR})"

## Creating the private subnets

echo "==> Creating the private subnets"

PRIV_A_CIDR="${BASE}.11.0/24"
PRIV_A=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block $PRIV_A_CIDR --availability-zone $AZ_A \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=${PREFIX}-private-a}]" \
  --query 'Subnet.SubnetId' --output text)
echo "Private Subnet A: ${PRIV_A} (${PRIV_A_CIDR})"

PRIV_B_CIDR="${BASE}.12.0/24"
PRIV_B=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block $PRIV_B_CIDR --availability-zone $AZ_B \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=${PREFIX}-private-b}]" \
  --query 'Subnet.SubnetId' --output text)
echo "Private Subnet B: ${PRIV_B} (${PRIV_B_CIDR})"

# Launch the public subnets with public IPs upon launch

aws ec2 modify-subnet-attribute --subnet-id $PUB_A --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id $PUB_B --map-public-ip-on-launch

## Creating the internet gateway

echo "==> Creating the internet gateway"

IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications "ResourceType=internet-gateway,Tags=[{Key=Name,Value=${PREFIX}-igw}]" \
  --query 'InternetGateway.InternetGatewayId' --output text)

echo "IGW_ID=$IGW_ID"

echo "===> Attaching the internet gateway to VPC ${CIDR}"

aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID

echo "==> Creating public route table for VPC ${CIDR}"

PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=${PREFIX}-public-rt}]" \
  --query 'RouteTable.RouteTableId' --output text)

echo "==> Creating default route for ${VPC_ID}'s public route table"

aws ec2 create-route --route-table-id $PUB_RT \
  --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID

echo "==> Associating public route table with subnets ${PUB_A_CIDR} & ${PUB_B_CIDR}"

aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_A
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_B

## Create security groups

## Obtain Public IP

MY_IP=$(curl -s https://checkip.amazonaws.com)

## Create a web security group

echo "==> Creating web security group"

WEB_SG=$(aws ec2 create-security-group --vpc-id $VPC_ID \
  --group-name ${PREFIX}-web-sg --description "Web tier" \
  --query 'GroupId' --output text)

## Create a database security group

echo "==> Creating database security group"

DB_SG=$(aws ec2 create-security-group --vpc-id $VPC_ID \
  --group-name ${PREFIX}-db-sg --description "DB tier" \
  --query 'GroupId' --output text)

## Create inbound security rules

echo "==> Creating inbound security rules"

aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
echo "Allowed HTTP (80) to ${WEB_SG} from 0.0.0.0/0"

aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 22 --cidr ${MY_IP}/32
echo "Allowed SSH (22) to ${WEB_SG} from ${MY_IP}/32"

aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 3306 --source-group $WEB_SG
echo "Allowed MySQL (3306) to ${DB_SG} from ${WEB_SG}"

aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 22 --source-group $WEB_SG
echo "Allowed SSH (22) to ${DB_SG} from ${WEB_SG}"

## Creating a NAT Gateway

echo "==> Creating NAT Gateway"

EIP_ALLOC=$(aws ec2 allocate-address --domain vpc --query 'AllocationId' --output text)

NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB_A \
  --allocation-id $EIP_ALLOC \
  --query 'NatGateway.NatGatewayId' --output text)

echo "==> Waiting for NAT gateway availability"

aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID

## Creating a private route table

echo "==> Creating a private route table for VPC ${CIDR}"

PRIV_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=${PREFIX}-private-rt}]" \
  --query 'RouteTable.RouteTableId' --output text)

echo "==> Creating a default route through NAT Gateway: ${NAT_ID}"

aws ec2 create-route --route-table-id $PRIV_RT \
  --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID

echo "==> Associating private route table with subnets ${PRIV_A_CIDR} & ${PRIV_B_CIDR}"

aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_A
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_B

echo "==> Fetching AMI AL2023"

AMI_ID=$(aws ec2 describe-images --owners amazon \
  --filters "Name=name,Values=al2023-ami-2023.*-x86_64" "Name=state,Values=available" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' --output text)

echo "==> Creating key-pair for remoting into new instances"
if aws ec2 describe-key-pairs --key-names "$KEY_NAME" &>/dev/null; then
  echo "Key pair ${KEY_NAME} already exists in AWS, skipping creation"
else
  rm -f "${KEY_NAME}.pem"
  aws ec2 create-key-pair --key-name $KEY_NAME \
    --query 'KeyMaterial' --output text > "${KEY_NAME}.pem"
  chmod 400 "${KEY_NAME}.pem"
  echo "Created key pair: ${KEY_NAME} (saved to ${KEY_NAME}.pem)"
fi

echo "==> Creating web tier"

echo "===> Making custom MariaDB and Apache install script"

tee httpd_mariadb.sh << 'EOF'
#!/bin/bash
dnf install -y httpd mariadb105
systemctl enable --now httpd
echo "<h1>Web tier: $(hostname)</h1>" > /var/www/html/index.html
EOF

chmod +x httpd_mariadb.sh

echo "===> Creating web instance"

WEB_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t2.micro \
  --subnet-id $PUB_A --security-group-ids $WEB_SG --key-name $KEY_NAME \
  --user-data file://httpd_mariadb.sh \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=${PREFIX}-web}]" \
  --query 'Instances[0].InstanceId' --output text)

echo "===> Verifying public IP of web instance"

WEB_IP=$(aws ec2 describe-instances --instance-ids $WEB_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

echo "==> Creating database tier"

echo "===> Creating MariaDB install script"

tee mariadb.sh << 'EOF'
#!/bin/bash
dnf install -y mariadb105-server
systemctl enable --now mariadb
mysql -e "CREATE USER 'app'@'10.0.%' IDENTIFIED BY 'labpass123';
GRANT ALL ON test.* TO 'app'@'10.0.%';"
EOF

chmod +x mariadb.sh

echo "===> Creating DB instance"

DB_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t2.micro \
  --subnet-id $PRIV_A --security-group-ids $DB_SG --key-name $KEY_NAME \
  --user-data file://mariadb.sh \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=${PREFIX}-db}]" \
  --query 'Instances[0].InstanceId' --output text)

echo "==> Waiting for both web and DB instances to be fully running"

aws ec2 wait instance-running --instance-ids $WEB_ID $DB_ID

{
echo "VPC_ID=$VPC_ID"
echo "IGW_ID=$IGW_ID"
echo "NAT_ID=$NAT_ID"
echo "EIP_ALLOC=$EIP_ALLOC"
echo "WEB_ID=$WEB_ID"
echo "DB_ID=$DB_ID"
echo "PUB_A=$PUB_A"
echo "PUB_B=$PUB_B"
echo "PRIV_A=$PRIV_A"
echo "PRIV_B=$PRIV_B"
echo "PUB_RT=$PUB_RT"
echo "PRIV_RT=$PRIV_RT"
echo "WEB_SG=$WEB_SG"
echo "DB_SG=$DB_SG"
} > "${PREFIX}-ids.env"

echo "==> Done. Web tier: http://${WEB_IP}"
echo "==> Done. DB tier"
```

### Task 3 — `destroy-vpc.sh`

Final script:

```bash
#!/bin/bash
# destroy-vpc.sh - tear down what deploy-vpc.sh built
set -euo pipefail

source "${1:-cli}-ids.env"

aws ec2 terminate-instances --instance-ids $WEB_ID $DB_ID
aws ec2 wait instance-terminated --instance-ids $WEB_ID $DB_ID

aws ec2 delete-nat-gateway --nat-gateway-id $NAT_ID
sleep 60
aws ec2 release-address --allocation-id $EIP_ALLOC

aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

# Delete security groups (DB_SG first — it references WEB_SG as a source)
aws ec2 delete-security-group --group-id $DB_SG
aws ec2 delete-security-group --group-id $WEB_SG

# Disassociate and delete route tables
for RT_ID in $PUB_RT $PRIV_RT; do
  ASSOC_IDS=$(aws ec2 describe-route-tables --route-table-ids $RT_ID \
    --query 'RouteTables[0].Associations[?Main!=`true`].RouteTableAssociationId' --output text)
  for ASSOC_ID in $ASSOC_IDS; do
    aws ec2 disassociate-route-table --association-id $ASSOC_ID
  done
  aws ec2 delete-route-table --route-table-id $RT_ID
done

# Delete subnets
aws ec2 delete-subnet --subnet-id $PUB_A
aws ec2 delete-subnet --subnet-id $PUB_B
aws ec2 delete-subnet --subnet-id $PRIV_A
aws ec2 delete-subnet --subnet-id $PRIV_B

aws ec2 delete-vpc --vpc-id $VPC_ID
echo "==> Torn down."
```

Re-running both `deploy-vpc.sh` and `destroy-vpc.sh` in a new AWS session

<img width="388" height="720" alt="image" src="https://github.com/user-attachments/assets/8080b451-2ee4-4f13-a78a-3ae98f632000" />

The deploy script worked

Viewed the VPCs and the two web and DB EC2 instances created

<img width="555" height="265" alt="image" src="https://github.com/user-attachments/assets/02489fde-d13d-463d-9aae-ecc6270a831f" />

<img width="677" height="405" alt="image" src="https://github.com/user-attachments/assets/23403c2e-2b82-4b13-a13a-91aaa8698aef" />

Ran the destroy script and successfully deleted all the associated resources part of the `cli-VPC` VPC

<img width="311" height="377" alt="image" src="https://github.com/user-attachments/assets/5090d702-2acf-4009-b467-106d49f2af88" />

<img width="1004" height="250" alt="image" src="https://github.com/user-attachments/assets/4f052c97-4d31-44cb-9f07-8f567d499dcc" />

<img width="968" height="251" alt="image" src="https://github.com/user-attachments/assets/86f3c6e1-3030-4f75-8666-1c462dbf740b" />

### Reflection

1. The console build versus running the script. Now imagine building this topology in three regions for four environments (dev, test, staging, production). Which approach would you opt for, and why?

   *Answer:*

2. Your script captured resource IDs into variables. What happens to those IDs if the script fails halfway through — and what does that tell you about why real IaC tools maintain a state file?

   *Answer:*

3. You wrote the tear-down by hand, in reverse dependency order. List the dependencies you had to respect. How would a tool that understood the dependency graph have generated this for you?

   *Answer:*

