## Prerequisites

- Of course you need to have a TSD project to install the service in.
- The TSD project needs to have a separate VM for hosting the microservices inside the project.
- The setup is needing a postgresql database, and this would normally be ordered as a service from USIT

- The setup depends on a proxy server that is web accessible and allowed to interface with TSD File API and TSD RabbitMQ broker.
- For storing mapping of elixir-aai ids and CEGA internal IDs (may be obsolete in near future) another postgresql database is needed.


## Adapting the systems first before deploying service software

- The docker-vm: 
   - [[install list or required software (docker, postgres-client, python3, crypt4gh) | TSD required software installation]] Fabian
   - [[make sure the system has access to proper entropy source | TSD Entropy ]] Dmytro
- The proxy-server: 
   - [[install list of required software (docker, postgres-client) | Proxy required software installation]] Dmytro
   - [[the proxy-server needs to be whitelisted to connect to both Rabbit MQ broker (still whitelisted). | Proxy server whitelisting ]] Milen
   - [[Request an TSD File API key (see docker config) | TSD File API connectivity]] Milen
 

## Preparing for services to be deployed and started
- Initiate database schema from the docker VM
- Configure the virtual host in the TSD RabbitMQ broker
- Interact with ELIXIR AAI to set up the proxy service with AAI authentication (needed for later config for docker services) 


## Install and configure micro-service NFEGA software 
- The docker-vm:
   - [[Import docker images for the micro services into TSD and into docker instance.| Import micro service images into TSD]] Kjell - ready for review
   - [[Transfer the docker swarm deployment yaml file from GitHub | DockerVM swarm deployment file]] Kjell - ready for review
   - Configure env variables in yaml file
   - Configure paths for critical storage areas
   - run "docker stack deploy"

- The proxy server:
   - Nothing to install at the system itself
   - Pull images
   - Retrieve docker yaml deployment file
   - Configure env variables in yaml file
   - Setup let's encrypt or other solution to handle https req certificate for the web container
   - run "docker stack deploy"


## Connectivity to CEGA

- All connection credentials etc to interact with CEGA must be configured correctly in the proxy-server docker deployement yaml file.
 