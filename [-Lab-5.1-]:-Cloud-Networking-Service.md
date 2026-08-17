# Lab 5.1 — Commands Only

## Part B

### Task 1

```
VPC CIDR: 10.0.0.0/16

Name        CIDR            AZ           Tier
public-a    10.0.1.0/24     us-east-1a   public
public-b    10.0.2.0/24     us-east-1b   public
private-a   10.0.11.0/24    us-east-1a   private
private-b   10.0.12.0/24    us-east-1b   private
```

## Part C

### Step 1

```bash
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab5-vpc}]' \
  --query 'Vpc.VpcId' --output text)

echo $VPC_ID

aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames
```

### Step 2

```bash
AZ_A=us-east-1a ; AZ_B=us-east-1b

PUB_A=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 --availability-zone $AZ_A \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-public-a}]' \
  --query 'Subnet.SubnetId' --output text)

PUB_B=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.2.0/24 --availability-zone $AZ_B \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-public-b}]' \
  --query 'Subnet.SubnetId' --output text)

PRIV_A=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.11.0/24 --availability-zone $AZ_A \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-private-a}]' \
  --query 'Subnet.SubnetId' --output text)

PRIV_B=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.12.0/24 --availability-zone $AZ_B \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab5-private-b}]' \
  --query 'Subnet.SubnetId' --output text)

aws ec2 modify-subnet-attribute --subnet-id $PUB_A --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id $PUB_B --map-public-ip-on-launch
```

### Step 3

```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=lab5-igw}]' \
  --query 'InternetGateway.InternetGatewayId' --output text)

aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID

PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab5-public-rt}]' \
  --query 'RouteTable.RouteTableId' --output text)

aws ec2 create-route --route-table-id $PUB_RT \
  --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID

aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_A
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_B
```

### Step 4

```bash
MY_IP=$(curl -s https://checkip.amazonaws.com)

WEB_SG=$(aws ec2 create-security-group --vpc-id $VPC_ID \
  --group-name lab5-web-sg --description "Web tier" \
  --query 'GroupId' --output text)

DB_SG=$(aws ec2 create-security-group --vpc-id $VPC_ID \
  --group-name lab5-db-sg --description "DB tier" \
  --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 22 --cidr ${MY_IP}/32

aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 3306 --source-group $WEB_SG

aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 22 --source-group $WEB_SG
```

### Step 5

```bash
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc --query 'AllocationId' --output text)

NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB_A \
  --allocation-id $EIP_ALLOC \
  --query 'NatGateway.NatGatewayId' --output text)

aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID

PRIV_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab5-private-rt}]' \
  --query 'RouteTable.RouteTableId' --output text)

aws ec2 create-route --route-table-id $PRIV_RT \
  --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID

aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_A
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_B
```

### Step 6

```bash
AMI_ID=$(aws ec2 describe-images --owners amazon \
  --filters "Name=name,Values=al2023-ami-2023.*-x86_64" "Name=state,Values=available" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' --output text)

WEB_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t2.micro \
  --subnet-id $PUB_A --security-group-ids $WEB_SG --key-name <your-key> \
  --user-data file://web-userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab5-web}]' \
  --query 'Instances[0].InstanceId' --output text)

DB_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t2.micro \
  --subnet-id $PRIV_A --security-group-ids $DB_SG --key-name <your-key> \
  --user-data file://db-userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab5-db}]' \
  --query 'Instances[0].InstanceId' --output text)

aws ec2 wait instance-running --instance-ids $WEB_ID $DB_ID

aws ec2 describe-instances --instance-ids $WEB_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
```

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

## Part D

### Task 2 — `deploy-vpc.sh`

```bash
#!/bin/bash
# deploy-vpc.sh - build a two-tier VPC
set -euo pipefail

PREFIX="${1:-cli}"
CIDR="${2:-10.1.0.0/16}"
AZ_A="us-east-1a"; AZ_B="us-east-1b"
KEY_NAME="<your-key>"

echo "==> Creating VPC ${PREFIX} (${CIDR})"
VPC_ID=$(aws ec2 create-vpc --cidr-block "$CIDR" \
  --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=${PREFIX}-vpc}]" \
  --query 'Vpc.VpcId' --output text)
echo "  VPC_ID=$VPC_ID"

# ... subnets, IGW, route tables, security groups, NAT, instances ...

{
  echo "VPC_ID=$VPC_ID"
  echo "IGW_ID=$IGW_ID"
  echo "NAT_ID=$NAT_ID"
  echo "EIP_ALLOC=$EIP_ALLOC"
  echo "WEB_ID=$WEB_ID"
  echo "DB_ID=$DB_ID"
} > "${PREFIX}-ids.env"

echo "==> Done. Web tier: http://${WEB_IP}"
```

### Task 3 — `destroy-vpc.sh`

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

# ... delete subnets, route tables, security groups ...

aws ec2 delete-vpc --vpc-id $VPC_ID
echo "==> Torn down."
```

### Reflection

1. The console build versus running the script. Now imagine building this topology in three regions for four environments (dev, test, staging, production). Which approach would you opt for, and why?

   *Answer:*

2. Your script captured resource IDs into variables. What happens to those IDs if the script fails halfway through — and what does that tell you about why real IaC tools maintain a state file?

   *Answer:*

3. You wrote the tear-down by hand, in reverse dependency order. List the dependencies you had to respect. How would a tool that understood the dependency graph have generated this for you?

   *Answer:*

## Part E

### Task 4

```bash
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running,pending" \
  --query 'Reservations[].Instances[].[InstanceId,Tags[?Key==`Name`].Value|[0]]' \
  --output text

aws ec2 describe-nat-gateways \
  --filter "Name=state,Values=available,pending" \
  --query 'NatGateways[].NatGatewayId' --output text

aws ec2 describe-addresses --query 'Addresses[].PublicIp' --output text
```