# Single Component Dockerized Application
1. Accumulate list of necessary dependencies
1. Create a Dockerfile ( **Page: [Dockerfile Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Dockerfile-Reference)** )
1. Edit the Dockerfile to setup the software environment ( **Page: [Dockerfile Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Dockerfile-Reference)** )
1. Configure necessary storage components ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )
     * **Ex.** Named Volume for Persistent Data ( **See: Data Volumes - [Docker Engine Use](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-Use)** )
1. Build a Docker Image from the Dockerfile ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )
1. Run a Docker Container for the created image ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )

# What is a Dockerfile?
A **Docker Image** is defined by a **Dockerfile**, a text file without an extension containing specific syntax to instruct the Docker daemon on how to build the image. A Dockerfile is similar to a _Makefile_ because both describe a set of instructions required to construct an application. Each Docker Image must derive from a **platform image**, which is often just the bare-bones version of an operating system. Platform images can be found on the official repository for Docker images, the [Docker Hub](https://hub.docker.com/). After defining a platform image, the user can utilize an array of instructions in the Dockerfile to set up the software environment as they would like. Each command within the Dockerfile creates a new image layer on top of the platform image, so, **commands such as** `RUN` **should be grouped together when possible.** In addition, instructions which will never change should be placed at the top of the Dockerfile to take advantage of the reuse of image layers. The user **must include at least one CMD statement in the Dockerfile to designate the PID 1 process of the container.**  

# Some Dockerfile Instructions
### FROM
Sets the _Platform Image_ (Base Image) of the Container. A valid Dockerfile must have FROM as its first instruction. Additional official platform images can be found on the [Docker Hub](https://hub.docker.com/).

     FROM centos:latest

### RUN
Creates a new layer on top of the current image containing the outcome of the RUN command. **One should group their commands under a single RUN command to save space.**

_Shell Form (Defaults to /bin/sh -c)_

     RUN yum -y install python-setuptools

_Exec Form_

     RUN ["mkdir", "/var/docker/"]

### CMD
Specifies the command to be executed (PID 1) when running the image. Only one CMD instruction can be in a Dockerfile. If more than one CMD instruction is present, only the last one will take effect.

_Exec Form_

     CMD ["/opt/tomcat/bin/catalina.sh", "run"]

_Shell Form_

     CMD /opt/tomcat/bin/catalina.sh run

### COPY
Copies new files or directories from a provided location and adds them to the file system of the container at the designated path. Multiple `{src}` resources can be specified, but, their paths must be relative to the location of the Dockerfile.

     COPY hello-world.war /var/docker/data/hello-world.war

_For paths requiring whitespace..._

     COPY ["hello-world.war", "/var/docker files/data/hello-world.war"]

# Hello World - Dockerfile
To show how to setup a simple single component application in Docker, this wiki will dockerize a Hello World Java application. The application is available to download here: hello-world.war. The application requires JDK 1.8 and Tomcat v8.5.14.

First, I will need to create a Dockerfile in a isolated location.

    mkdir ~/helloWorld
    mkdir ~/helloWorld/HelloWorld_Image
    cd ~/helloWorld/HelloWorld_Image
    touch Dockerfile

Now, I will proceed to edit the Dockerfile using my favorite text editor, VI.

    vi Dockerfile

I decide to build my Docker Image using the latest version of CentOS as my **platform image**, this will indicate be the operating system syntax to conform to. I add a label to sign the Dockerfile as well.

    FROM centos:latest

    LABEL MAINTAINER=Nicholas_Wrenn__(nlwrenn@ncsu.edu)

I just need to install Java and Tomcat to deploy my Hello World Java application. 

    # Install JDK and Tomcat
    RUN yum -y install java-1.8.0-openjdk; \
    yum -y install wget; \
    yum clean all;
    wget http://www.gtlib.gatech.edu/pub/apache/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz; \
    tar -xvf apache-tomcat-8.5.14.tar.gz; \
    rm apache-tomcat*.tar.gz

    # Setup Tomcat user
    RUN groupadd tomcat; \
    useradd -M -s /bin/false -g tomcat -d /opt/tomcat tomcat; \
    cd /opt/tomcat; \
    chgrp -R tomcat conf; \
    chmod g+rwx conf;
    chmod g+r conf/*

I need to include the compiled Java WAR file to deploy my application with Tomcat. I decided to add my files AFTER my resolving my dependencies because I know that I am more likely to change the WAR file than the library versions. Additionally, I give the tomcat user ownership of the tomcat folder after adding my application.

    # Setup data directories
    RUN mkdir /var/docker/; \
    mkdir /var/docker/data

    # Add my compiled server
    COPY hello-world.war /opt/tomcat/webapps/hello-world.war

    # Reapply a Tomcat permission
    RUN chown -R tomcat:tomcat /opt/tomcat

I change the current user running commands to tomcat and start my Tomcat server in a CMD command.

    # Change USER to Tomcat
    USER tomcat

    # Start Tomcat
    CMD ["/opt/tomcat/bin/catalina.sh", "run"]

I save the changes that I've made and exit VI.

    Esc -> :x

The Dockerfile in its entirety can be found here: [Dockerfile](https://github.ncsu.edu/nlwrenn/DockerWiki/blob/master/sampleFiles/helloWorld/HelloWorld_Image/Dockerfile)

# Building the Hello World Image
Here is a little more information about the `docker build` command before we build our image:
+ `docker image build [options] {DockerfileLocation}` | **Builds the specified Dockerfile**
    + Options
        + -t project/component | **Assign a tag to the built image**
***

With my Dockerfile defined I want to try to build a new Docker Image! I will use the `docker build` command with the -t option to give build my image and give it a tag name. 

     sudo docker build -t test/helloWorld ~/helloWorld/helloWorld_Image/

I check currently built images to see my new image and delete any unused ones which resulted from debugging.

     sudo docker images -a

# Deploying the Hello World Image
Here is a little more information about the `docker run` command before we run our image in a container:
+ `docker container run [options] {containerTag}` | **Start a container**
    + Options
        + -d | **Runs the container in detached mode**
        + -p hostName:hostPort:containerPort | **Forwards the port from a host to container** 
        + --name=containerName | **Assigns the specified name to the container**

***

I now want to deploy my built Docker Image using the `docker run` command with a couple of options. I will run the container in detached mode, give it a name, and expose its port 80 to the host. More information on this command is available on the [Docker API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference) page.

     sudo docker run -d -p 127.0.0.1:80:80 --name= test/helloWorld

The generated hash for the container will display if the command is successful. I can now see my running container by running the following command:

     sudo docker container ps 

# Lets try making HelloWorld a [Multi-Component Application with a Data Volume!](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Workflow-III:-Volumes-and-Multiple-Components)