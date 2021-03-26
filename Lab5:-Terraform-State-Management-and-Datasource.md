# Terraform State Management and Datasource

In this lab, we will try to use a remote backend to store our tfstate file and see how we can fetch information for existing resources created in the Cloud account.
    Create a S3 bucket with the name of {YOUR_TEAM_NAME}-tfstate manually.
    Create a resource for Instance Creation and Plan, apply it by using Terraform. Make sure you use default VPC for the Instance Creation.
    Configure Terraform Backend to save state file on your team AWS Bucket.
    Instead of passing the default VPC id to the EC2 Instance Creation Resource, fetch the default VPC id by using Data Source.
    Create an output for default VPC as well by using Data Source in Terraform.

Create a S3 bucket with the name of {YOUR_TEAM_NAME}-tfstate manually.
Navigate to the S3 service in AWS console. Create a bucket and provide a name {YOUR_TEAM_NAME}-tfstate. By default new bucket has no permission attached to it, to allow terraform to put terraform state file to the s3. We need to create a policy and attach it to the bucket.

{
    "Version": "2012-10-17",
    "Id": "Policy1616675721479",
    "Statement": [
        {
            "Sid": "Stmt1616675618416",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::456649533812:user/Rahul"
            },
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::devninja-tfstate"
        },
        {
            "Sid": "Stmt1616675714897",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::456649533812:user/Rahul"
            },
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::devninja-tfstate/tfstate/"
        }
    ]
}

change the arn's and bucket path in the policy. 


Create a resource for Instance Creation and Plan, apply it by using Terraform. Make sure you use default VPC for the Instance Creation.

Now Let us create tf file which will create ec2 instance in AWS with default VPC. 

Configure Terraform Backend to save state file on your team AWS Bucket.

Use the resource s3 backend to save the state file in s3

Instead of passing the default VPC id to the EC2 Instance Creation Resource, fetch the default VPC id by using Data Source.

Use a resource to get default VPC ID and pass it to ec2 Instance. 

Create an output for default VPC as well by using Data Source in Terraform.
Use a output variable to print the value of default VPC.
