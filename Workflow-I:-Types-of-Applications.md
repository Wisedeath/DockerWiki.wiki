The two types of software which will be covered by this wiki are single component and multi-component applications. A single component application in this context does not necessarily mean one with only one process. Instead, a single component application is defined as a program where all processes will exist on the same machine. A multi-component application is a piece of software where different portions of the application may live on more than one server.

# Single Component Dockerized Application
1. Accumulate list of necessary dependencies
1. Create a Dockerfile ( **Page: [Dockerfile Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Dockerfile-Reference)** )
1. Edit the Dockerfile to setup the software environment ( **Page: [Dockerfile Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Dockerfile-Reference)** )
1. Configure necessary storage components ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )
     * **Ex.** Named Volume for Persistent Data ( **See: Data Volumes - [Docker Engine Use](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-Use)** )
1. Build a Docker Image from the Dockerfile ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )
1. Run a Docker Container for the created image ( **Page: [Docker Engine API Reference](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Docker-Engine-API-Reference)** )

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

# Lets dive right into an [example!](https://github.ncsu.edu/nlwrenn/DockerWiki/wiki/Workflow-II:-Hello-World)