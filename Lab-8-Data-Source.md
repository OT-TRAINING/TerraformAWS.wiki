## Data Source

<p>Lab: In this lab we will be working with Data Sources:<p/>
 <p> - First we need to fetch the required VPC that already exist in our AWS Account.<p/>
 <p> - Now use the ID of that VPC to create a Subnet.<p/>
 <p> - Now Manually create one AMI image where you have installed Nginx on it.<p/>
 <p> - Now create new Instance using TF where you have to make sure that you are using AMI created by you and it has to MOST Recent.<p/>

<p> To fetch the details of default VPC we will use data "aws_vpc".  <p/>

```
data "aws_vpc" "main" {
    default = true
}
```

<p> Now we use the above vpc ID to create the subnet. Please make sure you choose the CIDR as per VPC <p/>

```
resource "aws_subnet" "main" {
  vpc_id     = data.aws_vpc.main.id
  cidr_block = "172.31.64.0/20"

  tags = {
    Name = "test"
  }
}
```
<p> Now create a image and install nginx onto it using amazon console <p/>

<p> Now lets create a Instance by fetching the AMI ID through Data source. </p>

```
data "aws_ami" "main" {
 
 most_recent = true


  filter {
    name   = "name"
    values = ["test-ami"]
  }
 
  owners = ["self"]
}



resource "aws_instance" "main" {
  ami           = data.aws_ami.main.id
  instance_type = var.instance
  
  tags = {
    Name = var.tags
 }
}
``` 

