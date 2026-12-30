# SymBot on Docker Swarm with a MongoDB Replica Set

The `docker-swarm` branch runs SymBot across a Docker Swarm cluster, self-hosted or in the cloud, with its database as a MongoDB replica set. The [**MongoDB ReplicaSet Manager**](https://github.com/BitWise-0x/MongoDB-ReplicaSet-Manager) (`dbcontroller`) deploys, monitors and reconfigures that replica set as the swarm changes.

## Features

| Feature | What it does |
| --- | --- |
| Stack recipe | [`docker-compose-stack.yml`](/docker/docker-compose-stack.yml) deploys MongoDB, the `dbcontroller`, SymBot and Mongo Express in one stack, configured from [`mongo-rs.env`](/docker/mongo-rs.env) |
| Node-aware start-up | the controller counts the MongoDB global service's tasks, leaving out nodes that are down or unavailable, and waits for them before configuring the set |
| Primary tracking | designates and tracks the replica set primary on new deployments and redeployments |
| Dynamic reconfiguration | detects an existing replica set and updates its members as MongoDB task IPs change |
| Resilience | when the primary is lost, waits for an election or forces a reconfiguration of an inconsistent set |
| User setup | creates the MongoDB root account, the `symbot` database user and the `symbot` database |
| Continuous monitoring | follows swarm topology changes, MongoDB tasks added or removed, and IP changes |
| Scaling | the replica set grows and shrinks with the nodes in the swarm |
| Logging | detailed controller logs for status and troubleshooting |

## Architecture

```mermaid
flowchart LR
  subgraph swarm [Docker Swarm]
    subgraph backend ["${STACK_NAME}_backend (encrypted overlay)"]
      web[web<br/>SymBot :3000]
      db[(database<br/>mongo, global<br/>replica set rs)]
      ctrl[dbcontroller<br/>1 replica on a manager]
      mx[mongo-express :8081]
    end
  end
  web --> db
  mx --> db
  ctrl -->|initiate, reconfigure| db
  ctrl -.->|docker.sock| swarm
  user([Browser]) -->|:3000| web
  user -->|:3010| mx
```

| Service | Image | Placement | Published port |
| --- | --- | --- | --- |
| `database` | `mongo:${MONGO_VERSION}` | global, one task per node | none (27017 internal) |
| `dbcontroller` | [`jackietreehorn/mongo-replica-ctrl:latest`](https://hub.docker.com/r/jackietreehorn/mongo-replica-ctrl) | one replica on a manager | none |
| `web` | [`jackietreehorn/symbot:noconfig`](https://hub.docker.com/r/jackietreehorn/symbot) | one replica | 3000 |
| `mongo-express` | `mongo-express:latest` | one replica | 3010 |

## Requirements

| Component | Version |
| --- | --- |
| MongoDB | 7.0 or 8.0; the recipe uses `7.0.6` |
| Docker | Engine with Swarm mode |
| Operating system | Linux |
| `mongo-replica-ctrl` image | `linux/amd64`, `linux/arm/v7`, `linux/arm64` |
| Swarm | one or more nodes; more than one manager lets the controller restart on another node |

## Usage

```sh
git clone https://github.com/BitWise-0x/SymBot.git
cd SymBot/docker
./deploy.sh
```

1. Set the variables in [`mongo-rs.env`](/docker/mongo-rs.env) (see below). Most setups change only `STACK_NAME`.
2. Choose the SymBot image. The stack runs the pre-built `jackietreehorn/symbot:noconfig`, SymBot 7.6 with no API keys, the default database settings and the default login password `admin`. Change the password on the Configuration page before port 3000 is reachable from other networks. To build an image with your own configuration:
   - edit [`/config`](/config), which is copied into the image at build time
   - run [`/docker/build.sh`](/docker/build.sh), which builds `${STACK_NAME}:latest` on the local node; a swarm with several nodes needs the image in a registry
   - set that image on the `web` service in [`docker-compose-stack.yml`](/docker/docker-compose-stack.yml)
3. In your own image, `mongo_db_url` in [`/config/app.json`](/config/app.json) must match `mongo-rs.env`. A replica set needs `?replicaSet=<name>` in the connection string, and SymBot reads it from `app.json` only, not from environment variables. With the default values:

   ```
   "mongo_db_url": "mongodb://symbot:symbot123@database/symbot?replicaSet=rs"
   ```

4. Run [`/docker/deploy.sh`](/docker/deploy.sh). It loads `mongo-rs.env`, creates the encrypted `_backend` overlay, generates the replica set keyfile as the swarm secret `mongo-keyfile`, and deploys the stack.
5. Follow the `dbcontroller` logs until a primary is elected (see Troubleshooting).
6. Remove with [`/docker/remove.sh`](/docker/remove.sh), which removes the stack and `mongo-keyfile`. The `_backend` overlay and the MongoDB volumes are external and stay in place, keeping the subnet and data across redeployments.

## Environment variables

Defined in [`mongo-rs.env`](/docker/mongo-rs.env):

| Variable | Default |
| --- | --- |
| `STACK_NAME` | `symbot` |
| `MONGO_VERSION` | `7.0.6` |
| `REPLICASET_NAME` | `rs` |
| `BACKEND_NETWORK_NAME` | `${STACK_NAME}_backend` |
| `MONGO_SERVICE_URI` | `${STACK_NAME}_database` |
| `MONGO_ROOT_USERNAME` | `root` |
| `MONGO_ROOT_PASSWORD` | `symbotmongodb123` |
| `INITDB_DATABASE` | `symbot` |
| `INITDB_USER` | `symbot` |
| `INITDB_PASSWORD` | `symbot123` |

## How the controller works

```mermaid
flowchart TD
  start([dbcontroller starts]) --> count[Count expected MongoDB tasks<br/>skip down or unavailable nodes]
  count --> wait[Wait for every task to be running]
  wait --> inspect{Existing replica set<br/>on any member?}
  inspect -->|no| init[rs.initiate with all task IPs<br/>create root and symbot users]
  inspect -->|yes| primary[Find the primary<br/>reconfigure members to current IPs]
  init --> watch
  primary --> watch[Watch swarm tasks and IPs]
  watch -->|change| inspect
```

The stack pulls `jackietreehorn/mongo-replica-ctrl:latest` from Docker Hub. [`/dbcontroller`](/dbcontroller) holds a copy of the manager's 1.03 source and a `build.sh` for a local image; `latest` is 1.04 and the current source is the [MongoDB ReplicaSet Manager](https://github.com/BitWise-0x/MongoDB-ReplicaSet-Manager) repository.

## Troubleshooting

| Area | Detail |
| --- | --- |
| Logs | `docker service logs <stack>_dbcontroller --follow`; `DEBUG: 1` on the `dbcontroller` service in the compose file adds detail |
| Environment | every variable in [`mongo-rs.env`](/docker/mongo-rs.env) must be set |
| Single controller | the `dbcontroller` runs as one replica on a manager node with an on-failure restart policy; more than one instance makes conflicting changes |
| MongoDB port | 27017 is internal to the stack; publishing or changing it breaks replica set management |
| Firewalls and SELinux | SELinux blocks MongoDB unless configured for it (`sestatus`); host firewalls (`firewalld`, `ufw`) must allow the swarm and MongoDB traffic |
| Networking | Docker assigns the `_backend` subnet; [`deploy.sh`](/docker/deploy.sh) carries a commented line that pins one (`--subnet`, `--gateway`) for networks that overlap. Keeping the overlay between redeployments keeps the subnet the replica set was configured with |
| Persistent data | the `database` service is global, one task per node, each with its own external volume. On `web` only the logs have a volume; configuration changed in the UI, uploads and backups are lost when the container is replaced |
| Health checks | [`mongo-healthcheck`](/docker/mongo-healthcheck), passed as a Docker config, checks that MongoDB answers; replica set health is the controller's job |
| Start-up time | dependent services (SymBot, Mongo Express) restart until the replica set has a primary; a first deployment takes longest |

Example controller log:

```
INFO:__main__:Expected number of mongodb nodes: {6} | Remaining to start: {0}
INFO:__main__:Mongo service nodes are up and running!
INFO:__main__:Mongo tasks ips: ['10.0.26.48', '10.0.26.52', '10.0.26.51', '10.0.26.49', '10.0.26.7', '10.0.26.4']
INFO:__main__:Pre-existing replicaSet configuration found in node 10.0.26.48: {...}
INFO:__main__:--> Mongo ReplicaSet Primary is: 10.0.26.48 <--
```

### Replica set check

[`/dbcontroller/docker-mongodb_config-check.sh`](/dbcontroller/docker-mongodb_config-check.sh) runs on any swarm node, finds a MongoDB task and prints `rs.status()` and `rs.config()`. The member whose `stateStr` is `PRIMARY` matches the primary in the controller log.

```
./docker-mongodb_config-check.sh
```

```
members: [
    { _id: 1, name: '10.0.26.51:27017', health: 1, stateStr: 'SECONDARY', syncSourceHost: '10.0.26.52:27017', ... },
    { _id: 2, name: '10.0.26.48:27017', health: 1, stateStr: 'PRIMARY', ... },
    ...
]
```

## Contact
- GitHub: [github.com/BitWise-0x](https://github.com/BitWise-0x)
- Docker Hub: [hub.docker.com/u/jackietreehorn](https://hub.docker.com/u/jackietreehorn)
