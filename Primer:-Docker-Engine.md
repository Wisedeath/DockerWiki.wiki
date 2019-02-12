# Container and Image Manipulation
## Image Declaration
A **Docker Image** is defined by a **Dockerfile**, a text file without an extension containing specific syntax to instruct the Docker daemon on how to build the image. A Dockerfile is similar to a _Makefile_ because both describe a set of instructions required to construct an application. Each Docker Image must derive from a **platform image**, which is often just the bare-bones version of an operating system. Platform images can be found on the official repository for Docker images, the Docker Hub. After defining a platform image, the user can utilize an array of instructions in the Dockerfile to set up the software environment as they would like. Each command within the Dockerfile creates a new image layer on top of the platform image, so, **commands such as** `RUN` **should be grouped together when possible.** The user **must include at least one CMD statement in the Dockerfile to designate the PID 1 process of the container.**  

***

## Sample Dockerfile
A Simple Dockerfile which installs a JDK and Tomcat on top of the latest version of the CentOS Docker image. The image executes a sleep command as its PID 1 process when run as a container. https://github.ncsu.edu/nlwrenn/DockerWiki/blob/master/sampleFiles/Dockerfile_Sample

_Defines Platform Image_

    FROM centos:latest

_Declares Information about the Dockerfile_

    LABEL MAINTAINER=Nicholas_Wrenn_(nlwrenn@ncsu.edu)

_Installs the JDK and Tomcat_

    RUN yum -y install java-1.8.0-openjdk; \
    yum -y install wget; \
    wget http://www.gtlib.gatech.edu/pub/apache/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz \
    tar -xvf apache-tomcat-8.5.14.tar.gz; \
    rm apache-tomcat*.tar.gz

_Specifies the PID 1 Process to be a Sleep command_

    CMD ["sleep", "300"]

***

## Image Construction
After the Dockerfile has been created or updated, the image should be built using the `docker image build` command. A typical build command specifies a tag name for the image and the directory location of the Dockerfile,  like so: `docker image build -t {projectname/componentname} {dockerfileLocation}`. It should be noted that a Docker Image's tag name can only consist of lowercase letters. When the user must rebuild the container due to an updated Dockerfile, Docker uses **cached image layers** to reduce build time.

## Container Construction
Once the Docker Image for an application has been built, the image can be started in a **Docker Container** by utilizing the `docker container run` command. The `run` command deploys the Docker Image to a newly created Docker Container, running the PID 1 process, and adds the container to the default **Docker Network**. It should be noted that **unique containers are able to share the same image or specific image layers without consequence**. In addition, the run command delegates a unique IP to the Docker Container dependent on the IPs of existing containers. The following is an example Docker run command which starts a Docker container in the background and forwards requests made to its host at 8080 to the Docker container’s port 8080: `docker container run -d -p 127.0.0.1:8080:8080 –name={containerName} {projectname/componentname}`. The user can enter a bash shell for the container by utilizing the command `docker exec -it containerName bash` after the container has been started. 


# Container and Image Administration
## Cleaning up
Docker Containers should be cleaned up after they are done being used by employing the `docker container rm` command. Docker containers retain their state even when stopped, so the container must be removed and run again to revert to its original state. Unused images should also be removed by using the `docker image rm command`. **All dependent containers must be removed before an image can be removed.** Additionally, the user can also utilize the `docker container prune` and `docker image prune` commands in succession to clean up **ALL** containers and images. If the user neglects to clean up their images and containers, they will encounter problems with the Devicemapper storage driver. 

## Logging
The logs for a container can be accessed by utilizing the `docker logs containerName` command. Additionally, the logs for the Docker daemon can be accessed on a machine running Red Hat Enterprise in the _/var/log/messages/_ directory.

# Data Management
## Data Volumes
**Data Volumes** can be defined for a Docker image within the Dockerfile or as an option for the `docker run` command. The information kept by the data volume is stored in the directory _/var/lib/docker/volumes/_ regardless of the configuration mode of Devicemapper. There are two types of data volumes used by Docker, **named volumes** and **anonymous volumes**. A named volume is created by using the "docker volume" commands provided by the API. An anonymous volume is generated when the "VOLUME" Dockerfile keyword is used and when a path is provided as the source for a volume in a `docker run` command. A new anonymous volume is created each time a container is started, so, a user should use a named volume when working with stateful data.

## Copy-on-Write
When Docker Containers must write to a file on the host machine, it employs a technique called **copy-on-write** in order to prevent affecting other running containers. Copy-on-write makes a copy of the file which must be written to in the data layer of the container. This copy is used to make the changes necessary so that other containers may access the same file on the host without fear of its contents being different.

# Multiple Processes – Supervisord as PID 1
Docker images should typically be constructed to run only a specific component of an application; however, if the user would like to house two different services within one container, they can use a software tool named Supervisord to start and manage these processes. The user must first install Supervisord using easy install and then proceed to create the directories /var/log/supervisor/ and /etc/supervisor/. The user will then define a file, named “supervisord.conf”, which lays out how each service is started and how Supervisord will manage the services. More information regarding the syntax of the supervisord.conf file can be found on the tool’s website, http://supervisord.org/. The user should then copy the supervisord.conf file to the /etc/supervisor/ directory and run the command “supervisord” as their PID 1 process.

## Sample supervisord.conf
A simple supervisord.conf file which defines two services within a program, a Tomcat instance and a MySQL database. If the container's PID 1 process is declared to be the "supervisord" command, both the Tomcat instance and MySQL database will be started when the container is run.

    [supervisord]
    nodaemon=true

    [program:tomcatComponent]
    user=tomcat
    group=tomcat
    command=/opt/tomcat/bin/catalina.sh run
    autorestart=true

    [program:{componentName}]
    user=mysql
    command=mysqld_safe
    autorestart=true

# JVM Heap Size in Containers ( * )
When running a Java Application in a container, one must carefully assign the **{MaxHeapSize}** of the JVM to avoid it crashing inside your container from running out of memory. This can be accomplished by including an environment variable, namely **$JAVA_OPTIONS**, in the Dockerfile command which starts your Java application. This environment variable should then be assigned when running your image as a container to dictate the **{MaxHeapSize}**. Here is an example of a container being run with a **{MaxHeapSize}** of 300MB: `docker run [options] JAVA_OPTIONS='-Xmx300m' {componentName/imageName}`. Without specifying this option, the JVM is unaware it is running in a container and attempts to allocate more memory than the container has access to, causing the application's process to terminate.

# References
( * ) - https://developers.redhat.com/blog/2017/03/14/java-inside-docker/