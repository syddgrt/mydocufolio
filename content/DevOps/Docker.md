This is, a literal game changer, basically it fixes the issue of 

"it works on my machine, why didnt it work on the server"

with containerization, you basically includes everything the application needs to run inside a container

Docker Containers works like these bcuz they run on top of a single host OS kernel. They use LInux Kernel features like
- [[Namespaces]]
- Cgroups 
Which allows for isolation and resource management

Basically in a nutshell
- Put app inside a box
- Put all the dependencies inside the box
- Ship the blueprint of the box (Docker Image) anywhere
	- Usually by utilizing Container Registries like Docker Hub, Azure Container Registries.
- Still works
