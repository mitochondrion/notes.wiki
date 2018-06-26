## Images
Build image from Dockerfile, skip cache, with name and tag:
```bash
docker build --no-cache -t [NAME]:[TAG] [PATH TO DOCKERFILE]
```

Pull image from Docker Hub:
```bash
docker pull [REMOTE IMAGE NAME]
```

List all local images:
```bash
docker images
```

Inspect:
```bash
docker inspect [IMAGE NAME|ID]
```

History:
```bash
docker history [IMAGE NAME|ID]
```

Delete:
```bash
docker rmi [IMAGE NAME|ID]
```

## Containers
Create container from image and start it backgrounded with mapped port (necessary for OSX) and mounted directory:
```bash
docker run -d -p [HOST PORT]:[CONTAINER PORT] --mount type=bind,source=[HOST DIR PATH],target=[CONTAINER DIR PATH] [IMAGE NAME|ID]
```

List containers:
```bash
docker ps -a # all containers
docker ps --format "{{.Names}}" # running containers by name
docker ps -q # running containers by id
```

Bash shell for a running container:
```bash
docker exec -it [CONTAINER NAME|ID] bash
```

Start/stop container:
```bash
docker start [CONTAINER NAME|ID]
docker stop [CONTAINER NAME|ID]
```

List running containers by name or id:
```bash
docker ps --format "{{.Names}}" # name
docker ps -q # id
```

Delete:
```bash
docker rm [CONTAINER NAME|ID]
```