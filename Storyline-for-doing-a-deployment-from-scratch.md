## Prerequisites

- Of course, one needs to have a TSD project to install the service in.
- The TSD project needs to have a separate VM for hosting the microservices inside the project.
- The setup needs a PostgreSQL database, and this would normally be ordered as a service from USIT.
- The setup depends on a proxy server that is web accessible and allowed to interface with TSD File API and TSD RabbitMQ broker.
- For storing mappings of ELIXIR AAI IDs and CEGA user IDs (may be obsolete in near future) another PostgreSQL database is needed.


## Adapting the systems first before deploying service software

- The Docker VM: 
   - [[install list or required software (docker, postgres-client, python3, crypt4gh) | TSD required software installation]] Fabian
   - [[make sure the system has access to proper entropy source | TSD Entropy ]] Dmytro
- The proxy server: 
   - [[install list of required software (docker, postgres-client) | Proxy required software installation]] Dmytro
   - [[the proxy-server needs to be whitelisted to connect to both Rabbit MQ broker (still whitelisted). | Proxy server whitelisting ]] Milen
   - [[Request an TSD File API key (see docker config) | TSD File API connectivity]] Milen
 

## Preparing for services to be deployed and started
- Initiate database schema from the Docker VM. Fabian.
- Configure the virtual host in the TSD RabbitMQ broker. Fabian.
- [[Interact with ELIXIR AAI to set up the proxy service with AAI authentication (needed for later config for Docker services). | ELIXIR AAI]] Dmytro.
- Initiate database schema from the Proxy server


## Install and configure micro-service NFEGA software 
- The Docker VM:
   - Generate/restore master key pair and self signed DOA access key pair
   - [[Import Docker images for the microservices into TSD and into Docker instance.| Import microservice images into TSD]] Kjell - ready for review - Reviewed (Dmytro). LGTM.
   - [[Transfer the Docker Swarm template deployment YAML file from GitHub | Docker Swarm deployment file]]. Kjell - ready for review - Reviewed (Dmytro). Perhaps, we need to expand the section about YAML-file modification. For example, list which services exactly should be left.
   - Adopt the yaml template file to the Docker VM context
        - Configure env variables in YAML file.
        - Configure paths for critical storage areas.
        - generate and configure docker secrets.
   - Run "docker stack deploy".

- The proxy server:
   - Pull images.
   - Setup let's encrypt or other solution to handle HTTPS req certificate for the web container.
   - Retrieve Docker YAML template deployment file.
   - Adopt the yaml template file to the Proxy server context
        - Configure env variables in YAML file.
        - generate and configure docker secrets.   
   - Run "docker stack deploy".


## Connectivity to CEGA

- All connection credentials etc to interact with CEGA must be configured correctly in the proxy-server docker deployment YAML file.
 