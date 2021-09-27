### Basic and High-Level Understanding of Docker
- A Docker system can be considered a "lightweight" virtual machine, but unlike a full-fat VM, a Docker container only reproduces the parts of the kernel that are "missing" from the required container definition. 
    - That is, if your **host system** runs Ubuntu 18.04 and your container is built on a Ubuntu 16.04 version, then Docker only replicates the parts of the kernel that are not present on your host PC.
- A **Dockerfile** is a set of instructions that encode the configuration of your "to-be-created" Docker image. It dictates all the parts of the Docker image that will be "baked-in" to your final image and can be considered immutable.
    - That is, you may consider the Dockerfile to be like code that gets compiled into an executable (the image). Once compiled, you cannot change the executable without having to recompile it.
- A **Docker Image** is a "fixed" representation of your entire system and any other executable(s) that need to be launched. It does not change once created, and can be distributed with the guarantee that it will run exactly the same on any other host, irrespective of the host's system specifications. 
    - This allows you to run multiple, identical versions of your image very quickly. You can think of an image as an executable file, that you can run as many times as needed.
- A **Docker Container** is the actual running manifestation of your Docker image. This is the part that does the actual task, and can be interactive or run in the background.
    - Since it is "running a full OS", it is possible to interact with it through a shell, as you would any other operating system.
    - You may think of this as the program that runs once you launch an executable file.
-
```bash
                                        ┌────────────────────┐
                             ┌──────────┤Docker Container 1  │
                             │          └────────────────────┘
                             │
┌────────────┐       ┌───────┴────┐     ┌────────────────────┐
│ Dockerfile ├──────►│Docker Image├─────┤Docker Container 2  │
└────────────┘       └───────┬────┘     └────────────────────┘
                             │                    x
                             │                    x
                             │                    x
                             │                    x
                             │                    x
                             │                    x
                             │          ┌────────────────────┐
                             └──────────┤Docker Container N  │
                                        └────────────────────┘
```

### Running a ROS Docker container
- The repository contains a folder named `docker` with a sample Dockerfile. It contains most of the commonly used utilities for running a full ROS installation, including simulators and visualizers.
- Enter the directory
```bash
cd docker
```
- Build an image from the provided Dockerfile
```bash
DOCKER_BUILDKIT=1 docker build -t ros_image -f ros_starter.Dockerfile .
```
- Run the newly created Docker image
```bash
docker run -it -d --name ROSContainer -e DISPLAY=:0 -e LOCAL_USER_ID=1000 -v /tmp/.X11-unix:/tmp/.X11-unix:rw --network=host --pid=host --privileged ros_image:latest
```
- Explanation of the parameters
    - `-it` implies interactive mode, allows interacting with the underlying container once launched
    - `-d` implies detached mode, essentially launches the container in the background
    - `--name` is the name of the container, can be changed as needed
    - `-e` allows passing environment variables to the container
    - `DISPLAY=:0` is used to specify the X server port, for graphical applications. Get the correct value using `echo $DISPLAY`.
    - `LOCAL_USER_ID=1000` is used to specify the user ID for the container's user. Get the correct value using `echo $(id -u)`.
    - `-v` allows volume mounting, i.e. a way to show a volume inside your container that actually maps to some folder or file on the host PC.
    - `/tmp/.X11-unix:/tmp/.X11-unix:rw` is used to map the host's `/tmp/.X11-unix` folder to the `/tmp/.X11-unix` folder in the container using the `rw` read/write permission. This is used to allow the container to display GUI applications on the host PC.
- Modifications, for various other features. Append the following to the `docker run` command above before the `ros_image:latest`.
    - `--gpus=all --runtime=nvidia` to enable nvidia graphics card access, OR
    - `--runtime=io.containerd.runc.v2` if you don't have a nvidia GPU. This is the default option.
    - `--device=/dev:/dev` to passthrough USB devices, like webcam, into your container. Useful for CV applications.
    - `-v </path/on/host>:</path/in/container>:rw` for mounting a directory from host to container using read/write permissions.

Generally, it makes sense to have a project directory on the host PC, where all the necessary ROS packages are placed. This entire folder is then mounted into the container's ROS workspace directory.

```bash
            HOST                                  CONTAINER
┌──────────────────────────┐             ┌──────────────────────────┐
│ ProjectDir               │             │ catkin_ws                │
│ │                        │             │   │                      │
│ └────src                 │             │   └──src                 │
│      │                   │             │      │                   │
│      ├─catkin_project_1  │             │      ├─catkin_project_1  │
│      │                   │             │      │                   │
│      ├─catkin_project_2  ├────────────►│      ├─catkin_project_2  │
│      │        x          │             │      │        x          │
│      │        x          │ Volume Map  │      │        x          │
│      │        x          │             │      │        x          │
│      │        x          │             │      │        x          │
│      └─catkin_project_N  │             │      └─catkin_project_N  │
│                          │             │                          │
└──────────────────────────┘             └──────────────────────────┘
```

### Working on the container
Once the container has been started, we need to execute all commands "in" the container through the shell. In a terminal window on the host PC, enter the following:
```bash
docker exec -it -u user ROSContainer /bin/bash
```
This should change your terminal window to a bash instance hosted inside the container. Whatever commands you run on this bash instance will be executed on the container, not on your host.

It is recommended, especially when working with ROS, to use a tmux instance alongside, since it is quite common to require multiple bash instances for running multiple nodes on ROS.