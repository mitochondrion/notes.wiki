# Docker
## List locally running containers
By id:
```bash
docker ps -q
```
By name:
```bash
docker ps --format "{{.Names}}"
```