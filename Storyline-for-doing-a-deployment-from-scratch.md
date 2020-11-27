## Prerequisites

- Of course you need to have a TSD project to install the service in.
- The TSD project needs to have a separate VM for hosting the microservices inside the project.
- The setup is needing a postgresql database, and this would normally be ordered as a service from USIT

- The setup depends on a proxy server that is web accessible and allowed to interface with TSD File API and TSD RabbitMQ broker.
- For storing mapping of elixir-aai ids and CEGA internal IDs (may be obsolete in near future) another postgresql database is needed.


## Adapting the systems first before deploying service software

- The docker-vm: 
   - install list or required software (docker, postgres-client, python3, crypt4gh)
   - make sure the system has access to proper entropy source 
- The proxy-server: 
   - install list of required software (docker, postgres-client)
   - the proxy-server needs to be whitelisted to connect to both Rabbit MQ broker (still whitelisted).
   - Request an TSD File API key (see docker config)
 

## Preparing for services to be deployed and started
- Initiate database schema from the docker VM
- Configure the virtual host in the TSD RabbitMQ broker 


## Install micro-service NFEGA software 

