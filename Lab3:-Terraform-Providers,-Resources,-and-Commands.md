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

##  Let's Begin Now

<p>  For the start we must have terraform code written in HCL Language to create basic infrastructure like VPC, Subnet and VM.
First Let's create one file with name "main.tf" and enter the below code in the file </p>

```
#Provider
provider "aws" {
  region     = "us-west-2"
  access_key = "value"                     # This is not best practices.
  secret_key = "value"                     # This is not best practice.   
}

#VPC Creation 
resource "aws_vpc" "my_vpc" {
  cidr_block = "172.16.0.0/16"

  tags = {
    Name = "{Your_Team_Name}-vpc"
  }
}
#Subnet creation
resource "aws_subnet" "my_subnet" {
  vpc_id            = aws_vpc.my_vpc.id
  cidr_block        = "172.16.10.0/24"
  availability_zone = "us-west-2a"

  tags = {
    Name = "{Your_Team_Name}-subnetwork"
  }
}
#Instance Creation
resource "aws_instance" "web-instance" {
  ami           = "ami-005e54dee72cc1d00" # us-west-2
  instance_type = "t2.micro"
}
```

**Do not worry if anything is not clear in above code as we will be discussing it step by step.**

### Provider Section 
In this section we will be mentioning the provider name which we will be using as here we are using "Google". 
```
#Provider
provider "aws" {
  region     = "us-west-2"  #
  access_key = "AKIAWUUTO5F2LTM53NBU"                     # This is not best practices.
  secret_key = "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" # This is not best practice.   
}
```

### Resource Creation 

By using below code we will be creating VPC, Subnet and and EC2-instance.

```
#VPC Creation 
resource "aws_vpc" "my_vpc" {
  cidr_block = "172.16.0.0/16"

  tags = {
    Name = "{Your_Team_Name}-vpc"
  }
}
#Subnet creation
resource "aws_subnet" "my_subnet" {
  vpc_id            = aws_vpc.my_vpc.id
  cidr_block        = "172.16.10.0/24"
  availability_zone = "us-west-2a"

  tags = {
    Name = "{Your_Team_Name}-subnetwork"
  }
}
#Instance Creation
resource "aws_instance" "web-instance" {
  ami           = "ami-005e54dee72cc1d00" # us-west-2
  instance_type = "t2.micro"
}
```

**Note: Please make sure to replace {YOUR_TEAM_NAME} with your correct team name to all 3 places.**

# Time for Action

**Configure AWS as a provider and download the Terraform plugin for AWS.**

To achieve this step we need to run INIT command of terraform. 
```
terraform init
```

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/pic1.png)

After running above command we can see the hidden ".terraform/" directory generated and that is having information about provider and required plugins 

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/pic2.png)

### Validate the resource section

To achieve this step we need to run VALIDATE command of terraform. 
```
terraform validate
```

By running above command we can make sure that our tertaform code in not having any compilation error.
As in VPC section, there was one error where we mentioned "nam" instead of "name", So it gave us very detailed error. 

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/validate-incorrect.png)

We can now replace the vpc code with below code. 
```
#VPC Creation 
resource "aws_vpc" "my_vpc" {
  cidr_block = "172.16.0.0/16"

  tags = {
    Name = "{Your_Team_Name}-vpc"
  }
}
```

Now we can run validate command again to see if code is fixed. 

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/validate_correct.png)

### Make sure the indentation of HCL is correct.

To achieve this step we need to run FMT command of terraform.
```
terraform fmt --diff
```
By running fmt command we can make sure that format and indentation of our code is fine as It makes it easier to read. 

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/fmt_command.png)

### Plan the infrastructure by using terraform.

To achieve this step we need to run PLAN command of terraform.
By running this command we can create execution plan and we can also save this in a file using -out flag 

```
terraform plan -out myplan
```

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/terraform_plan.png)

### Create the Infrastructure using Terraform.

To achieve this step we need to run APPLY command of terraform. 

```
terraform apply myplan
```

After success of this command, VPC, Subnetwork and VM should get created on AWS.

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/terraform_apply.png)

### Add another resource section for Security group creation in AWS.

Now we can add below terraform code of "Security group" creation with our existing code.

```
#Security group creation
resource "aws_security_group" "my-security-group" {
  name = "web_sg"
  vpc_id = aws_vpc.my_vpc.id
  ingress {
    from_port = 80
    to_port = 80
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  ingress {
    from_port = 443
    to_port = 443
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  ingress {
    from_port = 22
    to_port = 22
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port = 0
    to_port = 0
    protocol = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**Note: Please make sure to replace {YOUR_TEAM_NAME} with your correct team name.  **

We can again run the VALIDATE command to make sure that we are not having any compile error in our code. 

```
terraform validate
```
![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/validate_correct.png)

If everything looks good then we are good to move with next step. 

### Plan the new changes and observe what exactly is getting changed.

Now we can run PLAN command again to see what is getting changed. 

```
terrform plan -out myplan
```

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/sg_plan.png)
![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/sg_plan2.png)

By looking to the above images we can see that one resource is getting added this time and i.e. security group.

### Update the new changes by using Terraform.

Now we can update the changes by running APPLY command 

```
terraform apply myplan
```

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/sg_apply.png)

It should simply add the firewall. 

### Destroy the complete Infrastructure.

As we have tested everything so it's time to destroy our infrastructure using DESTROY command of terraform.

```
terraform destroy
```

After running this command terraform will ask for your approval and you can give it by entering yes
  
![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/destroy_1.png)
![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-lab03/destroy_2.png)


