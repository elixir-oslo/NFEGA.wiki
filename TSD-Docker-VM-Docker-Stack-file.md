`docker-template.yml` template file should be turned into `docker-stack.yml` file by removing all redundant for this setup microservices, filling in all the required env-vars, injecting all the required secrets and file-system volumes. 

In the TSD Docker VM context, we would need the following secrets:
- `ega.sec.pem` - private master key to decrypt the data
- `ega.sec.pass` - file with a passphrase for the key above
- `client.pem` - client SSL certificate to connect to the TSD database
- `jwt.pub.pem` - public RSA key to validate JWT tokens
- 

Docker secrets are created with the `docker secret create` command, for example:
```
sudo docker secret create ega.sec.pem ega-configuration/ega.sec.pem
```

The complete `docker-stack.yml` file on a TSD docker VM should look like this:
```
```

Everything after `=` in the `environment` sections should be filled with corresponding environment values. 