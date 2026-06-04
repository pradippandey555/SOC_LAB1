# AWS Cloud Security SOC Lab Project with CrowdStrike

## Overview

This project is a full AWS cloud security and cloud infrastructure lab designed as a practical SOC environment that is advanced enough to demonstrate real cloud security architecture, while still being explained clearly enough for beginners to build and understand step by step.[web:1][page:1][page:2] The lab uses AWS infrastructure services, security monitoring, Infrastructure as Code, Bash scripting, and AWS CloudFormation so the environment can be deployed, tested, improved, and rebuilt in a repeatable way.[page:1][page:2][web:30]

The design replaces Splunk with CrowdStrike Falcon so the project reflects a modern cloud security stack that can be used for workload visibility, cloud security integration, and security operations learning.[web:12][web:15][web:16] For student use, AWS offers free-tier and promotional credit options, and CrowdStrike offers a free trial that can be used for lab validation and demonstrations, although students should verify current eligibility and trial conditions before starting.[web:27][web:16][web:23]

## Project goals

The project teaches how to build and secure a small AWS environment as if it were being monitored by a SOC team.[web:30][web:13] It also teaches why Infrastructure as Code matters, because versioned templates make environments easier to govern, rebuild after compromise, and review for compliance before deployment.[page:2]

By the end of the lab, the environment will include:

- A dedicated VPC with public and private subnets for separation of internet-facing and internal workloads.[page:1]
- EC2 instances for a bastion or analysis host and a private workload host.[page:1]
- IAM roles and least-privilege access for administration and automation.[web:5]
- CloudTrail logging and Security Hub / GuardDuty style threat visibility for AWS-native detections.[web:7][web:10][web:30]
- CrowdStrike Falcon integration on the EC2 workload to extend visibility beyond native AWS controls.[web:12][web:15]
- Bash scripts to automate CLI setup, stack deployment, validation, and cleanup.[web:22][web:25]
- CloudFormation templates as the core Infrastructure as Code mechanism.[page:1][page:2]

## Architecture

The recommended beginner-friendly advanced architecture is intentionally small, but it demonstrates the major layers used in real cloud security projects.[page:1][web:30] The stack includes networking, identity, logging, monitoring, endpoint protection, and automation so both infrastructure and security concepts are covered together.[page:1][page:2]

### Core infrastructure

| Layer | AWS services / tools | Purpose |
|---|---|---|
| Account and access | IAM users, roles, MFA | Secure access and least privilege for the lab.[web:5] |
| Networking | VPC, Internet Gateway, route tables, public subnet, private subnet, security groups | Builds segmented network zones for safer design.[page:1] |
| Compute | Amazon EC2 | Runs Linux hosts for administration and monitored workloads.[page:1] |
| Logging | AWS CloudTrail, CloudWatch | Captures API activity and operational events.[web:7] |
| Threat detection | Amazon GuardDuty, AWS Security Hub integration | Detects suspicious AWS behavior and centralizes findings.[web:10][web:30] |
| Endpoint / cloud security | CrowdStrike Falcon | Adds workload security and cloud security visibility.[web:12][web:15] |
| Automation | Bash, AWS CLI, CloudFormation | Deploys, updates, validates, and removes the lab consistently.[page:1][web:22] |

### Logical flow

1. The student deploys the environment with CloudFormation.[page:1]
2. AWS creates the network, EC2 instances, IAM roles, and base logging resources from code.[page:1][page:2]
3. Bash scripts configure the AWS CLI, deploy the stack, and run post-deployment checks.[web:22][web:25]
4. CrowdStrike Falcon is installed on the Linux workload instance using a sensor package and customer-specific onboarding values obtained from the CrowdStrike trial or tenant portal.[web:16][web:23]
5. GuardDuty and Security Hub provide AWS-native findings, while CrowdStrike extends workload telemetry and cloud security operations visibility.[web:10][web:12][web:30]

## Free student setup

This project is designed to minimize cost, but it is still important to watch usage and stop or delete resources after testing because CloudFormation itself is free while the AWS resources it creates may incur charges.[page:2] AWS Free Tier provides access to many services and also promotes starter credits for new builders, which can help students run a controlled lab for learning.[web:27]

Use the following low-cost approach:

- One small Amazon Linux EC2 instance in the public subnet for a bastion or admin box, only when needed.
- One small Amazon Linux EC2 instance in the private subnet for the monitored workload.
- Minimal storage volumes.
- GuardDuty and Security Hub enabled only for the duration of the lab exercises, after checking current pricing.
- CrowdStrike Falcon trial for evaluation, if available in the current region and program terms.[web:16][web:23]

Recommended accounts and tools:

- AWS account with Free Tier eligibility or starter credits.[web:27]
- AWS CLI installed on the local machine.[page:2]
- Git installed for version control of templates and scripts.
- Visual Studio Code or another code editor.
- CrowdStrike Falcon trial tenant access.[web:16][web:23]

## Prerequisites

Before deploying the lab, prepare the workstation with the following:

```bash
# Ubuntu / Debian example
sudo apt update
sudo apt install -y unzip curl git jq
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

On macOS, Homebrew can be used for helper tools while the AWS CLI installer is available from AWS documentation and downloads.[page:2] After installation, create an IAM user or role with permission to deploy networking, EC2, IAM instance profiles, CloudTrail, GuardDuty, and CloudFormation resources in a lab account.[web:5][web:30]

Configure the CLI:

```bash
aws configure
# AWS Access Key ID: <your key>
# AWS Secret Access Key: <your secret>
# Default region name: ap-southeast-2
# Default output format: json
```

For a student in Adelaide, `ap-southeast-2` is a practical default because it is geographically close and commonly used in Australia, though the project can run in another supported region if service availability differs.[web:27][web:30]

## Repository structure

A clean GitHub structure makes the project easier to upload, review, and rebuild later.[page:2]

```text
aws-cloud-security-soc-lab/
├── README.md
├── templates/
│   └── soc-lab.yaml
├── scripts/
│   ├── configure.sh
│   ├── deploy.sh
│   ├── validate.sh
│   └── destroy.sh
├── userdata/
│   └── private-host-bootstrap.sh
└── docs/
    └── architecture-notes.md
```

## Infrastructure as Code fundamentals

Infrastructure as Code means the AWS environment is described in files and deployed in a repeatable way instead of being created manually in the console.[page:1][page:2] AWS recommends Infrastructure as Code because it supports governance, versioning, rebuilding compromised environments, and evaluation of templates before deployment.[page:2]

Important beginner-friendly principles:

- Treat infrastructure templates like software code, store them in Git, review changes, and version them.[page:2]
- Keep parameters flexible, such as key pair names, CIDR blocks, and allowed IP ranges.
- Build small modules first, then expand.
- Validate templates before deployment.
- Destroy and rebuild often so the process becomes repeatable.

CloudFormation is appropriate for this project because AWS positions it as an Infrastructure as Code service that models, provisions, and manages AWS resources, from simple stacks to complex environments.[page:1] It is also free as a service, with charges applying to the resources that are actually created.[page:2]

## CloudFormation template

The following template is a practical starting point for the lab. It creates a VPC, subnets, routing, security groups, an IAM role, and two EC2 instances. Beginners can use it as a base and then extend it with additional logging, S3 buckets, or Systems Manager automation.

Save this as `templates/soc-lab.yaml`.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: AWS Cloud Security SOC Lab

Parameters:
  KeyName:
    Type: AWS::EC2::KeyPair::KeyName
    Description: Existing EC2 KeyPair
  AllowedSSHLocation:
    Type: String
    Default: 0.0.0.0/0
    Description: CIDR allowed to SSH to bastion
  VpcCIDR:
    Type: String
    Default: 10.0.0.0/16
  PublicSubnetCIDR:
    Type: String
    Default: 10.0.1.0/24
  PrivateSubnetCIDR:
    Type: String
    Default: 10.0.2.0/24

Resources:
  LabVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref VpcCIDR
      EnableDnsHostnames: true
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: soc-lab-vpc

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref LabVPC
      InternetGatewayId: !Ref InternetGateway

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref LabVPC
      CidrBlock: !Ref PublicSubnetCIDR
      MapPublicIpOnLaunch: true
      AvailabilityZone: !Select [0, !GetAZs '']
      Tags:
        - Key: Name
          Value: soc-lab-public

  PrivateSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref LabVPC
      CidrBlock: !Ref PrivateSubnetCIDR
      MapPublicIpOnLaunch: false
      AvailabilityZone: !Select [1, !GetAZs '']
      Tags:
        - Key: Name
          Value: soc-lab-private

  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref LabVPC

  PublicRoute:
    Type: AWS::EC2::Route
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  PublicSubnetRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet
      RouteTableId: !Ref PublicRouteTable

  BastionSG:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Bastion access
      VpcId: !Ref LabVPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: !Ref AllowedSSHLocation
      SecurityGroupEgress:
        - IpProtocol: -1
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: bastion-sg

  PrivateHostSG:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Private host access from bastion
      VpcId: !Ref LabVPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          SourceSecurityGroupId: !Ref BastionSG
      SecurityGroupEgress:
        - IpProtocol: -1
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: private-host-sg

  EC2InstanceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: ec2.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

  EC2InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles:
        - !Ref EC2InstanceRole

  BastionInstance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t3.micro
      ImageId: ami-0df4b2961410d4cff
      KeyName: !Ref KeyName
      IamInstanceProfile: !Ref EC2InstanceProfile
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: '0'
          GroupSet:
            - !Ref BastionSG
          SubnetId: !Ref PublicSubnet
      Tags:
        - Key: Name
          Value: soc-lab-bastion

  PrivateInstance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t3.micro
      ImageId: ami-0df4b2961410d4cff
      KeyName: !Ref KeyName
      IamInstanceProfile: !Ref EC2InstanceProfile
      NetworkInterfaces:
        - AssociatePublicIpAddress: false
          DeviceIndex: '0'
          GroupSet:
            - !Ref PrivateHostSG
          SubnetId: !Ref PrivateSubnet
      Tags:
        - Key: Name
          Value: soc-lab-private-host

Outputs:
  VpcId:
    Value: !Ref LabVPC
  PublicSubnetId:
    Value: !Ref PublicSubnet
  PrivateSubnetId:
    Value: !Ref PrivateSubnet
  BastionPublicIP:
    Value: !GetAtt BastionInstance.PublicIp
  PrivateInstanceId:
    Value: !Ref PrivateInstance
```

### Template notes

This template is intentionally simple so students can understand each resource before extending the design.[page:1][page:2] The AMI value shown is an example only and should be updated for the chosen region before deployment, because AMI IDs vary by region and over time.[web:27]

A next improvement is to replace hardcoded AMIs with Systems Manager public parameters or a mapping per region. Another useful improvement is to add VPC endpoints, S3 log storage, KMS encryption, and stricter outbound controls for a more realistic security build.[web:13][web:14]

## Bash automation

AWS provides CloudFormation examples using the AWS CLI with Bash, which makes Bash scripting a useful way to automate deployments, validations, and cleanup in this project.[web:22][web:25] The scripts below keep the lab reproducible and GitHub-ready.

### `scripts/configure.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

REGION="ap-southeast-2"
STACK_NAME="soc-lab"
TEMPLATE_FILE="templates/soc-lab.yaml"

aws sts get-caller-identity >/dev/null
aws configure set default.region "$REGION"
aws configure set default.output json

echo "AWS CLI configured for region: $REGION"
echo "Stack name: $STACK_NAME"
echo "Template file: $TEMPLATE_FILE"
```

### `scripts/deploy.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

STACK_NAME="soc-lab"
REGION="ap-southeast-2"
KEY_NAME="your-keypair-name"
MY_IP="203.0.113.10/32"

aws cloudformation validate-template \
  --template-body file://templates/soc-lab.yaml \
  --region "$REGION"

aws cloudformation deploy \
  --stack-name "$STACK_NAME" \
  --template-file templates/soc-lab.yaml \
  --parameter-overrides \
    KeyName="$KEY_NAME" \
    AllowedSSHLocation="$MY_IP" \
  --capabilities CAPABILITY_NAMED_IAM \
  --region "$REGION"

aws cloudformation describe-stacks \
  --stack-name "$STACK_NAME" \
  --region "$REGION" \
  --query 'Stacks[0].Outputs' \
  --output table
```

### `scripts/validate.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

STACK_NAME="soc-lab"
REGION="ap-southeast-2"

aws cloudformation describe-stacks \
  --stack-name "$STACK_NAME" \
  --region "$REGION" \
  --query 'Stacks[0].StackStatus'

aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=soc-lab-bastion,soc-lab-private-host" \
  --region "$REGION" \
  --query 'Reservations[*].Instances[*].[InstanceId,State.Name,PrivateIpAddress,PublicIpAddress]' \
  --output table

aws cloudtrail describe-trails --region "$REGION"
aws guardduty list-detectors --region "$REGION"
```

### `scripts/destroy.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

STACK_NAME="soc-lab"
REGION="ap-southeast-2"

aws cloudformation delete-stack \
  --stack-name "$STACK_NAME" \
  --region "$REGION"

aws cloudformation wait stack-delete-complete \
  --stack-name "$STACK_NAME" \
  --region "$REGION"

echo "Stack deleted successfully"
```

### Make scripts executable

```bash
chmod +x scripts/*.sh
```

## Step-by-step deployment

### Step 1: Create the project folder

```bash
mkdir -p aws-cloud-security-soc-lab/{templates,scripts,userdata,docs}
cd aws-cloud-security-soc-lab
git init
```

This creates the structure for templates, scripts, bootstrap files, and documentation. Initializing Git early helps preserve every infrastructure and security change as the lab evolves.[page:2]

### Step 2: Save the CloudFormation template

Create `templates/soc-lab.yaml` and paste the template from this document. Then run:

```bash
aws cloudformation validate-template \
  --template-body file://templates/soc-lab.yaml \
  --region ap-southeast-2
```

Template validation catches syntax errors before any resources are created, which is a core Infrastructure as Code practice.[page:2]

### Step 3: Create an EC2 key pair

```bash
aws ec2 create-key-pair \
  --key-name soc-lab-key \
  --query 'KeyMaterial' \
  --output text > soc-lab-key.pem
chmod 400 soc-lab-key.pem
```

This creates the SSH key used to access the bastion host. Store the private key securely and never commit it to GitHub.

### Step 4: Deploy the stack

```bash
./scripts/deploy.sh
```

If the script is not customized yet, replace the key pair name and source IP range first. Restricting SSH to the student’s public IP is safer than opening access broadly.

### Step 5: Verify stack outputs

```bash
aws cloudformation describe-stacks \
  --stack-name soc-lab \
  --region ap-southeast-2 \
  --query 'Stacks[0].Outputs' \
  --output table
```

Record the bastion public IP and private instance ID because they are needed for the next steps.

### Step 6: Enable AWS-native security visibility

Enable CloudTrail, GuardDuty, and Security Hub so the lab behaves like a monitored cloud environment. AWS Security Hub checks CloudTrail-related controls, and GuardDuty integrates with Security Hub to surface findings in a broader security view.[web:7][web:10]

Create a multi-Region CloudTrail:

```bash
aws s3 mb s3://soc-lab-cloudtrail-logs-UNIQUE-SUFFIX --region ap-southeast-2

aws cloudtrail create-trail \
  --name soc-lab-trail \
  --s3-bucket-name soc-lab-cloudtrail-logs-UNIQUE-SUFFIX \
  --is-multi-region-trail \
  --region ap-southeast-2

aws cloudtrail start-logging \
  --name soc-lab-trail \
  --region ap-southeast-2
```

Enable GuardDuty:

```bash
aws guardduty create-detector \
  --enable \
  --region ap-southeast-2
```

Enable Security Hub:

```bash
aws securityhub enable-security-hub \
  --region ap-southeast-2
```

### Step 7: Connect to the bastion host

```bash
ssh -i soc-lab-key.pem ec2-user@<BASTION_PUBLIC_IP>
```

From the bastion host, connect to the private instance using its private IP address. This demonstrates a common secure administration pattern where internal workloads are not directly exposed to the internet.

### Step 8: Install base tools on the private instance

```bash
sudo yum update -y
sudo yum install -y curl jq unzip
```

These utilities are useful for agent installation, diagnostics, and lightweight automation on Amazon Linux.

### Step 9: Install CrowdStrike Falcon on the workload

CrowdStrike trial access is obtained from the vendor’s trial pages, and the exact installation package and customer ID depend on the tenant assigned to the student or evaluation account.[web:16][web:23] The exact sensor download path should be copied from the Falcon console because package names and onboarding steps vary by operating system and release.[web:16][web:18]

A typical Linux installation flow looks like this:

```bash
# Example only - replace with the package from your Falcon console
curl -O https://<your-crowdstrike-download-url>/falcon-sensor.rpm
sudo yum install -y falcon-sensor.rpm

# Replace CID with your tenant's customer ID checksum value
sudo /opt/CrowdStrike/falconctl -s --cid=<YOUR_CROWDSTRIKE_CID>
sudo systemctl enable falcon-sensor
sudo systemctl start falcon-sensor
sudo systemctl status falcon-sensor
```

The purpose of this step is to add workload-level telemetry and protection to the Linux server so cloud infrastructure monitoring is paired with endpoint or workload security monitoring.[web:12][web:15] This combination is useful because GuardDuty focuses on AWS-side signals, while CrowdStrike adds visibility inside the host and across broader cloud security workflows.[web:12][web:30]

### Step 10: Generate lab activity

A SOC lab is more valuable when there is activity to observe. Generate benign test activity such as repeated failed SSH attempts from an authorized test box, package installation, IAM enumeration from an allowed admin account, and CloudTrail-visible API actions so detections and logs become easier to study.[web:30][web:13]

Simple activity examples:

```bash
aws sts get-caller-identity
aws ec2 describe-instances --region ap-southeast-2
aws s3 ls
```

On the instance, create process and file activity:

```bash
touch /tmp/lab-test-file
ps aux | head
sudo yum repolist
```

The goal is not to attack the environment recklessly, but to create traceable events that can be investigated safely.

### Step 11: Review findings

Use the AWS console and CLI to review detections.

```bash
aws guardduty list-findings \
  --detector-id <DETECTOR_ID> \
  --region ap-southeast-2

aws securityhub get-findings \
  --region ap-southeast-2
```

In the CrowdStrike Falcon console, check whether the private host appears, whether the sensor is healthy, and whether workload telemetry or detections are visible for the instance.[web:12][web:16] This is the SOC part of the lab: infrastructure events, account activity, and host activity are all reviewed together.[web:30][web:12]

### Step 12: Clean up

```bash
./scripts/destroy.sh
aws guardduty list-detectors --region ap-southeast-2
```

Also stop CloudTrail logging, disable Security Hub if desired, and remove leftover S3 buckets or manually created resources. Cleanup is part of secure cloud operations because unused resources create cost and risk exposure.[page:2][web:27]

## What each part teaches

| Component | What is learned |
|---|---|
| VPC and subnets | How network segmentation reduces exposure and organizes workloads.[page:1] |
| Security groups | How stateful firewall rules control access between zones. |
| EC2 with IAM roles | How compute resources securely access AWS services without hardcoded credentials.[web:5] |
| CloudTrail | How AWS API logging supports auditing and investigations.[web:7] |
| GuardDuty | How AWS-native threat detection identifies suspicious cloud behavior.[web:30] |
| Security Hub | How findings from services can be centralized for review.[web:10] |
| CrowdStrike Falcon | How workload and cloud security visibility can complement AWS-native telemetry.[web:12][web:15] |
| Bash scripting | How to automate deployment, validation, and cleanup repeatedly.[web:22][web:25] |
| CloudFormation | How Infrastructure as Code makes environments reproducible and reviewable.[page:1][page:2] |
| GitHub structure | How to package a cloud security project professionally for portfolios and collaboration.[page:2] |

## Advanced extensions

After the base lab works, extend it with more mature controls so it better resembles real cloud security engineering.[web:13][web:14] Strong extension ideas include:

- S3 bucket encryption and lifecycle policies for log storage.
- KMS keys for stronger control over encryption.
- VPC Flow Logs to study network traffic patterns.
- Systems Manager Session Manager to reduce SSH dependence.
- AWS Config rules for continuous compliance checks.
- CloudFormation Guard to validate templates before deployment, which AWS highlights as a useful compliance review approach.[page:2]
- A small vulnerable test application in the private subnet for safe investigation exercises.
- CI/CD deployment from GitHub Actions for template validation and stack deployment.

## GitHub publishing notes

When publishing this project, include a strong `README.md` with the architecture diagram, prerequisites, deployment commands, screenshots of AWS and CrowdStrike findings, and a warning that the lab must be deployed only in the student’s own account.[web:27][web:16] The GitHub repository should exclude secrets, private keys, Falcon onboarding values, and any account-specific identifiers.

Recommended `.gitignore` entries:

```gitignore
*.pem
.env
*.tfstate
.aws/
secrets/
```

Also document estimated costs, tested region, tested AMI, and the exact CrowdStrike trial assumptions used during the project. That makes the repository more reproducible for future reviewers and recruiters.

## Troubleshooting

Common issues and fixes:

- Stack fails on IAM capability, add `--capabilities CAPABILITY_NAMED_IAM` to the deploy command.[web:22]
- AMI not found, replace the sample AMI with a valid Amazon Linux image for the chosen region.[web:27]
- No GuardDuty findings yet, wait for telemetry or generate safe test activity.[web:30]
- Security Hub has no useful data, make sure CloudTrail is enabled because it is a referenced control area in Security Hub guidance.[web:7]
- CrowdStrike sensor does not appear, recheck the package, CID value, region, OS support, and trial tenant instructions.[web:16][web:18]
- SSH blocked, verify the source IP range used in `AllowedSSHLocation` and confirm the security group rule.

## Learning outcomes

A student who completes this project will understand how to design a small AWS environment, secure it with layered controls, deploy it using CloudFormation, automate it with Bash, and observe security telemetry using both AWS-native services and CrowdStrike Falcon.[page:1][page:2][web:12][web:30] The student will also learn a portfolio-ready workflow: define infrastructure as code, validate it, deploy it, monitor it, investigate it, and clean it up responsibly.[page:2][web:22]

This project is especially valuable for cloud security, SOC analyst, blue team, and junior cloud engineering pathways because it combines architecture, automation, monitoring, and incident-oriented thinking in one lab.[web:13][web:30][web:12]

## Final implementation advice

Build the project in phases instead of trying to enable every service at once. First deploy the network and EC2 hosts, then enable CloudTrail and GuardDuty, then install CrowdStrike, and finally add advanced controls such as Config, encryption, and policy validation.[page:1][page:2][web:30]

That phased method keeps the lab understandable for beginners while still making the finished project advanced enough to showcase real cloud security engineering practice on GitHub.[page:2][web:27]
