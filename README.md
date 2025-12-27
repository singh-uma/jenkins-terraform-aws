# AWS EC2 Automation using Terraform and Jenkins

## Aim
The aim of this project is to automate the provisioning of AWS EC2 infrastructure using Terraform as Infrastructure as Code (IaC) and Jenkins Freestyle Job as a CI/CD tool. The project eliminates manual cloud resource creation and demonstrates how infrastructure can be deployed in a repeatable, secure, and automated manner using DevOps practices.

---

## Project Overview
This project showcases end-to-end infrastructure automation on AWS by integrating Terraform with Jenkins. Terraform configuration files are stored in a GitHub repository, and Jenkins is configured to pull this code and execute Terraform commands to create an EC2 instance automatically.

Instead of manually creating EC2 instances through the AWS Console, Jenkins triggers Terraform to initialize, plan, and apply the infrastructure configuration. AWS credentials are securely managed using Jenkins Credentials Manager, ensuring no sensitive information is hardcoded in the source code.

This project reflects real-world DevOps workflows where CI/CD pipelines are used not only for application deployment but also for infrastructure provisioning.

---

## Architecture Flow
Developer pushes Terraform code to GitHub  
Jenkins Freestyle Job pulls code from GitHub  
Jenkins injects AWS credentials securely  
Terraform executes init, plan, and apply  
AWS EC2 instance is provisioned automatically  

---

## Technologies Used
- Amazon Web Services (EC2, IAM)
- Terraform
- Jenkins (Freestyle Job)
- Git and GitHub
- Linux (Ubuntu)

---

## Project Structure


jenkins-terraform-aws/
├── provider.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── .gitignore
└── README.md


---

## Terraform Configuration Details

### provider.tf
Defines the AWS provider and specifies the region where resources will be created.

### main.tf
Contains the EC2 resource definition including AMI ID, instance type, and tags.

### variables.tf
Stores configurable variables such as AMI ID and instance type to make the configuration reusable.

### outputs.tf
Outputs the public IP address of the created EC2 instance.

---

## Jenkins Job Configuration
- Job Type: Freestyle Project
- Source Code Management: Git
- Branch: main
- Build Environment: AWS credentials injected using Jenkins Credentials Manager
- Build Step: Execute Shell

Terraform commands executed by Jenkins:


terraform init
terraform plan
terraform apply -auto-approve


---

## Security and Best Practices
- AWS credentials are stored securely in Jenkins Credentials Manager
- No secrets are hardcoded in Terraform files
- Terraform state and provider cache files are excluded using `.gitignore`
- Infrastructure is fully version-controlled and reproducible

---

## Key Outcomes
- Automated EC2 provisioning without manual AWS Console usage
- Secure and repeatable infrastructure deployment
- Practical implementation of Infrastructure as Code
- CI/CD-driven cloud automation workflow

---

## Cleanup
To avoid unnecessary AWS costs, the infrastructure can be destroyed using:


terraform destroy -auto-approve


---

## Learning Objectives
- Understand Terraform Infrastructure as Code concepts
- Automate AWS resource provisioning using Jenkins
- Securely manage cloud credentials in CI/CD pipelines
- Implement real-world DevOps automation practices

---
