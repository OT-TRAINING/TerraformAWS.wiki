# Terraform Commands
    - First we need to create one file where we will keep all code provided by team.
    - Now we need to initialize the terraform code and see what all things have been changed.
    - Make sure the indentation of HCL Language is fine.
    - Make sure that we are not having syntax error in tf code.
    - Plan the infrastructure by using Terraform.
    - Create the infrastructure using Terraform.
    - Check what all resources have created in human readble format.
    - Also see all the values assigned to these resources.
    - Add another block of code for SG.
    - Plan the new changes and observe what exactly is getting changed.
    - Update the new changes by using Terraform.
    - Now try to remove ec2 from the console and notice what will happen in terraform.
    - Update the tfstate file without running apply command of terraform.
    - Destroy the complete infrastructure.


## Let's Start

### Step 1: First we need to create one file where we will keep all code provided by team.

<p> 

**Note:- This is important.**

In this task we need to create a tf file and push it to repository


Now we need to initialise the terraform code and see what all things have been changed.

For that we run the command terraform init.
Image1

Make sure the indentation of HCL Language is fine.
For that terraform fmt command will be used
Image2

Make sure that we are not having syntax error in tf code.
For that we will use terraform validate
Image3

Plan the infrastructure by using Terraform.

Run terraform plan to check what resources will be created.
Image4
Image5

Create the infrastructure using Terraform.

Run terraform apply to create infrastructure
Image6
Image7

Check what all resources have created in human readble format.
Also see all the values assigned to these resources.
Add another block of code for SG.
Plan the new changes and observe what exactly is getting changed.
Update the new changes by using Terraform.
Now try to remove ec2 from the console and notice what will happen in terraform.
Update the tfstate file without running apply command of terraform.
Destroy the complete infrastructure.