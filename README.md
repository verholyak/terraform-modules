# Terraform Modules: AWS Network

Reusable Terraform module that builds a complete AWS VPC network, plus an example of deploying several environments from the same module.

## `modules/aws_network`

Creates:

- VPC with a configurable CIDR
- Public subnets (one per Availability Zone) + Internet Gateway + route table
- Private subnets + NAT Gateways (with Elastic IPs) + route tables
- Environment-based naming and tags

Inputs: `env`, `vpc_cidr`, `public_subnet_cidrs`, `private_subnet_cidrs`.
Outputs: VPC ID, public and private subnet IDs.

## `projectA`: multi-environment example

The same module is reused for `dev`, `staging` and `prod` networks with different CIDRs and subnet layouts:

```hcl
module "vpc-prod" {
  source               = "../modules/aws_network"
  env                  = "prod"
  vpc_cidr             = "10.10.0.0/16"
  public_subnet_cidrs  = ["10.10.1.0/24", "10.10.2.0/24", "10.10.3.0/24"]
  private_subnet_cidrs = ["10.10.11.0/24", "10.10.22.0/24", "10.10.33.0/24"]
}
```

## Usage

```bash
cd projectA
terraform init
terraform plan
terraform apply
```

Credentials are taken from the standard AWS environment variables or profile, never from the code.

## Tech stack

Terraform · AWS (VPC, Subnets, Internet Gateway, NAT Gateway, Route Tables, EIP)

> Learning project (2020).
