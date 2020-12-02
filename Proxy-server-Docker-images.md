Proxy server needs two Docker images: 
- `uiobmi/localega-tsd-proxy:latest`
- `uiobmi/mq-interceptor:latest`

Unlike TSD Docker VM (which doesn't have Internet connectivity), here we can pull them directly from Docker Hub:
- `docker pull uiobmi/localega-tsd-proxy:latest`
- `docker pull uiobmi/mq-interceptor:latest`