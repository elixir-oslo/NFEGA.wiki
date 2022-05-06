## Prerequisites

- Of course, one needs to have a TSD project to install the service in.
- The TSD project needs to have a separate VM for hosting the microservices inside the project.
- The setup needs a PostgreSQL database, and this would normally be ordered as a service from USIT.
- The setup depends on a proxy server that is web accessible and allowed to interface with TSD File API and TSD RabbitMQ broker.
- For storing mappings of ELIXIR AAI IDs and CEGA user IDs (may be obsolete in near future) another PostgreSQL database is needed for the services on the proxy server.


## Adapting the systems first before deploying service software

- The Docker VM: 
   - [[Install list or required software (docker, postgres-client, python3, crypt4gh). | TSD required software installation]]
   - [[Make sure the system has access to proper entropy source. | TSD Entropy ]]
- The proxy server: 
   - [[Install list of required software (docker, postgres-client). | Proxy required software installation]] Make sure that `openssl` tool is available (usually, it's pre-installed with major Linux distributions).
   - [[The proxy-server needs to be whitelisted to connect to both Rabbit MQ broker (still whitelisted). | Proxy server whitelisting ]]
   - [[Prepare a non-priveleged user for the services to run as| Proxy service user ]]
   - [[Arrange for devops team to access server and maintain service installation| Proxy server access]]
   - [[Request from TSD configuration for project| TSD NFGA Project Setup]]
   - [[Request an TSD File API key (see docker config). | TSD File API connectivity]]
 

## Preparing for services to be deployed and started
- [[Initiate database schema from the Docker VM.| Services Deployment]] 
- [[Configure the virtual host in the TSD RabbitMQ broker | Services Deployment ]]. 
- [[Interact with ELIXIR AAI to set up the proxy service with AAI authentication (needed for later config for Docker services). | ELIXIR AAI]]
- [[Initiate database schema for the proxy server. | Proxy server database]]


## Install and configure micro-service NFEGA software 
- The Docker VM:
   - [[Generate/restore master key pair and self-signed DOA JWT verification key pair. | Keys]]
   - [[Import Docker images for the microservices into TSD and into Docker instance. | Import microservice images into TSD]]
   - [[Transfer the Docker Swarm template deployment YAML file from GitHub. | Docker Swarm deployment file]]
   - [[Adopt the YAML template file to the Docker VM context: | TSD Docker VM Docker Stack file]]
        - Configure env variables in the YAML file.
        - Configure paths for critical storage areas.
        - Generate and configure Docker secrets.
   - Run `docker swarm init` (only the first time).
   - Run `docker stack deploy`.

- The proxy server:
   - [[Pull images. | Proxy server Docker images]]
   - [[Setup Let's Encrypt or other solution to handle HTTPS certificate for the web container. | Proxy server HTTPS certificate]]
   - [Retrieve Docker YAML template deployment file.](https://github.com/neicnordic/LocalEGA-deploy-swarm/)
   - [[Adopt the YAML template file to the proxy server context: | Proxy server Docker Stack file]]
        - Configure env variables in the YAML file.
        - Generate and configure Docker secrets.
   - Run `docker swarm init` (only the first time).
   - Run `docker stack deploy`.


## Connectivity to CEGA

- All connection credentials etc. to interact with CEGA must be configured correctly in the proxy server Docker deployment YAML file.
 