Source : https://hub.docker.com/

See containers that are running:
docker ps -a


Pull from docker or local (If not available in local then it will pull)
docker run ubuntu


detached-running contineously
docker run -it -d ubuntu

start and use docker container
docker exec -it <container_id> bash