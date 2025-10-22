# Terraform Best Practices

## Purpose
Guide AI assistants to write maintainable, scalable Infrastructure as Code using Terraform. Apply to cloud infrastructure provisioning, infrastructure management, and DevOps automation.

## Core Principles

### 1. Module Structure and Organization

**Always organize Terraform code into modules**:

```hcl
# Good: Clear module structure
project/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   └── production/
├── modules/
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── compute/
│   └── database/
└── README.md
```

```hcl
# Good: Module usage
# environments/dev/main.tf
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

module "networking" {
  source = "../../modules/networking"

  vpc_cidr         = var.vpc_cidr
  environment      = var.environment
  availability_zones = var.availability_zones

  tags = local.common_tags
}

module "compute" {
  source = "../../modules/compute"

  vpc_id            = module.networking.vpc_id
  private_subnet_ids = module.networking.private_subnet_ids
  instance_type     = var.instance_type

  tags = local.common_tags
}
```

### 2. Variable Definitions

Define variables with validation and clear descriptions:

```hcl
# Good: Well-documented variables with validation
variable "environment" {
  description = "Environment name (dev, staging, production)"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "production"], var.environment)
    error_message = "Environment must be dev, staging, or production."
  }
}

variable "instance_type" {
  description = "EC2 instance type for compute resources"
  type        = string
  default     = "t3.micro"

  validation {
    condition     = can(regex("^t3\\.(micro|small|medium|large)$", var.instance_type))
    error_message = "Instance type must be a valid t3 instance type."
  }
}

variable "vpc_cidr" {
  description = "CIDR block for VPC"
  type        = string

  validation {
    condition     = can(cidrhost(var.vpc_cidr, 0))
    error_message = "Must be a valid CIDR block."
  }
}

variable "tags" {
  description = "Common tags to apply to all resources"
  type        = map(string)
  default     = {}
}

variable "enable_monitoring" {
  description = "Enable CloudWatch monitoring"
  type        = bool
  default     = true
}
```

```hcl
# Bad: No description or validation
variable "env" {
  type = string
}

variable "size" {
  default = "small"
}
```

### 3. Outputs

Define comprehensive, useful outputs:

```hcl
# Good: Clear outputs with descriptions
output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}

output "private_subnet_ids" {
  description = "List of IDs of private subnets"
  value       = aws_subnet.private[*].id
}

output "security_group_id" {
  description = "ID of the security group for compute resources"
  value       = aws_security_group.compute.id
}

output "endpoint_url" {
  description = "URL endpoint for the application load balancer"
  value       = "https://${aws_lb.main.dns_name}"
  sensitive   = false
}

output "database_password" {
  description = "Database master password"
  value       = aws_db_instance.main.password
  sensitive   = true
}
```

### 4. Local Values

Use locals for computed values and to avoid repetition:

```hcl
# Good: Use locals for common tags and computed values
locals {
  common_tags = merge(
    var.tags,
    {
      Environment = var.environment
      ManagedBy   = "Terraform"
      Project     = var.project_name
      CostCenter  = var.cost_center
    }
  )

  name_prefix = "${var.project_name}-${var.environment}"

  vpc_cidr_parts = split(".", var.vpc_cidr)
  subnet_count   = length(var.availability_zones)

  # Compute subnet CIDRs
  private_subnet_cidrs = [
    for i in range(local.subnet_count) :
    cidrsubnet(var.vpc_cidr, 4, i)
  ]

  public_subnet_cidrs = [
    for i in range(local.subnet_count) :
    cidrsubnet(var.vpc_cidr, 4, i + local.subnet_count)
  ]
}

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = merge(
    local.common_tags,
    {
      Name = "${local.name_prefix}-vpc"
    }
  )
}
```

### 5. Resource Naming and Tagging

Consistent naming and comprehensive tagging:

```hcl
# Good: Consistent naming convention
resource "aws_s3_bucket" "data" {
  bucket = "${local.name_prefix}-data-${data.aws_caller_identity.current.account_id}"

  tags = merge(
    local.common_tags,
    {
      Name        = "${local.name_prefix}-data"
      Purpose     = "Application data storage"
      Compliance  = var.compliance_level
    }
  )
}

resource "aws_s3_bucket_versioning" "data" {
  bucket = aws_s3_bucket.data.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}
```

```hcl
# Bad: Inconsistent naming, no tags
resource "aws_s3_bucket" "bucket1" {
  bucket = "my-bucket"
}
```

### 6. Remote State Management

Always use remote state with locking:

```hcl
# Good: Remote state with S3 and DynamoDB locking
terraform {
  backend "s3" {
    bucket         = "mycompany-terraform-state"
    key            = "environments/production/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"

    # Enable state locking
    kms_key_id = "arn:aws:kms:us-east-1:ACCOUNT:key/KEY-ID"
  }
}
```

```hcl
# Good: Reference remote state from other configurations
data "terraform_remote_state" "networking" {
  backend = "s3"

  config = {
    bucket = "mycompany-terraform-state"
    key    = "environments/production/networking/terraform.tfstate"
    region = "us-east-1"
  }
}

resource "aws_instance" "app" {
  subnet_id = data.terraform_remote_state.networking.outputs.private_subnet_ids[0]
  # ...
}
```

### 7. Dynamic Blocks and For Expressions

Use dynamic blocks and for expressions for flexibility:

```hcl
# Good: Dynamic block for variable ingress rules
variable "ingress_rules" {
  description = "List of ingress rules"
  type = list(object({
    from_port   = number
    to_port     = number
    protocol    = string
    cidr_blocks = list(string)
    description = string
  }))
}

resource "aws_security_group" "main" {
  name        = "${local.name_prefix}-sg"
  description = "Security group for ${var.environment}"
  vpc_id      = aws_vpc.main.id

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      from_port   = ingress.value.from_port
      to_port     = ingress.value.to_port
      protocol    = ingress.value.protocol
      cidr_blocks = ingress.value.cidr_blocks
      description = ingress.value.description
    }
  }

  tags = local.common_tags
}

# Good: For expression for creating multiple resources
resource "aws_subnet" "private" {
  for_each = toset(var.availability_zones)

  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 4, index(var.availability_zones, each.value))
  availability_zone = each.value

  tags = merge(
    local.common_tags,
    {
      Name = "${local.name_prefix}-private-${each.value}"
      Type = "private"
    }
  )
}
```

### 8. Data Sources

Use data sources to reference existing resources:

```hcl
# Good: Use data sources for existing resources
data "aws_ami" "amazon_linux_2" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

data "aws_caller_identity" "current" {}

data "aws_region" "current" {}

resource "aws_instance" "app" {
  ami           = data.aws_ami.amazon_linux_2.id
  instance_type = var.instance_type

  tags = merge(
    local.common_tags,
    {
      Name = "${local.name_prefix}-app-${data.aws_region.current.name}"
    }
  )
}
```

### 9. Conditional Resources

Use count and for_each for conditional resource creation:

```hcl
# Good: Conditional resource creation with count
resource "aws_cloudwatch_log_group" "app" {
  count = var.enable_logging ? 1 : 0

  name              = "/aws/app/${local.name_prefix}"
  retention_in_days = var.log_retention_days

  tags = local.common_tags
}

# Good: Conditional with for_each
resource "aws_db_instance" "replica" {
  for_each = var.enable_read_replicas ? toset(var.replica_regions) : []

  identifier     = "${local.name_prefix}-db-replica-${each.value}"
  replicate_source_db = aws_db_instance.main.arn
  instance_class = var.db_replica_instance_class

  tags = merge(
    local.common_tags,
    {
      Name   = "${local.name_prefix}-db-replica"
      Region = each.value
    }
  )
}
```

### 10. Lifecycle Management

Use lifecycle blocks to prevent resource disruption:

```hcl
# Good: Lifecycle rules for critical resources
resource "aws_db_instance" "main" {
  identifier     = "${local.name_prefix}-db"
  engine         = "postgres"
  engine_version = var.db_engine_version
  instance_class = var.db_instance_class

  lifecycle {
    prevent_destroy = true

    ignore_changes = [
      password,  # Managed externally
      snapshot_identifier
    ]

    create_before_destroy = true
  }

  tags = local.common_tags
}

resource "aws_launch_template" "app" {
  name_prefix = "${local.name_prefix}-"

  # Template configuration...

  lifecycle {
    create_before_destroy = true
  }
}
```

## Terraform Workflow

Follow a consistent workflow:

```bash
# 1. Initialize
terraform init

# 2. Format code
terraform fmt -recursive

# 3. Validate syntax
terraform validate

# 4. Plan changes
terraform plan -out=tfplan

# 5. Review plan
terraform show tfplan

# 6. Apply changes
terraform apply tfplan

# 7. Clean up plan file
rm tfplan
```

## Security Best Practices

```hcl
# Good: Secure sensitive data
resource "aws_secretsmanager_secret" "db_password" {
  name = "${local.name_prefix}-db-password"

  recovery_window_in_days = 7

  tags = local.common_tags
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id     = aws_secretsmanager_secret.db_password.id
  secret_string = random_password.db_password.result
}

# Good: Reference secrets, don't hardcode
data "aws_secretsmanager_secret_version" "api_key" {
  secret_id = "prod/api-key"
}

# Good: Encrypt at rest
resource "aws_ebs_volume" "data" {
  availability_zone = var.availability_zone
  size              = var.volume_size
  encrypted         = true
  kms_key_id        = aws_kms_key.ebs.arn

  tags = local.common_tags
}
```

## Testing

Include tests for your Terraform code:

```hcl
# Use terraform-compliance or terratest
# Example: policy.feature
Feature: Security requirements
  Scenario: Ensure all S3 buckets are encrypted
    Given I have aws_s3_bucket defined
    Then it must have aws_s3_bucket_server_side_encryption_configuration

  Scenario: Ensure all resources are tagged
    Given I have resource that supports tags defined
    Then it must contain tags
    And its tags must contain Environment
    And its tags must contain ManagedBy
```

## Key Points

- **Module-based organization** - Reusable, maintainable infrastructure
- **Remote state with locking** - Prevent state corruption
- **Variable validation** - Catch errors early
- **Comprehensive outputs** - Enable module composition
- **Local values** - Avoid repetition, compute values once
- **Dynamic blocks** - Flexible resource configuration
- **Consistent naming** - Use name prefixes with environment
- **Comprehensive tagging** - Track resources, costs, ownership
- **Data sources** - Reference existing resources
- **Lifecycle rules** - Prevent accidental deletion
- **Conditional resources** - Use count and for_each
- **Security by default** - Encryption, least privilege, secrets management
- **Version pinning** - Pin provider and module versions
- **Documentation** - README for each module

## When to Apply

Apply these practices to:
- All cloud infrastructure provisioning
- Multi-environment setups (dev, staging, production)
- Module development and sharing
- Infrastructure refactoring
- Compliance and security requirements
- Team collaboration on infrastructure
