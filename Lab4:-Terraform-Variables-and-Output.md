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
some code here
```
**Please create the other 2 variables (machine_name and metadata) with reference of above examples.** 

 In above code if you notice that we have provided "default" value section for all variables except "zone_name" as this we want to keep as secret and do not want to keep it in variable.tf file.

If we do not mention value in variables then it looks for the value in "terraform.tfvars" file before asking us to enter the value while running code on console.

Yes, You are thinking right!! Now we have to create "terraform.tfvars" file and mention the value of "zone_name" their only. 

**In terraform.tfvars**
```
some code here
```
In terraform.tfvars file we store secret code that we want as variable but do not want on VCS.

As we have created variables then we need to call them as well in our "main.tf" file so that these values can be used. 

**In main.tf**
```
Some code here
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

Images here (terraform plan images here)

Apply command will deploy the code on AWS with the name mentioned in variables

Images here (terraform apply images here)

**That was all about variables**

### Now let's get some outputs from the code as well

For the output we need to create output.tf file 

**In output.tf file**

```
output.tf code here
```

**Please create the other 2 outputs (instance_id and network_interface.0.network_ip) with reference of above examples.**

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

Output image here

You can also see the same on stdout after running "terraform apply" command as well.

Output image 2 here

### Create a resource for network and pass the network id as reference to subnetwork resource.

This task we have performed multiple times but this is time when we should understand this as well from code.

So now terraform referencing comes into the picture.

Please add below code in main.tf and add the value at the place of NETWORK where as of now {FILL_HERE} is mentioned 

```
subnet terraform code here
```

Now you see!! This is how much easy it is to use terraform reference as well.

Now again we can test our code again by running all the terraform commands till apply and make sure we are not hitting any error.

**This is the end of this lab. Please do not forget to run DESTROY command in the end.**