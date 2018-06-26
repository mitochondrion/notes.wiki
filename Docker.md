# Docker
## Containers
List all containers:
```bash
docker ps -a
```

List running containers by name or id:
```bash
docker ps --format "{{.Names}}" # name
docker ps -q # id
```

Delete:
```bash
docker rm [CONTAINER NAME/ID]
```

## Images
List:
```bash
docker images
```

Inspect:
```bash
docker inspect [IMAGE NAME]
```

History:
```

Build, skip cache, with name and tag:
```bash
docker build --no-cache -t [NAME]:[TAG] [PATH TO DOCKERFILE]
```

## Run image
Backgrounded with mapped port (necessary for OSX)
```bash
docker run -d -p [HOST PORT]:[CONTAINER PORT] [IMAGE NAME]
```