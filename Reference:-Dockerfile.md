# Writing a Dockerfile
1. Create a Dockerfile ( `touch Dockerfile` )
1. Define a platform image ( FROM )
1. Label as appropriate ( LABEL )
1. Setup software environment components which WILL NOT change ( RUN, COPY, etc. )
1. Setup components of the environment which WILL change ( RUN, COPY, etc. )
1. Specify PID 1 Process ( CMD )

# Dockerfile Instructions
## FROM
Sets the _Platform Image_ (Base Image) of the Container. A valid Dockerfile must have FROM as its first instruction.

     FROM centos:latest

## WORKDIR
Sets the working directory of subsequent RUN, CMD, COPY, ADD, or ENTRYPOINT commands. If the directory does not exist, it will be created when the command is executed. If a relative path is used, it will be relative to the most recently executed WORKDIR command.

     WORKDIR /var/docker/data

## RUN
Creates a new layer on top of the current image containing the outcome of the RUN command. **One should group their commands under a single RUN command to save space.**

_Shell Form (Defaults to /bin/sh -c)_

     RUN {command}

_Exec Form_

     RUN ["executable", "param1", "param2"]

## CMD
Specifies the command to be executed (PID 1) when running the image. Only one CMD instruction can be in a Dockerfile. If more than one CMD instruction is present, only the last one will take effect.

_Exec Form_

     CMD ["executable", "param1", "param2"]

_Entrypoint Form_ [If this form is used, an additional ENTRYPOINT instruction is needed.]

     CMD ["param1", "param2"]

_Shell Form_

     CMD command param1 param2

## ENTRYPOINT
Allows you to configure a container so that it will run as an executable

_Exec Form_

     ENTRYPOINT ["executable", "param1", "param2"]

_Shell form_

     ENTRYPOINT command param1 param2

## LABEL
The LABEL instruction adds metadata to an image. It takes a key-value pair.

     LABEL {key}={value}

## EXPOSE
Informs Docker that the container listens on the specified network ports at runtime. This instruction does not make the ports of the container accessible to the host (this can be accomplished through the -p or -P options).

     EXPOSE {port} [{port}...]

## ENV
Sets the specified environment variable key to the designated value. This environment variable will be in the environment all subsequent Dockerfile instructions.

     ENV {key} {value}

## VOLUME
Creates a mount point with the specified name and marks it as holding externally mounted volumes from the host or other containers. If no volume flag is provided when a container is run or started, a new anonymous volume is created to store the data at the mount point.

     VOLUME ["/data"]

## USER
Sets the username or UID to be used when running the image and/or for any RUN, CMD, and ENTRYPOINT commands which follow the USER command in the Dockerfile.

     USER tomcat

## COPY
Copies new files or directories from a provided location and adds them to the file system of the container at the designated path. Multiple `{src}` resources can be specified, but, their paths must be relative to the location of the Dockerfile.

     COPY {src}... {dest}

_For paths requiring whitespace..._

     COPY ["{src}",... "{dest}"]

## ADD
Copies new files, directories, or remote file URLs from a provided location and adds them to the file system of the image at the specified path. ADD should not be used to fetch items from remote URLs because use of command-line tools, such as curl or wget, result in smaller image sizes due to a reduction in necessary image layers. Multiple `{src}` resources can be specified, but, their paths must be relative to the location of the Dockerfile.

     ADD {src}... {dest}

_For paths requiring whitespace..._

     ADD ["{src}",... "{dest}"]

# ADD vs COPY Explained (*)
The ADD Dockerfile keyword should not be used in most circumstances because its functionality is not very transparent. Use of this keyword has varying impact dependent on the setting, making it unpredictable. A new Dockerfile keyword, COPY, was introduced as an alternative to the ephemeral nature of the ADD keyword. The COPY keyword simply copies files from a location on the host machine to the provided location within the container.

# Package Cleanup
**When installing various packages and libraries to setup a Docker Image, one must clean up leftover data after installation to reduce overall image size.** Even package managers such as **Yum** leave excess data which can be removed after a specific library has been installed. If installing a library from a tar ball or binary file, the user should remove the aforementioned file(s) after the install command has been executed. When using a package manager like Yum, the user should make use of the command `yum clean all` to delete unnecessary installation files.

# Scripting in the Dockerfile
When constructing a software environment which requires the use of an interpreter besides `/bin/sh`, such as MySQL or R, one must create a script for these commands and execute it in the Dockerfile. If the commands are specified in succession within the Dockerfile, the ones following the command which changes the interpreter (ex. `R`) will be sent to `/bin/sh`. I've included a simple R script which installs various packages as an example:

     ...
     COPY rScript.r /var/docker/data/rScript.r
     RUN chmod +x /var/docker/data/rScript.r/; \
     /var/docker/data/rScript.r
     ...

_rScript.r_

     #!/usr/bin/env Rscript
     install.packages('gtable', dep = TRUE, repos="http://cran.rstudio.com")
     install.packages('plyr', dep = TRUE, repos="http://cran.rstudio.com")
     install.packages('reshape2', dep = TRUE, repos="http://cran.rstudio.com")


# References
(*) - https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/