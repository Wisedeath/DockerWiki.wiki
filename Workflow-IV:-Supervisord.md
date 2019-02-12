# Supervisord information
Docker images should typically be constructed to run only a specific component of an application; however, if the user would like to house two different services within one container, they can use a software tool named Supervisord to start and manage these processes. The user must first install Supervisord using easy install and then proceed to create the directories /var/log/supervisor/ and /etc/supervisor/. The user will then define a file, named “supervisord.conf”, which lays out how each service is started and how Supervisord will manage the services. More information regarding the syntax of the supervisord.conf file can be found on the tool’s website, http://supervisord.org/. The user should then copy the supervisord.conf file to the /etc/supervisor/ directory and run the command “supervisord” as their PID 1 process.


# Supervisord example
I'm a researcher who needs to deploy an application consisting of a Web Server and a Database. Knowing that my web server will always be deployed on the same server as my database, I decide to create a single container for both processes.

First, I will need to create a Dockerfile in a isolated location.

    mkdir ~/Supervisord_Example/Server_SQL_Image/
    cd ~/Supervisord_Example/Server_SQL_Image/
    touch Dockerfile

Now, I will proceed to edit the Dockerfile using my favorite text editor, VI.

    vi Dockerfile

I decide to build my Docker Image using the latest version of CentOS as my **platform image**, this will indicate be the operating system syntax to conform to. I add a label to sign the Dockerfile as well.

    FROM centos:latest

    LABEL MAINTAINER=Nicholas_Wrenn__(nlwrenn@ncsu.edu)

I know my web server will always need to run on a specific version of tomcat, so I install that first. I proceed to install and setup MariaDB. I make use of a tool called Supervisord to start two processes at once in a Container. I have already created my [supervisord.conf](https://github.ncsu.edu/nlwrenn/DockerWiki/blob/master/supervisord.conf) file to configure Supervisord.

    # Install JDK and Tomcat
    RUN yum -y install java-1.8.0-openjdk; \
    yum -y install wget; \
    yum clean all;
    wget http://www.gtlib.gatech.edu/pub/apache/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz; \
    tar -xvf apache-tomcat-8.5.14.tar.gz; \
    rm apache-tomcat*.tar.gz

    # Setup Tomcat User
    RUN groupadd tomcat; \
    useradd -M -s /bin/false -g tomcat -d /opt/tomcat tomcat; \
    cd /opt/tomcat; \
    chgrp -R tomcat conf; \
    chmod g+rwx conf;
    chmod g+r conf/*

    # Install MariaDB
    RUN yum install -y mariadb-server; \
    yum clean all

    # Install Supervisord
    RUN yum install -y python-setuptools; \
    yum clean all; \
    easy_install supervisor; \
    mkdir /var/log/supervisor/; \
    mkdir /etc/supervisor/
    COPY supervisord.conf /etc/supervisor/supervisord.conf

    # Setup MySQL User
    WORKDIR /var/lib/mysql/
    RUN mysql_install_db && \
     cd .. && \
     chown -R mysql:mysql mysql

I need to include some files to setup my database and deploy my server. I add a final tomcat configuration as well.

    # Create Data Directory
    RUN mkdir /var/docker/; \
    mkdir /var/docker/data

    # Add required files
    COPY setup.sql /var/docker/data/setup.sql
    COPY myServer.war /opt/tomcat/webapps/myServer.war

    # Reapply a tomcat permission
    RUN chown -R tomcat:tomcat /opt/tomcat

I execute my database setup script before finally executing the Supervisord as the PID 1 process.
    
    # Execute database setup script
    WORKDIR /var/docker/data/
    RUN ./setup.sql

    # Start MySQL and Tomcat
    CMD ["supervisord"]

I save the changes that I've made and exit VI.

    Esc -> :x

The Dockerfile in its entirety can be found here: [Dockerfile](https://github.ncsu.edu/nlwrenn/DockerWiki/blob/master/sampleFiles/Supervisord_Example/Server_SQL_Image/Dockerfile)

## Building the Dockerfile
With my Dockerfile defined I want to try to build it into an image! I will use the `docker build` command with the -t option to give build my image and give it a tag name. More information on this command is available on the [Docker API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference) page.

     sudo docker build -t research/myserver ~/myApplication/SERVER_SQL_IMAGE/

I check currently built images to see my new image and delete any unused ones which resulted from debugging.

     sudo docker images -a

## Deploying the Image
I now want to deploy my built Docker Image using the `docker run` command with a couple of options. I will run the container in detached mode, give it a name, and expose its port 80 to the host. More information on this command is available on the [Docker API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference) page.

     sudo docker run -d -p 127.0.0.1:80:80 --name=server01 research/myserver

The generated hash for the container will display if the command is successful.