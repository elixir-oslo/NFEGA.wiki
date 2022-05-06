# Deployment index
(Created initially with Dmytro, kept for now, decide if we need it with pointers to the more specific docs for each topic)

### NFEGA USIT server
* Docker setup
* Web setup
* Proxy services
* Configuration
  * Connectivity to CEGA
  * Database connectivity


### NFEGA TSD project backend server
* [[Docker setup|Proxy-server-deployment-and-configuration]]
* Installation of microservices
* Configuration
* Deployment of keys (vault, self-signed messages)
* Configuration of host, docker, services
  * Connectivity to NFEGA USIT server (proxy)
  * Database connectivity

### Automation
* A Makefile exists for some parts
* Ansible an option 

### Maintenance of secrets
* Overview of secrets used by the system
* Secure solution for storing them and provide access to people that need it.