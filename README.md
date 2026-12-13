# Ritual Roast: containerised web app on AWS, deployed with CloudFormation and GitHub Actions

A personal project to learn infrastructure as code and CI/CD end to end. A containerised web app runs on **ECS Fargate** behind an **Application Load Balancer** and talks to a private **RDS MySQL** database. Every piece of infrastructure is defined in **CloudFormation** and deployed by **GitHub Actions**, with no manual console clicking.

> **Status: all AWS resources have been deleted due to cost constraints.** This is a personal learning project, and the load balancer, RDS instance and public IPv4 addresses are billed by the hour. The stack was deployed and tested end to end, then torn down, so the live URL no longer works. Everything can be recreated from this repo by running the pipelines in the order described below.
<img width="907" height="471" alt="1797149616725_image" src="https://github.com/user-attachments/assets/d00fd1ae-ae69-4817-9ceb-006f735124f1" />

## Architecture

```
                         Internet
                            │  HTTP :80
                   ┌────────▼─────────┐
                   │ Application Load │   public subnets (2 AZs)
                   │ Balancer         │   ALB security group: 80 from anywhere
                   └────────┬─────────┘
                            │  forwards to target group (type: ip)
                   ┌────────▼─────────┐
                   │ ECS Fargate      │   public subnets (2 AZs), public IP for
                   │ tasks (2)        │   outbound only (image pull, logs), no NAT
                   └───┬──────────┬───┘
        reads secret   │          │  MySQL :3306 (DB SG: allowed only from app SG)
   ┌───────────────────▼┐      ┌──▼──────────────────┐
   │ Secrets Manager    │      │ RDS MySQL 8.4       │   private DB subnets (2 AZs)
   │ (RDS-managed       │      │ db.t4g.micro        │   not publicly accessible
   │  password)         │      └─────────────────────┘
   └────────────────────┘
```

Request flow: browser → ALB listener `:80` → target group → a healthy task on port `80` → RDS on `3306`.

## Tech stack

| Area | What I used |
|---|---|
| Compute | Amazon ECS on Fargate (cluster, task definition, service) |
| Load balancing | Application Load Balancer, HTTP listener, IP target group with health checks |
| Database | Amazon RDS for MySQL in private subnets |
| Secrets | RDS-managed master password in AWS Secrets Manager (read by the ECS task execution role) |
| Images | Docker, Amazon ECR, built on an EC2 instance reached through SSM Session Manager |
| Networking | VPC, public / private / DB subnets across two AZs, internet gateway, security groups |
| IaC | AWS CloudFormation, with cross-stack exports and imports |
| CI/CD | GitHub Actions: lint, security scan, validate, change-set preview, deploy |

## CloudFormation stacks

Each stack lives in its own template and is deployed on its own, so I can create and delete the expensive parts independently.

| Order | Stack | Template | Creates | Exports for others |
|---|---|---|---|---|
| 1 | `ritiual-networking` | `template.yaml` | VPC, public, private and DB subnets, route tables, internet gateway, ALB / APP security groups | VPC ID, subnet IDs, security group IDs |
| 2 | Docker build host | `Docker_EC2.yaml` | EC2 instance, role and instance profile with SSM and ECR access | none |
| 3 | `ritiual-RDS-instance` | `RDS_instance.yaml` | DB subnet group, DB security group, MySQL instance, managed secret | DB endpoint, secret ARN |
| 4 | `ritiual-Load-Balancer` | `Load_balancer.yaml` | ALB, listener, target group | target group ARN |
| 5 | `ritiual-ECS-Cluster` | `ECS_cluster.yaml` | log group, task execution role, cluster, task definition, service | none |

Stacks 3 and 4 do not depend on each other. Stack 5 imports from both, so it is always last.

## Network and security design

- **Three tiers of subnets, two AZs each:** public (ALB, tasks), private, and dedicated DB subnets. RDS needs a subnet group that spans at least two AZs even when it is single-AZ.
- **No NAT gateway.** A NAT gateway cannot be stopped, only deleted, and costs roughly ₹3,000 a month. Fargate tasks run in the public subnets with a public IP used only for outbound traffic. Inbound is controlled by security groups, so tasks are not exposed directly.
- **Security groups reference each other instead of IP ranges:** the ALB group accepts port 80 from the internet, the app group accepts port 80 from the ALB group, and the DB group accepts port 3306 from the app group.
- **No SSH.** The build host is managed through SSM Session Manager (instance profile with `AmazonSSMManagedInstanceCore`), so no key pair and no inbound ports.
- **No password in the repo or the pipeline.** RDS generates the master password (`ManageMasterUserPassword: true`) and stores it in Secrets Manager. The ECS task definition injects `DB_USER` and `DB_PASSWORD` from that secret at start-up.
- **Encryption:** RDS storage uses the AWS-managed key (free), so there is no customer-managed KMS key to pay for.

## CI/CD pipeline (GitHub Actions)

One workflow per stack, triggered by changes to that stack's template.

1. **Test** (every push and pull request)
   - `cfn-lint` for template correctness and best practices
   - Trivy config scan for security issues
   - `aws cloudformation validate-template`
2. **Preview** (pull requests only): `aws cloudformation deploy --no-execute-changeset` creates a change set without applying it, so I can review what would be added, changed or **replaced** before merging.
3. **Deploy** (push to `main`, behind a protected `production` environment): `aws cloudformation deploy`, then print the stack outputs.

AWS credentials are stored as GitHub secrets. A cleanup step deletes a stack stuck in `ROLLBACK_COMPLETE` before redeploying, because such a stack cannot be updated.

## Deploying

1. Deploy the networking stack.
2. Start the build host, connect with Session Manager, build the image, and push it to ECR (create the repository once with `aws ecr create-repository`).
3. Deploy the RDS and load balancer stacks.
4. Deploy the ECS stack with the image URI (`--parameter-overrides ImageUri=<account>.dkr.ecr.<region>.amazonaws.com/<repo>:<tag>`). The service starts tasks on its own once the stack is created.
5. Open the ALB DNS name (stack output `ALBDnsName`) in a browser.

## Tearing it down (to stop billing)

Stacks that import another stack's exports must be deleted first, so delete in reverse order:

1. ECS stack (stops the tasks and removes the service, task definition and cluster)
2. Load balancer stack and RDS stack
3. Docker build host stack
4. Networking stack

```bash
aws cloudformation delete-stack --stack-name <stack>
aws cloudformation wait stack-delete-complete --stack-name <stack>
```

Then check the Billing console the next day. Remaining items to clean up by hand: the ECR repository and its images, if created outside the stacks.

## Cost notes

| Resource | Behaviour |
|---|---|
| NAT gateway | Avoided entirely (hourly cost, cannot be stopped) |
| ALB | Billed hourly while it exists, cannot be stopped; delete the stack |
| RDS | `db.t4g.micro`, single AZ, backups off, delete policy `Delete` |
| Fargate tasks | Billed only while tasks run; set desired count to 0 or delete the stack |
| Public IPv4 addresses | Small hourly charge each (ALB, tasks, build host) |
| Secrets Manager | About $0.40 a month per secret, removed with the database |

Backups are disabled on purpose, since this is a disposable personal project. For anything real, enable them and use a snapshot deletion policy.

## What I learned

**GitHub Actions**
- Workflows only run from `.github/workflows/` at the repo root. A `paths:` filter must match real filenames: `.yml` and `.yaml` differ, and a leading `./` never matches. A non-matching filter means no run at all, not a failed run.
- Conditions use `github.event_name`, not `github.action`.
- `cfn-lint` exits non-zero on warnings, so a warning fails the test job.
- Template parameters without a default must be passed through `--parameter-overrides` in every deploy step.

**CloudFormation**
- A change set compares the new template with the last deployed template. It does **not** detect manual changes; drift detection is a separate feature.
- A stack whose first creation fails ends in `ROLLBACK_COMPLETE` and cannot be updated, only deleted, because there is no known-good state to compare against.
- Exports and imports tie stacks together: an export in use cannot be changed or deleted, which defines the teardown order.
- Avoid hard-coded names, AZs and AMI IDs. Logical IDs and stack names have character limits.
- The first failure in the stack's Events tab is the real cause; the later ones are consequences.

**Networking, IAM and ECS**
- A public subnet is not enough: the instance also needs a public IP and a route to the internet gateway. A timeout to the SSM endpoint was the symptom.
- An EC2 instance gets IAM permissions through an **instance profile** that wraps a role.
- With `NetworkInterfaces`, the subnet and security groups belong on the interface, not on the instance.
- ECS: a **task definition** is the blueprint, a **task** is one running copy, and a **service** keeps N tasks running, replaces failed ones, registers them with the target group and performs rolling deployments. The **execution role** (pull image, write logs, read secrets) is different from the **task role** (the application's own AWS permissions).
- Port mismatches are the classic failure: the app port, the container port, the target group port and the security group rule must all agree, otherwise targets stay unhealthy.

## Known issues and next steps

- **`APP-SG` export points at the ALB security group.** In the networking template, the `APPSecurityGroup` output uses `!Ref ALBSecurityGroup`, so the app and database rules effectively trust the ALB group instead of a separate app group. It works, but tasks are reachable on port 80 directly. Fix: `Value: !Ref APPSecurityGroup`. Because exports in use cannot change, apply it while no other stack is deployed.
- **Application-level database writes were not verified.** The infrastructure side is complete (RDS is reachable from the tasks, and credentials are injected as `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` and `DB_PASSWORD`), but the PHP code must read those variables and the target tables must exist before form submissions are saved. The goal of this project was the deployment pipeline and AWS infrastructure, not the application code.
- HTTP only. Next step: HTTPS with an ACM certificate and a custom domain.
- Image tag is `latest` by default. Next step: tag with the commit SHA and pass it to the ECS stack.
- Pipeline credentials are access keys in GitHub secrets. Next step: GitHub OIDC with an IAM role, so there are no long-lived keys.
- Next step: build and push the image from GitHub Actions instead of the build host.
