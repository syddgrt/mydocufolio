
![[Pasted image 20251209191641.png]]

The workflow of devops is simply amazing from a perspective of a software engineer
It all starts with an idea of reducing working in silos, improving the software development pipeline, basically to reduce time to market.

1. [[Development]]
2. [[Git]]/Version Control/Git Repo (Repository for source codes)
3. [[CICD]]Pipeline (To automate movement of source files across servers (dev,stage,prod))
4. [[Docker]] (To containerize applications so that an application are bundled alongside its dependecies, packages, libraries )
5. [[Kubernetes]] (Container orchestration helps orchestrate these containers, self heal, restart pods, so that the uptime is always high )
6. [[DevOps/Terraform|Terraform]]( in thus era, we need terraform, bcuz of Cloud Services, or on demand infrastructure, terraform allows to automate the process of the on demand infrastructure, servers, storages, just by using code, and integrating it with ci.cd pipeline, to provision resources immediately, with consistency, just like code)
7. [[Ansible]]( post-provision configuration(network automation, software installation automation inside a provisioned resource))
8. Prometheus (Collect logs from servers)
9. Grafana (Use the collected prometheus logs to visualizes them in a form of a visualization dashboard)
10. heheheha