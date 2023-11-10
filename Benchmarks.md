> :warning: **Warning**  
> BFT-only benchmarks are not working with the latest version of Kabis. A list of TopicPartition must be passed to the
> KabisServiceProxy, but since BTF is alone no TopicPartition info is available.

If you want to modify the benchmarks, apply your modifications and rebuild the _jar_ files utilizing the _gradle_
scripts. Then, push your newly built jars
to the DockerHub via the `build_and_push_all_images.sh` script found inside the `/docker` folder.

**BE AWARE:** Before running the `build_and_push_all_images.sh`, you need to be logged into docker. If you are not
logged in, please tipe

```shell 
docker login
```
in the terminal.


> ⚠️ **Warning**  
> BFT-only benchmarks are not working with the latest version. A list of TopicPartition must be passed to the
> KabisServiceProxy,
> but since BTF is alone no TopicPartition info is available.

Now, run the `env_generator.sh` script found inside the `/docker/runner/envs` folder and you are ready to go! 🚀

# Distributed Benchmarks
In order to run the benchmarks in a distributed environment, [docker swarm](https://docs.docker.com/engine/swarm/) is used.  
As of April 2023, docker swarm is supported only on Linux.

## Swarm setup
On the leader machine, init the swarm using:
```shell
docker swarm init --advertise-addr=<IP-ADDRESS-OF-MANAGER>
```
If the host only has one network interface, the `--advertise-addr` flag is optional.  
The command to connect to the swarm will be printed after the execution.

On the other machine, connect to the swarm:
```shell
docker swarm join --token <TOKEN> \
  --advertise-addr <IP-ADDRESS-OF-WORKER-1> \
  <IP-ADDRESS-OF-MANAGER>:2377
```

## Create the networks
The benchmarks will use 2 networks, one for the **storage** channel and the other for the **validation** channel.   
**On the leader node**:
- Create the `bft_benchmarks` network: 
```shell
docker network create -d overlay --attachable bft_benchmarks
```
- Create the `kafka_benchmarks` network:
```shell
docker network create -d overlay --attachable kafka_benchmarks
```

## Run the benchmarks
Start the **senders** compose on a node and the **receivers** compose on the other.

Example:
```shell
 docker compose --file "kabis-compose-receivers.yaml" --env-file "../../envs/kabis/0-0.env" up --force-recreate --abort-on-container-exit
```
Alternatively, you can use the `pull-and-run.sh` script:
```shell
 ./pull-and-run.sh "[COMPOSE_TO_RUN].yaml" "envs/[ENV_TO_RUN].env"
```

# Local Benchmarks

To run the benchmarks locally, simply run the docker compose of your choosing found in `docker/benchmarks/runner, with the environment you want to run. 

Example:
```shell
 docker compose --file "kabis-compose.yaml" --env-file "envs/kabis/0-0.env" up --force-recreate --abort-on-container-exit
```