# USF-Guesser: Terraform Infrastructure (AWS EC2)

**Course:** CIS4930 · Terraform & Docker IaC Assignment
**Option:** 6 (Design Your Own) on the AWS Learner Lab environment

## Purpose

This folder holds the Infrastructure as Code for [USF-Guesser](https://github.com/jsouvenir/USF-Guesser), a GeoGuessr-style campus game. Terraform provisions an EC2 instance and security group on AWS. The instance boots, installs Docker, and runs the backend container. A test script then checks that the app is reachable over HTTP.

**Industry application:** Teams define servers in version-controlled code instead of console clicks. The same config can be reviewed, reproduced on another account, torn down cleanly, and run automatically from a CI/CD pipeline (the follow-on GitHub Actions project).

## Architecture

```
terraform apply
   ├── aws_security_group   app port open, SSH from my IP only
   └── aws_instance (t3.micro, us-east-1)
          └── user_data.sh → install Docker → docker run <backend image>

test.sh <public-ip> → curl /health → exit 0 (pass) or nonzero (fail)
```

## Repo Layout

```
infra/
├── main.tf          provider, security group, EC2 instance
├── variables.tf     region, instance type, image, my IP
├── outputs.tf       public IP / app URL
├── user_data.sh     boot script: install Docker, run container
├── test.sh          automated HTTP health check
└── README.md
```

## Prerequisites

- Terraform, AWS CLI, Docker installed
- AWS Learner Lab session started
- Credentials from **AWS Details → AWS CLI** pasted into `~/.aws/credentials` (they expire when the session ends, so re-copy each session)
- Backend image pushed to GHCR and set to **public**

Verify:

```bash
terraform version
docker version
aws sts get-caller-identity
```

## Deploy, Test, Destroy

Run from `infra/`:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply

./test.sh $(terraform output -raw public_ip)

terraform plan        # expected: No changes
terraform destroy
```

## Plan (Part 1)

- [ ] **Setup:** install tools, configure Learner Lab credentials, screenshot `terraform version` / `docker version`
- [ ] **App slice:** backend has a `/health` route and a Dockerfile; image builds and runs locally; push to GHCR (public)
- [ ] **`main.tf`:** AWS provider (`us-east-1`), security group, `t3.micro` instance with pinned AMI ID, `key_name = "vockey"`
- [ ] **`user_data.sh`:** install Docker, `docker run` the backend image
- [ ] **`outputs.tf`:** public IP
- [ ] **`test.sh`:** curl `/health`, retry ~2 min while the instance boots, nonzero exit on failure
- [ ] **Lifecycle run:** init → fmt → validate → plan → apply → test → second plan (no changes)
- [ ] **Evidence:** screenshot test output, second plan, and destroy *before* destroying
- [ ] **Git:** `.gitignore` in place, at least two meaningful commits, push
- [ ] **Submit:** repo URL + screenshots in Canvas

## Notes

- **Second plan must show no changes:** pin the AMI ID instead of looking up `most_recent`.
- **Debugging boot issues:** SSH in with `labsuser.pem` and check `/var/log/cloud-init-output.log`.
- **Budget:** Learner Lab has $50. Use `t3.micro`, avoid NAT gateways and RDS, and always `terraform destroy` when finished.
- **Session end:** the lab stops instances and the public IP changes on restart. Apply, test, and screenshot in one session.

## Next: CI/CD Project (Part 2)

- Move state to an S3 backend so local and GitHub Actions share it
- Add Learner Lab credentials (including session token) as GitHub secrets, refreshed before each run
- `.github/workflows/deploy.yml`: on push, build and push the image, `terraform apply`, run `test.sh`
- `.github/workflows/destroy.yml`: manual teardown
