
# MongoDB ReplicaSet Manager for Docker Swarm

Reference copy of the [MongoDB ReplicaSet Manager](https://github.com/JackieTreeh0rn/MongoDB-ReplicaSet-Manager) source used by this branch's stack. The current source and its [README](https://github.com/JackieTreeh0rn/MongoDB-ReplicaSet-Manager/blob/main/README.md) are in that repository.

| Item | Detail |
| --- | --- |
| Image | [docker-compose-stack.yml](../docker/docker-compose-stack.yml) pulls `jackietreehorn/mongo-replica-ctrl:latest` from Docker Hub |
| Local build | `./build.sh` builds `mongo-replica-ctrl:latest` from this folder |
| Replica set check | `./docker-mongodb_config-check.sh` prints `rs.status()` and `rs.config()` from a node in the swarm |

Building from the current source:

```sh
git clone https://github.com/JackieTreeh0rn/MongoDB-ReplicaSet-Manager
cd MongoDB-ReplicaSet-Manager
./build.sh
```
