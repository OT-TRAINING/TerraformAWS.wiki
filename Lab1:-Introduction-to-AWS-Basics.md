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

<p> We will first try to acheive the task through AWS Managment Console. Now, Let us create a VPC first. In the console navigate the service VPC. This will open VPC dashboard, after that click on  "your VPC". On the right side "create VPC" option available click on that. It's a time to create VPC, choose the name of VPC, CIDR block, tenancy and tags.</p>
![](https://github.com/OT-TRAINING/TerraformAWS/blob/images/images/vpc-service.jpg)

