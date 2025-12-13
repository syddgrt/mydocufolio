
###### Local Backend

- Simple to get started

- Sensitive values in plain text

- Uncollaborative

- Manual

**Remote Backend**

- Terraform Cloud (Managed State File Management system by Hashicorp) 

- Use Amazon S3 or a

- Allows sensitive data encryption

- Automation Possible

- Increase complexity

For AWS remote backend
- DynamoDB used for locking
- S3 bucket used for storage (the state file)

![[Pasted image 20251122004720.png]]

if you start from scratch to create a remote backend

we will have some sort of a chicken and egg scenario

- How do you even declare a remote backend? if you dont have s3 or or dynamodb provisioned yet?
- This is where we use some sort of bootstrapping technique
- We first provision s3 bucket and dynamodb_table 
- We declare it will be LOCAL BACKEND first

1. Declare local 

![[Pasted image 20251122005145.png]]

2. IaC for s3 and dynamodb_table

![[Pasted image 20251122005221.png]]

3. We then run terraform plan + apply. We will then have the resource provision

Now we change(we can now specify we want to use the backend of the one we just deployed)

We then do terraform init, state file will be uploaded into the s3 bucket, now we have a fully working remote backend using s3 and dynamodb