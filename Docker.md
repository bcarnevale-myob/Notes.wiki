## Basics

image = template for the environment you want to run
container = when you run an image

- sandbox projects
- makes it easier to work on projects with others

- Provides abstraction of OS level visualisation
- **Containers** - running instance of an image
  - each container should provide a single service (run one process)
  - Portable, isolated, resource controlled
  - self contained sealed unit of software
  - contains everything it needs to run the app
  - code, configs, processes, networking, dependencies and enough of the OS needed to run
  - `docker run --rm <containerName> <processToRun>`  will delete the container once the process is run
  - `docker attach <containerName>` **??**
  - `docker exec <containerName>` start another process in an existing container
  - Containers are not persistent (that is why you have images)
- **Docker**
  - managed a linux system
  - service that distributes containers
- **Docker Flow**
  - begins with an _image_ > every file that makes up just enough of the OS to do what you need it to do
  - refer to image by repo name and tag or by image id (they don't have to have a name)
  - run an image to make a container 
    - `docker run`
  - when you create a container from an image, you don't change the image
- **Image**: fixed point and you know everything is good
  - Can create an image from a stopped container (docker commit)
    - `docker commit <containerID or name> <tagName>`
  - give image a tag (a name)
    - `docker tag <imageId> <name>`
- **Logs**
  - `docker logs`
- Stop container: `docker kill <contianerNameOrID>`
- Remove container: `docker rm <contianerNameOrID>` 
  - Stopped containers still exist until you remove them

## Compose

- Applications have multiple components (or containers)
- Easily define and run multi container applications 
- `docker-compose.yml`
- `docker-compose up` create and start containers
- `docker-compose down` stop containers
- creates a virtual network for all containers mentioned in the file
- detached mode `-d` = runs the container in the background

## Networking

- Programs in containers are isolated from the internet by default
- Containers can be grouped into a private network
- Containers can expose a port to let connections in
- To expose a port
  - specify the internal port and external port
- bridge: used by containers without a preference for network
- host: want container to not have network isolation
- none: no networking
- Each container can access all containers defined in the docker compose file because docker compose creates its own virtual network