# Welcome to the FEGA Norway team wiki 

(Formerly a more deployment docs focussed wiki only, that content is still here :))

This wiki is meant to be the central hub for the team, to find pointers for resources and docuementation from here. That does not mean that all docs should be wiki pages, they will created by many sources in different systems, but the FEGA Norway team should make this "the go to place" to find an overview and how to dig more into details, either here or in other locations. 

### Overview intro docs
* [[ An overview description of what is needed to deploy from scratch | Storyline for doing a deployment from scratch ]]

Some keywords on topics that should be covered:

### Architecture overview
* Naming conventions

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

### Relevant external documentation links
* CRG’s documentation page: https://localega.readthedocs.io/en/latest/
* NeIC documentation page: https://neic-sda.readthedocs.io/en/latest/
* Crypt4GH specification: http://samtools.github.io/hts-specs/crypt4gh.pdf
* Video on Norwegian microservices: https://vimeo.com/487279078


### List of code repositories
* https://github.com/elixir-oslo/crypt4gh (GO version, admins: Ahmed, Kjell, Stefan, Johan)
* https://github.com/elixir-oslo/lega-commander (GO version, No access! )
* https://github.com/elixir-oslo/clearinghouse (Java, admins [Ahemd , Kjell], maintainers [Stefan, Johan]
* https://github.com/elixir-oslo/lega-utils contains utils.py script used in Manual Data-Out, most recent version is inside p969, latest changes must be updated to github.
* https://github.com/uio-bmi/crypt4gh (Java, Kjell maintainer)
* https://github.com/uio-bmi/TSD-File-API-client (Java, localega team maintainer [Kjell, Ahmed, Fabian, Milen])
* https://github.com/uio-bmi/TSD-File-API-stub (Java , localega team maintainer [Kjell, Ahmed, Fabian, Milen])
* https://github.com/uio-bmi/LocalEGA-TSD-proxy (Java , localega team admin [Kjell, Ahmed, Fabian, Milen], write access Arash)
* https://github.com/uio-bmi/NFEGA-webpages (Mostly wiki , localega team maintainer [Kjell, Ahmed, Fabian, Milen])
* https://github.com/uio-bmi/mq-interceptor (GO, localega team maintainer [Kjell, Ahmed, Fabian, Milen])
* https://github.com/uio-bmi/localega-broker (RMQ config/Shell , localega team maintainer [Kjell, Ahmed, Fabian, Milen]) 
* https://github.com/neicnordic/LocalEGA-deploy-swarm/ (Java, sda-dev-collab team admin [Kjell, Arash, Ahmed, Fabian] )
* https://github.com/neicnordic/sda-pipeline (GO, sda-dev-collab team admin [Kjell, Arash, Ahmed, Fabian])
* https://github.com/neicnordic/sda-doa ( Java, sda-dev-collab team admin [Kjell, Arash, Ahmed, Fabian] )
* https://github.com/neicnordic/sda-db (postgres/entrypoint.sh/configs, sda-dev-collab team admin [Kjell, Arash, Ahmed, Fabian])
