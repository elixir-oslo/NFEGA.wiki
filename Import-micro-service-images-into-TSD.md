# Current procedure for fetching and importing docker images

All the required micro-services for the TSD docker VM is automatically built by the GitHub CI/CD framework and made available in DockerHub. Since TSD do not allow direct internet access, and thus a "docker pull" command is not allowed, we need to import them manually into TSD follwing these steps:

1. Pull images to a system outside TSD
2. Do a en docker export of the fetched image into a tgz file.
3. Upload the tgz files using the regular TSD import mechanisms (data.tsd.usit.no or any of the api-clients)
4. The tgz files are the available on the inside in the /tsd/pxx/data/durable/file-api folder
5. From a commandline in the docker-vm, run the necessary "docker import" commands to load the images into the docker installation.






# Possible future procedure for directly importing docker images