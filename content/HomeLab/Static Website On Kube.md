Static Website 

sydhkl/static-web-app uses amd64 architecture which prevents my pi (worker node) from being able to deploy it

SOLUTION 
- Utilizes *docker buildx* for multi-platform image building
- Build the image for ARM (not the best way since standards for containers are usually amd)

[Multi-platform | Docker Docs](https://docs.docker.com/build/building/multi-platform/)

Use docker buildx

