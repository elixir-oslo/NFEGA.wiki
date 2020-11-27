# Current procedure for fetching and importing docker images

All the required micro-services for the TSD docker VM is automatically built by the GitHub-DockerHub CI/CD framework and made available in the publicly available global DockerHub (https://hub.docker.com). Since TSD does not allow direct internet access, and thus a "docker pull" command is not allowed, we need to import them manually into TSD follwing these steps:

1. Pull images to a system outside TSD.
2. On this local system, do a docker export of the fetched images into a set of tgz files. 
3. Upload the tgz files using the regular TSD import mechanisms (data.tsd.usit.no or any of the api-clients)
4. The tgz files are then available on the inside in the /tsd/pxx/data/durable/file-api folder
5. From a commandline in the docker-vm, run the necessary "docker import" commands to load the images into the docker installation.

## The actual micro service docker images to load

- Ingestion/Data-In pipeline microservice (current prod) - [Python version ](https://hub.docker.com/repository/docker/neicnordic/sda-pipeline) 
- Ingestion/Data-In pipeline microservice (future prod) - [GO version](https://hub.docker.com/repository/docker/neicnordic/sda-pipeline)
- Data-Out-API - [Java service](https://hub.docker.com/repository/docker/neicnordic/sda-doa)


# Possible future procedure for directly importing docker images

In the future we could aim to use UiO's locally hosted DockerHub instance instead of the global one. This is planned to be trusted by TSD, so that we can then load the images directly from that Hub instead, and avoid the manual export/import/load cycle above.