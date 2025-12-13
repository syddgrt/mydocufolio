State File

Terraforms representation of the real world infrastructure (deployed resource)

It is a JSON file containing information about every resource and data object

It is considered Terraform's source of truth, what Terraform believes exists depends on the State file

Contains Sensitive Info (eg database password)

By running `terraform plan`

Terraform will compare the Terraform Config (Desired State)

with the Terraform State (Actual State)