# Terraform AWS Multi-Region EC2 Task

## Task Description
Launch Linux EC2 instances in two different AWS regions using a single Terraform configuration file.

## Technologies Used
- AWS EC2
- Terraform
- AWS CLI

## Regions Used
- us-east-1 (N. Virginia)
- ap-south-1 (Mumbai)

## Files
- main.tf – Terraform configuration file to create EC2 instances in two regions

## Steps Performed
1. Configured AWS credentials using AWS CLI.
2. Installed Terraform in AWS CloudShell.
3. Created a single Terraform file with two AWS providers.
4. Launched one EC2 instance in us-east-1.
5. Launched one EC2 instance in ap-south-1.
6. Verified instances in AWS Console.

## Terraform Commands Used
```bash
terraform init
terraform plan
terraform apply
