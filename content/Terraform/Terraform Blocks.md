
- **resource** → _“I want this thing to exist because of me.”_
    
- **data** → _“This thing exists already, I just wanna peek.”_
    
- **module** → _“Reuse this pattern.”_
    
- **locals** → _“Variables but only inside this file.”_
    
- **variable** → _“Give me values from outside.”_
    
- **output** → _“Here’s what I created/read.”_


dynamic blocks
write like below: 

1. dynamic "ingress" {
2. for_each = var.service_ports
3. content {
4. from_port = ingress.value
5. to_port = ingress.value
6. protocol = "tcp"
7. }

as if you write like below:


`resource "aws_security_group" "example" { 
`name = "sg-app-web-01"` 
`ingress {` 
`from_port = 80` 
`to_port = 80` 
`protocol = "tcp"` 
`}` 
`ingress {` 
`from_port = 443` 
`to_port = 443` 
`protocol = "tcp" } }`