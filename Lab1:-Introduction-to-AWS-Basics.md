# Introduction to AWS Basics

<p> In this lab, we will try to create the complete infrastructure manually in AWS to see the problems in manual infrastructure creation. </p>

    - Create a VPC network with the name {YOUR_TEAM_NAME}-vpc
    - Create two Public Subnets in VPC, with a range
        10.1.0.0/24
        10.2.0.0/24
    - Create a Nat Gateway in your newly created VPC
    - Create two Private Subnets
        10.3.0.0/24
        10.4.0.0/24
    - Create Routing for Private Subnets to send traffic through NAT Gateway
    - Create one instance inside your private subnet and install Nginx on it
    - Create a LoadBalancer on top of it to access the Nginx page


### Let's Start

#### Create a VPC network with the name {YOUR_TEAM_NAME}-vpc

<p> We will first try to acheive the task through AWS Managment Console. Now, Let us create a VPC first. In the console navigate the service VPC. This will open VPC dashboard, after that click on  "your VPC". On the right side "create VPC" option available click on that. It's a time to create VPC, choose the name of VPC, CIDR block, tenancy and tags. </p>

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/vpc-service.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/vpc-dashboard.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/vpc-setting1.jpg)

</p> Now, the VPC has been created. We can proceed to Subnets. Subnet section is available on the left hand pasge of VPC dashboard. Select subnets and create subnet. Now choose the VPC ID in which you want to create subnets. Give the name to a subnet, select the availibilty zone and put CIDR block and tags (optional). This will create the subnet, If you want to create more subnet you can click on "add new subnet", follow the same process as we did for subnet-1. </p>

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/create-subnet.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/subnet-1.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/public-subnet.jpg)

<p> It's time to create nat gateway. But before creating the NAT gateway, we need elastic IP which will be further associated with NAT gateway. Let us create elastic IP, navigate to elastic IP and Allocate a new elastic IP. This process will create elastic IP, now we need to use this elastic IP with the NAT gateway.  Navigate to NAT gateway. Select the subnet onto which you want to create Gateway and  attach elastic IP. </p>

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/elastic-ip.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/elstic-ip-settins.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/create%20nat-gateway.jpg)

<p> For the Private Subnet, we have to follow the same procedure as of public subnet. </p>

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/private-subnet-01.jpg)

<p> For the routing traffic to NAT gateway we need to create a route table and then adds a route, associate subnets to it. </p>

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/route-table.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/edit-routes.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/RT-subnet-Association.jpg)

<p> For the instance, go to EC-2 service. Create EC-2 instance in private subnet and install Nginx onto it. As this Instance in private subnet and it is not accessible from outside. To connect this instance we need a bastion host, from which we can access this instance. </p>

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/ec2-dashboard.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/ec2-subnet.jpg)

<p> Now, lets move on the last step of a lab creating a LoadBalancer. Navigate to the Loadbalancer and create a new Application load balancer. The load balaner should be internet facing, so attach public subnets to it. After that you need to add Target group to listen to the private Instance. Then curl the loadbalancer DNS name to confirm the working of loadbalancer. </p>

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/LB-create.jpg)

![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/LB-configure.jpg)

**Thank You**



![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/TG.jpg)

