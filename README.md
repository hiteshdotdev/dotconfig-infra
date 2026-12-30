# dotconfig-infra

Terraform that builds the AWS infrastructure for a Flask and MySQL REST API, run by hand or from GitHub Actions.

[![Infra Setup](https://github.com/hiteshdotdev/dotconfig-infra/actions/workflows/infra-setup.yml/badge.svg)](https://github.com/hiteshdotdev/dotconfig-infra/actions/workflows/infra-setup.yml)

The application is in a separate repository: [dotconfig-api](https://github.com/hiteshdotdev/dotconfig-api).

## What it does

- Creates a VPC with two public and two private subnets across two availability zones
- Runs the API on an EC2 instance, installed and started by a first-boot script
- Puts an Application Load Balancer in front, with an ACM certificate for HTTPS
- Points a Route 53 domain at the load balancer
- Stores data in RDS MySQL, in private subnets with no internet route
- Keeps Terraform state in S3, and runs plan, apply and destroy from a manual GitHub Actions workflow

The environment is created and destroyed on demand, so this README does not link to a live site. The badge shows the result of the last workflow run, whether that was a plan, an apply or a destroy.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg">
  <img alt="AWS architecture: a client resolves the domain in Route 53, then goes through the internet gateway to a load balancer in two public subnets, to an EC2 instance on port 8080, to RDS MySQL in private subnets on port 3306" src="docs/diagrams/architecture-light.svg">
</picture>

The subnet ranges and zones shown come from [`terraform.tfvars`](terraform.tfvars). The load balancer checks `/health` on port 8080 every 5 seconds and expects a 200 response.

On first boot, [`template/ec2_install.sh`](template/ec2_install.sh) installs [uv](https://docs.astral.sh/uv/), clones the API repository, writes its `.env` file with the database settings, and starts the API on port 8080.

## Terraform workflow

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/workflow-dark.svg">
  <img alt="Workflow: a manual trigger runs checkout, Terraform setup, AWS credentials and terraform init, then plan, apply and destroy in that order, each only if its box was ticked" src="docs/diagrams/workflow-light.svg">
</picture>

[`infra-setup.yml`](.github/workflows/infra-setup.yml) only runs when someone starts it from the Actions tab. Pushes and pull requests do not trigger it. With no box ticked, it stops after `terraform init`.

## Modules

| Module | Purpose | Main resources | Depends on |
| --- | --- | --- | --- |
| [`networking`](networking/main.tf) | Network layout | VPC, 2 public and 2 private subnets, internet gateway, route tables | None |
| [`security-groups`](security-groups/main.tf) | Firewall rules | 3 security groups: web and SSH, API port, MySQL | `networking` |
| [`rds`](rds/main.tf) | Database | MySQL 5.7 instance (`db.t3.micro`), DB subnet group | `networking`, `security-groups` |
| [`ec2`](ec2/main.tf) | API server | `t3.micro` instance, SSH key pair | `networking`, `security-groups`, `rds` |
| [`load-balancer-target-group`](load-balancer-target-group/main.tf) | Where the load balancer sends traffic | Target group with health check, instance attachment | `networking`, `ec2` |
| [`load-balancer`](load-balancer/main.tf) | Public entry point | Application Load Balancer, HTTP and HTTPS listeners, instance attachment | `networking`, `security-groups`, `ec2`, `load-balancer-target-group`, `certificate-manager` |
| [`hosted-zone`](hosted-zone/main.tf) | DNS for the domain | Alias A record, in an existing hosted zone that it looks up | `load-balancer` |
| [`certificate-manager`](certificate-manager/main.tf) | TLS certificate | ACM certificate, DNS validation records | `hosted-zone` |
| [`s3`](s3/main.tf) | State bucket | S3 bucket | Not used: the call in [`main.tf`](main.tf) is commented out |

`hosted-zone` and `certificate-manager` do not form a cycle with `load-balancer`. Terraform orders individual resources, and the zone lookup does not need the load balancer.

## Design decisions

**Remote state in S3.** [`remote_backend_s3.tf`](remote_backend_s3.tf) stores state in a bucket, so a laptop and a GitHub Actions runner work from the same state. The bucket is not managed by this configuration, so `terraform destroy` does not delete the state it is using.

**Database kept off the internet.** RDS sits in private subnets whose route table has no route to the internet. Its security group accepts port 3306 only from the two public subnet ranges. Nothing in the private subnets needs outbound access, so there is no NAT gateway.

**API server in a public subnet.** The instance downloads uv and clones the API on first boot, so it needs outbound internet access. A public subnet provides that without a NAT gateway. The cost is that the instance can also be reached directly, as listed under [Current limits](#current-limits).

**TLS ends at the load balancer.** ACM issues the certificate, and Terraform creates the DNS records that validate it. The HTTPS listener uses `ELBSecurityPolicy-FS-1-2-Res-2019-08`, which allows only TLS 1.2 with forward secrecy. Traffic from the load balancer to the instance is plain HTTP inside the VPC.

**Security groups split by role.**

| Group | Attached to | Inbound |
| --- | --- | --- |
| Web and SSH | Load balancer, EC2 | 80 and 443 from anywhere, 22 from one fixed IP address |
| API | EC2 | 8080 from anywhere |
| MySQL | RDS | 3306 from the public subnets |

**A new instance when the boot script changes.** User data only runs on first boot, so `user_data_replace_on_change` replaces the instance when the script or a database setting changes. The instance also requires IMDSv2 for metadata requests.

**Database credentials passed in as variables.** The database username, password and name have no defaults. The workflow reads them from GitHub repository secrets.

## Setup

> [!WARNING]
> Applying this creates paid AWS resources, including a load balancer, an EC2 instance, an RDS instance and public IPv4 addresses. MySQL 5.7 is past standard support on RDS, so [Extended Support charges](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-charges.html) can also apply. Destroy the environment when you finish.

### Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install). The workflow uses 1.16.0.
- An AWS account, with credentials in the `default` AWS CLI profile
- An S3 bucket for state, created beforehand
- A domain with a public Route 53 hosted zone
- An SSH key pair

### 1. Set the variables

Edit [`terraform.tfvars`](terraform.tfvars):

| Variable | What to set |
| --- | --- |
| `domain_name` | Your domain, matching the hosted zone |
| `public_key` | Your SSH public key |
| `ec2_ami_id` | An Ubuntu AMI in `us-east-1` (the boot script expects the `ubuntu` user) |
| `vpc_name`, `vpc_cidr` | VPC name and range |
| `cidr_public_subnet`, `cidr_private_subnet`, `us_availability_zone` | Subnet ranges and zones, two of each |
| `bucket_name`, `name`, `environment`, `ec2_user_data_install_apache` | Required by [`variables.tf`](variables.tf) but not used by any active resource |

Set the database values in your shell, not in a file:

```bash
export TF_VAR_db_user='<username>'
export TF_VAR_db_name='<database name>'
read -rs TF_VAR_db_password && export TF_VAR_db_password
```

SSH is limited to one IP address, written directly in [`security-groups/main.tf`](security-groups/main.tf). Change it to your own if you need SSH access.

### 2. Set the backend

Change the bucket name in [`remote_backend_s3.tf`](remote_backend_s3.tf) to your own, then run:

```bash
terraform init
```

### 3. Plan and apply

```bash
terraform plan
terraform apply
```

The outputs are the VPC ID, the hosted zone ID and an SSH command. The SSH command contains a key path from the author's machine, so replace that with yours.

### 4. Destroy

```bash
terraform destroy
```

This deletes the database without a final snapshot, so all its data is lost. The state bucket and hosted zone stay.

### Using GitHub Actions instead

Add these repository secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `DB_USER`, `DB_PASSWORD` and `DB_NAME`. Then open **Actions**, choose **Infra Setup**, select **Run workflow** and tick the steps you want.

Apply and destroy use `-auto-approve`. To review changes first, run with only plan ticked, then start a second run with apply.

## Current limits

- **One instance of everything.** There is one EC2 instance with no auto scaling, and the database is not Multi-AZ.
- **HTTP is not redirected.** Port 80 forwards to the API, so requests can be made without TLS.
- **The load balancer can be bypassed.** Port 8080 on the instance is open to the internet.
- **No database backups.** Backup retention is 0, and storage encryption is not turned on.
- **MySQL 5.7 is old.** It is past RDS standard support.
- **No state locking.** Two runs at the same time could conflict.
- **Certificate timing.** Terraform does not wait for ACM to issue the certificate before creating the HTTPS listener, so a first apply can fail and need a second run.
- **No process manager.** The API runs as a background process and does not restart after a crash or reboot.
- **Database password in plain text.** Terraform stores it in the state file, and the boot script carries it in EC2 user data.
- **Long-lived AWS keys.** The workflow uses stored access keys, with no approval step before apply or destroy.
- **Single environment.** Region, instance sizes and the SSH address are fixed in the code.
