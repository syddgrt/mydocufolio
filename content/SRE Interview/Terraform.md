local_sensitive file - hides the file when deploy

local_file - dont hide the content when deploy

resource "local_file" "ps5" {
  filename     = "/root/ps5.txt"
  content  = "And a PS5!"

  resource "random_pet" "my-pet" {
	  prefix = "Mrs"
	  separator = "."
	  length = "1"
  }
  
  10 / 10

Whenever a resource for a provider that has not yet been utilized in the configuration directory is added, it is necessary to initialize the directory by executing the `terraform init` command.

Please proceed by running the `terraform init` command, followed by the `terraform apply` command.


variable "jedi" {
     type = map
     default = {
     filename = "/root/first-jedi"
     content = "phanius"
     }
  
}

variable "jedi" {
  type = map
  default = {
    filename = "/root/first-jedi"
    content  = "phanius"
  }
}

resource "local_file" "jedi" {
  filename = var.jedi["filename"]
  content  = var.jedi["content"]
}

applying variables to main.tf file from variables declared


terraform precedence

1 - Env 
2 - Terraform.tfvars
3 - auto.tfvars
4. .var or -var-file (command line flags)


declaring variables files

variable "filename" { type = string }

`Terraform` follows a variable definition precedence order to determine the value and  
the command line flag of `–var or –var-file` takes the highest priority.


terraform {

  required_providers {

    azurerm = {

      source  = "hashicorp/azurerm"

      version = "3.75.0"

    }

  }

}

  

provider "azurerm" {

  features {}

}

  

resource "azurerm_resource_group" "rg" {

  name     = "codility"

  location = "uksouth"

}

  
  

#1 Vnet

resource "azurerm_virtual_network" "vnet"{

  

  name = "vnet"

  address_space = ["10.0.0.0/16"]

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  

}

  

#2 subnets

resource "azurerm_subnet" "bastion_subnet" {

  name = "AzureBastionSubnet"

  address_prefixes = ["10.0.0.0/24"]

  resource_group_name = azurerm_resource_group.rg.name

  

}

  

resource "azurerm_subnet" "app_subnet" {

  name = "app_subnet"

  address_prefixes = ["10.0.1.0/24"]

  resource_group_name = azurerm_resource_group.rg.name

  

}

  

resource "azurerm_subnet" "db_subnet" {

  name = "db_subnet"

  address_prefixes = ["10.0.2.0/24"]

  resource_group_name = azurerm_resource_group.rg.name

  

}

  

#3 NIC

resource "azurerm_network_interface" "app_vm_interface"{

  name = "app_vm_interface"

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

}

  

resource "azurerm_network_interface" "db_vm_interface"{

  name = "db_vm_interface"

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

}

  

#4 VM

resource "azurerm_linux_virtual_machine" "app-vm"{

  name = "app-vm"

  admin_username = "adminuser"

  admin_password = "adminPa$$word"

  disable_password_authentication = "false"

  size = "Standard_F2" //not mention, but most common, and needed to properly allocate a vm

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  

  network_interface_ids = [

    azurerm_network_interface.app_vm_interface.id,

  ]

  

  source_image_reference  {

    publisher = "Canonical"

    offer = "0001-com-ubuntu-server-jammy"

    sku = "20_04-lts"

    version = "latest"

  

    os_disk {

      caching = "ReadWrite"

      storage_account_type = "Standard_LRS"

    }

  }

  

}

  

resource "azurerm_linux_virtual_machine" "db-vm"{

  name = "db-vm"

  admin_username = "adminuser"

  admin_password = "adminPa$$word"

  disable_password_authentication = "false"

  size = "Standard_F2" //not mention, but most common, and needed to properly allocate a vm

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  

  network_interface_ids = [

    azurerm_network_interface.db_vm_interface.id,

  ]

  

  source_image_reference {

    publisher = "Canonical"

    offer = "0001-com-ubuntu-server-jammy"

    sku = "20_04-lts"

    version = "latest"

  

    os_disk {

      caching = "ReadWrite"

      storage_account_type = "Standard_LRS"

    }

  }

  

}

  

#5 Public IP

  

resource "azurerm_public_ip" "public_ip_bastion" {

  name = "public_ip_bastion"

  allocation_method = "Static"

  sku = "Standard"

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

}

  

resource "azurerm_public_ip" "public_ip_lb" {

  name = "public_ip_lb"

  allocation_method = "Static"

  sku = "Standard"

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

}

  

#6 bastion host (subnet for bastion)

resource "azurerm_bastion_host" "bastion"{

  name = "bastion"

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  sku = "Standard"

  

  ip_configuration {

    name                 = "bastion_config"

    subnet_id            = azurerm_subnet.bastion_subnet.id

    public_ip_address_id = azurerm_public_ip.public_ip_bastion.id

  }

}

  

#7 load balancer

resource "azurerm_lb" "app_lb"{

  name = "app_lb"

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  sku = "Standard"

}

  

#8 backend address pool

resource "azurerm_lb_backend_address_pool" "app_lb_backend_pool" {

  name = "app_lb_backend_pool"

  loadbalancer_id = azurerm.lb.app_lb.id

}

  

#9 NIC backend address pool

resource "azurerm_network_interface_backend_address_pool_association" "app_lb_association" {

  name = "app_lb_association"

  network_interface_id = azurerm_network_interface.app_vm_interface.id

  ip_configuration_name = azurerm_network_interface.app_vm.name

  backend_address_pool_id = azurerm_lb_backend_address_pool.app_lb_backend_pool.id

  loadbalancer_id = azurerm.lb.app_lb.id

  

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

}

  

#10 load balancer rule

  

resource "azurerm_lb_rule" "app_tcp_80" {

  name                = "app_tcp_80"

  resource_group_name = azurerm_resource_group.rg.name

  loadbalancer_id     = data.azurerm_lb.app_lb.id

  

  protocol = "TCP"

  frontend_port = 80

  backend_port = 80

}

  

resource "azurerm_lb_rule" "app_tcp_443" {

  name                = "app_tcp_443"

  resource_group_name = azurerm_resource_group.rg.name

  loadbalancer_id     = data.azurerm_lb.app_lb.id

  

  protocol = "TCP"

  frontend_port = 443

  backend_port = 443

}

  

output "lb_rule_id" {

  value = data.azurerm_lb_rule.example.id

}

  
  

resource "azurerm_network_security_group" "nsg"{

  name = "env1-nsg"

  location = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

}

  
  
  

#5 nsg association

resource "azurerm_subnet_network_security_group_association" "nsgassoc"{

  subnet_id = azurerm_subnet.subnet2.id #diamond subnet identifier

  network_security_group_id = azurerm_network_security_group.nsg.id

}