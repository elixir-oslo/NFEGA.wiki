Proxy server needs two Docker images: 
- https://hub.docker.com/repository/docker/uiobmi/localega-tsd-proxy (built from https://github.com/uio-bmi/LocalEGA-TSD-proxy)
- https://hub.docker.com/repository/docker/uiobmi/mq-interceptor (built from https://github.com/uio-bmi/mq-interceptor)

Unlike TSD Docker VM (which doesn't have Internet connectivity), here we can pull them directly from Docker Hub:
- `docker pull uiobmi/localega-tsd-proxy:latest`
- `docker pull uiobmi/mq-interceptor:latest`
