# Multi-Component Dockerized Application
1. Split your application into components, pairing components if convenient
1. Accumulate list of dependencies necessary for each component
1. Create a Dockerfile for each component ( **Page: [Dockerfile Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Dockerfile-Reference)** )
1. Edit each Dockerfile to setup the software environment ( **Page: [Dockerfile Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Dockerfile-Reference)** )
1. Configure necessary storage components ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )
     * **Ex.** Named Volume for Persistent Data ( **See: Data Volumes - [Docker Engine Use](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-Use)** )
1. Build Docker Images for each component ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )
1. Run a Docker Container for each component image ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )
1. Network the containers as required ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )

# What is a Data Volume?
**Data Volumes** can be defined for a Docker image within the Dockerfile or as an option for the `docker run` command. The information kept by the data volume is stored in the directory _/var/lib/docker/volumes/_ regardless of the configuration mode of Devicemapper. There are two types of data volumes used by Docker, **named volumes** and **anonymous volumes**. A named volume is created by using the "docker volume" commands provided by the API. An anonymous volume is generated when the "VOLUME" Dockerfile keyword is used and when a path is provided as the source for a volume in a `docker run` command. A new anonymous volume is created each time a container is started, so, a user should use a named volume when working with stateful data.

# Hello World - Multiple Components
To show how to work to setup a multiple component application in Docker, this wiki will add external database onto the Hello World Application. I will employ a **named volume** in order to keep the stateful data stored in the database.

My dockerized application will now consist of two components with the following dependencies:

* **HelloWorld Server**

    * JDK 1.8.0
    * Tomcat 8.5.14

* **Database**

    * MariaDB

***

First, I will need to create a Dockerfile for my new component in a isolated location.

    mkdir ~/helloWorld/MySQL_Image
    cd ~/helloWorld/MySQL_Image
    touch Dockerfile

Now, I will proceed to edit the Dockerfile using my favorite text editor, VI.

    vi Dockerfile

I decide to build my Docker Image using the latest version of CentOS as my **platform image**, this will indicate be the operating system syntax to conform to. I add a label to sign the Dockerfile as well.

    FROM centos:latest

    LABEL MAINTAINER=Nicholas_Wrenn__(nlwrenn@ncsu.edu)

I just need to install the latest version of MariaDB for this component.

    # Install the latest version of MariaDB
    RUN yum install -y mariadb-server; \
    yum clean all

    # Set up the mysql folder and give permissions to mysql user
    WORKDIR /var/lib/mysql/
    RUN mysql_install_db && \
     cd .. && \
     chown -R mysql:mysql mysql

I need to add a SQL setup file to my image to configure my database. I decided to add my files AFTER my resolving my dependencies because I know that I am more likely to change the setup file than the library versions.

    # Add Database setup script
    RUN mkdir /var/docker/; \
    mkdir /var/docker/data

    COPY setup.sql /var/docker/data/setup.sql

I change the current user running commands to my newly configured MySQL user and start my MySQL server in a CMD command.

    # Start MySQL
    USER mysql

    CMD ["mysqld_safe"]

With my MySQL server started, I need to execute the setup script I included before. I change the USER to root and execute the script. Don't forget to change the user back from root!

    # Execute Setup Script
    USER root
    WORKDIR /var/docker/data/
    RUN ./setup.sql
    USER mysql

I save the changes that I've made and exit VI.

    Esc -> :x

The entire Dockerfile for the MySQL image can be found here: [Dockerfile](https://github.ncsu.edu/nlwrenn/DockerWiki/blob/master/sampleFiles/helloWorld/MySQL_Image/Dockerfile)

# Building Each Component Image
With my Dockerfiles created, I want to create a new Docker Image for each of them. I will tag both the images under the same project, so that it is clear they are related components. 

     sudo docker build -t test/helloworld ~/helloWorld/helloWorld_Image/
     sudo docker build -t test/mysql ~/helloWorld/MySQL_Image/

I check to see my newly built images to see my new image and delete any unused ones which resulted from debugging.

     sudo docker images -a

# Deploying Each Image
I now want to deploy my built Docker Image using the `docker run` command with a couple of options. I will run the Hello World image in a container in detached mode, give it a name, and expose its port 80 to the host. Additionally, I run the MySQL image in a container in detached mode, give it a name, expose its port 3306 to the host, and provide it a **named volume** to store the data from /var/lib/mysql/. The named volume can be constructed prior to this command, but the run command will create it for you if it doesn't exist (See: Volume Commands - [Docker Engine Use](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Reference:-Docker-Engine-API)). Use of port forwarding is employed to avoid architectural changes in my application to allow for networking between containers.

     sudo docker run -d -p 127.0.0.1:80:80 --name= test/helloWorld
     sudo docker run -d -p 127.0.0.1:3306:3306 -v myDatabase:/var/lib/mysql --name= test/helloWorld

Each container will output their generated hash when deployed successfully. I can now see my running containers by running the following command:

     sudo docker container ps 

# Lets try combining the database and server into a [single container using Supervisord](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Workflow-IV:-Supervisord)!