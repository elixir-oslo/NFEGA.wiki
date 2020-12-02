`docker-template.yml` template file should be turned into `docker-stack.yml` file by removing all redundant for this setup microservices, filling in all the required env-vars, and injecting all the required secrets. 

In the proxy context, we need only one secret, which is the server's SSL certificate (`server.p12`, see the corresponding page):
```
sudo docker secret create server.p12 /etc/letsencrypt/live/ega.elixir.no/server.p12
```