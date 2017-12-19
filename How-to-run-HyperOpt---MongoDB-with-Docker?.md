```bash
docker run -d --name=mongo-${prefix}  mongo:3
docker run -d --name=redis-${prefix} --net=container:mongo-${prefix} redis:3
```
Credit @shusso