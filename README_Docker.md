# Dockerfile for development
## Create Dockerfile.dev and build its image
```bash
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
```bash
sudo docker run -p 3000:3000 user/frontend:latest
```

## Update source code in client PC
* Method 1 : We have to rebuild docker image to take effect.
```docker
sudo docker run -p 3000:3000 user/frontend:latest
```

* Method 2 : We set docker volume dependencies
    - we make two volumes below when run the docker image:
    1. "-v /app/node_modules" means refer to docker internal folder.
    2. "-v $(pwd):/app" means refer to client PC's folder.
        so if client folder file changed, docker will detected and refer to the changed file.
```bash
sudo docker run -p 3000:3000 -v /app/node_modules -v $(pwd):/app user/frontend:latest
```

* Method 3 : Use docker compose
```yml
version: '3'
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - /app/node_modules
      - .:/app
```
```bash
sudo docker compose up
```
If we changed source code, the docker web display will also be changed.
