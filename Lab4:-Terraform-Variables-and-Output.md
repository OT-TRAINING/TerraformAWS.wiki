# Terraform Variables and Output

In this lab, we will try to make our code more generic to enhance re-usability. 

* Variablize the resource block for VM creation and make variable these attributes 
   
   * name
   * machine_type
   * zone
   * metadata
* After updating the code of terraform, apply the changes.
* Create a tfvars file and use it as variable file argument with terraform.
* Once the changes have been applied, create output for these attributes 
   
    * id
    * instance_id
    * network_interface.0.network_ip
* Apply the output changes
* Verify the changes by terraform output command
* Create a resource for network and pass the network id as reference to the subnet resource

## Let's Begin Now

To start with this lab first we need to create two files with names variable.tf, output.tf and terraform.tfvars file.

After creating the files, we have to copy the below mentioned code in required files.

In variable.tf
```
variable "resource_name" {
    type = string
    description = "The name of resources"
    default = "{YOUR_TEAM_NAME}"
}
variable "instance_type" {
    type = string
    default = "t2.micro"
    description = "The instace type"
}
variable "zone_name" {
    type = string
    description = "Please specify the region where you want to provision your resources"
}
```
**Please create the other 2 variables (machine_name and metadata) with reference of above examples.** 

 In above code if you notice that we have provided "default" value section for all variables except "zone_name" as this we want to keep as secret and do not want to keep it in variable.tf file.

If we do not mention value in variables then it looks for the value in "terraform.tfvars" file before asking us to enter the value while running code on console.

Yes, You are thinking right!! Now we have to create "terraform.tfvars" file and mention the value of "zone_name" their only. 

**In terraform.tfvars**
```
zone_name = "us-west-2"
```
In terraform.tfvars file we store secret code that we want as variable but do not want on VCS.

As we have created variables then we need to call them as well in our "main.tf" file so that these values can be used. 

**In main.tf**
```
#Provider
provider "aws" {  
  region     = var.zone_name
  access_key = var.aws_access_key                  
  secret_key = var.aws_secret_key  
}

#VPC Creation 
resource "aws_vpc" "my_vpc" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = "${var.resource_name}-vpc"
  }
}
#Instance Creation
resource "aws_instance" "web-instance" {
  ami           = var.ami # us-west-2
  instance_type = var.instance_type
  tags = {
    "name" = "web-server"
  }
}
```

**Please make the required updates on main.tf file as well.**

**After updating the code of terraform, apply the changes.**

As now we have created all the required values so now we are good to use the APPLY code. 

**Let's revise the commands again**

```
terraform init
```

```
terraform validate
```

```
terraform fmt
```

```
terraform plan -out myplan
```

```
terraform apply --auto-approve myplan
```

**If we are having any doubts about the above mentioned commands then please revise earlier wiki again before moving forward.**

After running PLAN command you will see that values of variables getting used on your console.

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-ss/lab4_pic1.png)
![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-ss/lab4_pic2.png)
![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-ss/lab4_pic3.png)

Apply command will deploy the code on AWS with the name mentioned in variables

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-ss/lab4_pic4.png)

**That was all about variables**

### Now let's get some outputs from the code as well

For the output we need to create output.tf file 

**In output.tf file**

```
output "instance-dns" {
  value = aws_instance.web-instance.public_dns
}
```

**Please create the other 2 outputs (instance_id and vpc_id) with reference of above examples.**

Now we are good to apply the changes again

It means that we again need to run the below commands 

```
terraform init
```

```
terraform validate
```

```
terraform fmt
```

```
terraform plan -out myplan
```

```
terraform apply --auto-approve myplan
```

As everything got created successfully now we can use OUTPUT command of terraform to see the output values.

```
terraform output
```

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-ss/lab4_pic5.png)

You can also see the same on stdout after running "terraform apply" command as well.

![](https://github.com/OT-TRAINING/TerraformAWS/blob/main/images-ss/lab4_pic6.png)

### Create a resource for network and pass the network id as reference to subnetwork resource.

This task we have performed multiple times but this is time when we should understand this as well from code.

So now terraform referencing comes into the picture.

Please add below code in main.tf and add the value at the place of NETWORK where as of now {FILL_HERE} is mentioned 

```
#Subnet creation
resource "aws_subnet" "my_subnet" {
  vpc_id            = {FILL_HERE}      // We need to call the ID of vpc here. (aws_vpc.my_vpc.id)
  cidr_block        = var.subnet_cidr
  availability_zone = "us-west-2a"

  tags = {
    Name = "${var.resource_name}-subnetwork"
  }
}
```

Now you see!! This is how much easy it is to use terraform reference as well.

Now again we can test our code again by running all the terraform commands till apply and make sure we are not hitting any error.

**This is the end of this lab. Please do not forget to run DESTROY command in the end.**