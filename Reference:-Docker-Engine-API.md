## Management Commands
+ `docker info` | **Displays system-wide information**

+ `docker exec [options] {containerTag} command {arg..}` | **Run a command in a running container**
    + Options
        + -d | **Run the command in the background**
        + -i | **Keep STDIN open even if not attached**
        + -t | **Allocate a pseudo-TTY (text-only console)**
    + **USEFUL:** `docker exec -it {containerTag} bash`

+ `docker stats [options] {containerTag}` | **Displays real-time resource usage**
    + Options
        + -a | **Shows all containers**

+ `docker top [options] {containerTag}` | **Displays the running processes of a container**

## Image Commands
+ `docker image build [options] {DockerfileLocation}` | **Builds the specified Dockerfile**
    + Options
        + -t project/component | **Assign a tag to the built image**

+ `docker image ls [options]` | **Lists current layered images**
    + Options
        + -a | **Shows all image layers**
        + -s | **Show total file sizes**

+ `docker image rm [options] {imageName}` | **Removes the specified image**
    + Options
        + -f | **Forces removal of image**

+ `docker image prune [options] {imageName}` | **Removes all dangling images**
    + Options
        + -a | **Get rid of all unused images**
        + -f | **Forces removal of the images**

## Container Commands
+ `docker container run [options] {containerTag}` | **Start a container**
    + Options
        + -v hostLocation:containerLocation | **Provides an Anonymous Volume**
        + -v nameOfVolume:containerLocation | **Provides a Named Volume**
        + -d | **Runs the container in detached mode**
        + -p hostName:hostPort:containerPort | **Forwards the port from a host to container** 
        + --name=containerName | **Assigns the specified name to the container**

+ `docker container start {containerTag}` | **Starts a stopped, previously run container**

+ `docker container stop {containerTag}` | **Stops a running container**

+ `docker container restart {containerTag}` | **Restarts a container**

+ `docker container ls [options]` | **List currently running Containers**
    + Options
        + -a | **Shows non-running containers as well**
        + -s | **Show total file sizes**

+ `docker container inspect {containerTag}` | **Reports details about the container**

+ `docker container logs [options] {containerTag}` | **Displays the logging information for the container**
    + Options
        + -d | **Show extra details provided to logs**
        + -t | **Show timestamps**
    + **Note:** This command can only be used when the _json-file_ OR _journald _logging drivers are being used

+ `docker container exec [options] {containerTag} {command}` | **Removes the specified image**
    + Options
        + -d | **Runs the command in detached mode**

+ `docker container rm [options] {containerTag}` | **Removes the specified container**
    + Options
        + -f | **Forces removal of container (SIGKILL)**

+ `docker container prune [options] {containerTag}` | **Deletes all stopped containers**
    + Options
        + -f | **Forces removal of containers (SIGKILL)**

## Volume Commands
+ `docker volume create {volumeName}` | **Creates a named volume**

+ `docker volume inspect {volumeName}` | **Display detailed information on a volume**

+ `docker volume ls` | **List Volumes**

+ `docker volume rm [options] {volumeName}` | **Removes the specified volumes**
    + Options
        + -f | **Forces removal of the volume**

+ `docker volume prune [options]` | **Removed all unused volumes**
    + Options
        + -f | **Forces removal of volumes**