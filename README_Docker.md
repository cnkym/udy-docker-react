# Dockerfile for development
## Create Dockerfile.dev and build its image
```docker
sudo docker build -f ./Dockerfile.dev -t user/frontend:latest
```

## Run docker image w/o port assignment
* OK : http://172.17.0.2:3000
* NG : http://localhost:3000
```docker
sudo docker run user/frontend:latest
```

## Run docker image with port assignment
* OK : http://172.17.0.2:3000 (from this client PC)
* OK : http://localhost:3000 (from this client PC)
* OK : http://192.168.11.240:3000 (from another machine in the same LAN)
```docker
sudo docker run -p 3000:3000 user/frontend:latest
```
