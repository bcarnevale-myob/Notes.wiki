## Basics

image = template for the environment you want to run

container = running instance of an image

- makes it easier to work on projects with others, environment is aligned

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

- Applications have multiple components (or containers) > multi-container Docker applications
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
- **Bridge**: default network driver, usually used when application is run in standalone containers that need to communicate
  - default bridge: when you spin up a container and don't explicitly define the network, they join this one
    - containers can talk to each other via IP address, not container name through default bridge
  - custom bridge
    - containers can communicate via container name
- **host**: for standalone containers
- Container network model: formalises steps required to provide networking for containers, which providing an abstraction that can be used to support multiple network drivers
- overlay driver: multi host container
  - used for encapsulation across the physical network
  - instead of containers being NAT'd across to each other they can go across the overlay network
- Network gateway is usually the first IP of the range that is assigned to the network
- a container can be attached to multiple networks (can sit in the front and backend)


## Volumes

- The preferred mechanism for persisting data generating by and used by Docker containers
- Ability to remove a container but still have the data
- Decoupling a container from storage
- share volume (storage/data)
- bind mount: a file or directory on the host machine is mounted into a container. Use a physical location instead of a volume

## Multi stage builds

- multiple froms in a Dockerfile
- ability to use artefacts from other images and copy them onto the next

## Swarm

- Multiple servers that can communicate with each other
- Each server runs containers
- For scalability, fault tolerance, simplicity and automation (eg. 2 containers in one machine, this is an automation tool)
- Stack = list of services
- `docker swarm init`
- when a swarm is initialised it is the manager, others can join

## Life of a packet

- Overlays: adds a level of complexity
  - L2 network built on top of the network you already have
  - gives more IP space
  - handle more routes
