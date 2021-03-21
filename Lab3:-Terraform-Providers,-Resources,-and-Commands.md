# Terraform Providers, Resources, and Commands

<p>In this lab, We will configure AWS as Terraform Provider and Create some Resources with it, Also, we will evaluate different terraform commands:  </p> 

    1.  Configure AWS as a provider and download the Terraform plugin for AWS.

    2.  Validate the resource section for EC2-Instace creation.

    3.  Make sure the indentation of HCL Language is fine.

    4.  Plan the infrastructure by using Terraform.

    5.  Create the infrastructure using Terraform.

    6.  Add another resource section for Security Group creation in AWS.

    7.  Plan the new changes and observe what exactly is getting changed.

    8.  Update the new changes by using Terraform.

    9.  Destroy the complete infrastructure.

### Let's Begin Now
<p>  For the start we must have terraform code written in HCL Language to create basic infrastructure like VPC, Subnet and VM.

First Let's create one file with name "main.tf" and enter the below code in the file </p>


