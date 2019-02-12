# Docker Compose
To make use of **Docker Compose**, the user must first create a **docker-compose.yml** file to detail the services to be started. A number of arguments can be included when defining the services in the Docker Compose file, but, each service must have an image reference to build or run from. The user can use the “**image**” or “**build**” keywords to specify the image to base the service off of. Once the docker-compose.yml file has been constructed, the services can have their images built and started by executing the “docker-compose up” command or started from pre-existing images by using the “docker-compose start” command.

## Sample docker-compose.yml
`version: '2'`

`services:`

    `{serviceName}:`

        `image: {project}/{component}`

        `ports:`
           `- "{hostname:hostPort}:{containerPort}"`

    `{serviceName}:`

        `image: {project}/{component}`
