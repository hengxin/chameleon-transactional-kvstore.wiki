## Deploy `chameleon` in dockers on a local host

1. Package the `chameleon` into runnable `.jar` files.
  - 
  - put them under the same directory `$JAR_DIR`, for example, `~/eclipse-mars-projects/chameleon-docker/`

2. Create a network for docker (cf. [bridge-network](https://docs.docker.com/engine/userguide/networking/dockernetworks/#a-bridge-network)).


3. Start a `master` container for the master.
  - Run a container for [oracle-jdk](https://hub.docker.com/r/airdock/oracle-jdk/) and mount the `$JAR_DIR` directory to it: `docker run -it --name master -v ~/eclipse-mars-projects/chameleon-docker:/var/lib/java airdock/oracle-jdk:1.8`.  (*Note:* to open a shell, )
  - Start the container `master`: `docker start -i master`

4. Start a collection of `slave#id` containers for the slaves.

5. Start a `client` container to for a client.
  - `docker run --name client --link master:cassandra -d app-that-uses-cassandra`

## Deploy the dockers in Amazon