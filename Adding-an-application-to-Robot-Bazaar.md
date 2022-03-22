# Introduction

You can add your own demo or application to [Robot-Bazaar](https://robot-bazaar.iit.it/homepage)!

In this page we will describe all the necessary steps to create your own demo/application, your docker image, and how to add it to the website and RAPID deployment system. 

# Creating your own application

There are two main methods for adding your application to the `Robot-Bazaar` website: using an already existing `XML` file (common for `iCub` applications), or you can define your own `YML` files.

## Using YML files

In the `RAPID` deployment system, we make use of `YML` files to identify which modules to run in which machines, using different images. In this section we will explain how a `YML` file is created for your own application, for the two different deployment systems: `docker swarm` and `docker compose`. For the description of these files we will use terms like `images`, `containers`, `services` and `volumes`. Check the official [Docker documentation](https://docs.docker.com/compose/compose-file/compose-file-v3) for `YML` files for more details.

<details>
    <summary>Click for a brief description of what an <code>image</code>, <code>container</code>, <code>service</code> and <code>volumes</code> are!</summary>
<hr>
<b>Images</b><br>
An image is a read-only template with instructions for creating a Docker container. Often, an image is based on another image, with some additional customization. For example, you may build an image that is based on the ubuntu image but installs the Apache web server and your application, as well as the configuration details needed to make your application run.

You might create your own images or you might only use those created by others and published in a registry. To build your own image, you create a Dockerfile with a simple syntax for defining the steps needed to create the image and run it. Each instruction in a Dockerfile creates a layer in the image. When you change the Dockerfile and rebuild the image, only those layers which have changed are rebuilt. This is part of what makes images so lightweight, small, and fast, when compared to other virtualization technologies.

<b>Containers</b><br>
A container is a runnable instance of an image. You can create, start, stop, move, or delete a container using the Docker API or CLI. You can connect a container to one or more networks, attach storage to it, or even create a new image based on its current state.

By default, a container is relatively well isolated from other containers and its host machine. You can control how isolated a container’s network, storage, or other underlying subsystems are from other containers or from the host machine.

A container is defined by its image as well as any configuration options you provide to it when you create or start it. When a container is removed, any changes to its state that are not stored in persistent storage disappear.

<b>Services</b><br>
Frequently a service is an image for a microservice within the context of some larger application. Examples of services might include an HTTP server, a database, or any other type of executable program that you wish to run in a distributed environment.
When you create a service, you specify which container image to use and which commands to execute inside running containers.

<b>Volumes</b><br>
Docker volumes are directories and files that exist on the host file system outside of the Docker container. These volumes are used to persist data and share data between Docker containers. Docker supports the mounting of one or more data volumes from the host OS to the Docker container.
<hr>
</details> 

<details>
  <summary><h3>YML for docker swarm</h3></summary>

A deployment using `docker swarm` is meant to divide the workload across machines, but only in situations that **don't have specific requirements** such as a display or control boards (e.g.: `icub-head`). As such, you should include in your swarm `YML` the following modules:
- modules that **don't require** a display or particular devices;
- modules that **require** GPU access;
- connections between ports;

#### Defining your images/containers

The first block in any `YML` files consists of the generic definition of your containers. You can define multiple blocks (e.g.: starting from different images), but generally one should keep it as simple as possible. The identifiers in this block are:
- name and pointer: this opens the container block. It gives a name and a pointer to the container definition:
```yml
x-yarp-base: &yarp-base
```
- image: this identifies the base image (with version) from which to start the container:
```yml
image: icubteamcode/grasp-the-ball:v2022.02.0_sources
```
- environment variables: here we specify which variables to use, and optionally their value (if they are not defined in the host machine):
```yml
environment:
  - YARP_FORWARD_LOG_ENABLE=1
```
- volumes: we specify which volumes are used by the container, which is the path inside the container and in the host machine (`host_path:container_path`):
```yml
volumes:
  - "${HOME}/${YARP_CONF_PATH}:/root/.config/yarp"
```
- networks: we specify which networks the container can connect to. Generally this will be the network of the host, but you can add others for specific situations. Bear in mind you need to define the network at the end of the file (described further down in this tutorial):
```yml
networks:
  - hostnet
```

After adding the different identifiers, your container block should look like the following (example):
```yml
x-yarp-base: &yarp-base
  image: icubteamcode/grasp-the-ball:v2022.02.0_sources
  environment:
    - YARP_FORWARD_LOG_ENABLE=1
    - CALIB_COLOR
    - CALIB_OFFSETS
    - ARM
    - YARP_ROBOT_NAME
  volumes:
    - "${HOME}/${YARP_CONF_PATH}:/root/.config/yarp"
    - "${APPSAWAY_DEMOREDBALL_CONTEXT}:/usr/local/share/ICUBcontrib/contexts/demoRedBall/"
  networks:
    - hostnet
```

#### Defining your services

With the base container block defined, we can start lining up our services. Each service will start their own container, based on the block we defined, and run an instruction we specify. To define a service, we must specify the following:
- name of the service: this is a unique identifier for this particular service, and should be different from all other services. When checking which containers are running on a machine, this name will be appended to the container name in order to identify which service is connected to it:
```yml
yserver:
```
- Which image/container to use: For the `RAPID` deployment system we make use of container blocks as defined above, so we can use a pointer (`yarp-base`), but a user could also specify here directly the image, environment variables, etc to be used in this service:
```yml
<<: *yarp-base
```
- Deployment constraints and options: here we can add constraints on the deployment (e.g.: which machine to run on), and some other options. for a comprehensive list of the available options and their uses, check the [docker documentation](https://docs.docker.com/compose/compose-file/compose-file-v3/#deploy) for the deploy option. An example of common usage, restricting a service to run on the manager/console and only restart if it exits with errors:
```yml
deploy:
  placement:
    constraints: [node.role == manager]
  restart_policy:
    condition: on-failure
```
- Command: this will be the command to execute in the service. This can be a single executable, or a series of bash/shell commands to be executed:
```yml
# simple command to just run yarp server:
command: yarpserver
# or in the case we want to send multiple commands as in shell (in this case running sh as executable, with the commands in quotes):
command: sh -c "yarp where | grep 'is available at ip' > /dev/null ; if [ ! $$? -eq 0 ]; then yarpserver --read; fi"
```

Finally, we finish with the definition of the networks used. We can specify if the network is available to the host machine (`external`):
```yml
networks:
  hostnet:
    external: true
    name: host
```
This will link to the `network` definition in the container block defined above.

<details>
    <summary>Click here for a complete example of a swarm <code>YML</code> file:</summary>

```yml
version: "3.7"

x-yarp-base: &yarp-base
  image: icubteamcode/speech:v2022.02.0_sources
  environment:
    - YARP_FORWARD_LOG_ENABLE=1
    - FILE_INPUT=${KEY_FILE}
    - LANGUAGE_SPEECH_INPUT
    - GOOGLE_PROCESS_INPUT
  volumes:
    - "${HOME}/${YARP_CONF_PATH}:/root/.config/yarp"
    - "${HOME}/${APPSAWAY_APP_PATH_NOT_CONSOLE}/key_folder:/root/authorization"
  networks:
    - hostnet

services:
  yserver:
    <<: *yarp-base
    deploy:
      placement:
        constraints: [node.role == manager]
      restart_policy:
        condition: on-failure
    command: sh -c "yarp where | grep 'is available at ip' > /dev/null ; if [ ! $$? -eq 0 ]; then yarpserver --read; fi"

#------------------------------------------------------------------------------------------------
  yDemoGoogleSpeech:
    <<: *yarp-base
    deploy:
      placement:
        constraints: [node.labels.type != head]
    command: sh -c "yarp wait /microphone/audio:o; googleSpeech --language_code ${LANGUAGE_SPEECH_INPUT}"

networks:
  hostnet:
    external: true
    name: host

```
</details>

</details>

<details>
<summary><h3>YML for docker compose</h3></summary>

A deployment using `docker compose` is going to deploy its services **only on the machine you are deploying it on**. While this means it has limitations when using multiple machines, it allows for usage of devices not permitted when launching with `swarm`, such as displays and control boards. As such, you should include in your compose `YML` the following modules:
- modules that **require** a display or particular devices;
- modules that have `GUIs`;
- modules that are meant to run in the `icub-head`;

#### Defining your images/containers

In general, there are very few differences in the definition of the containers block between `swarm` and `compose`. Here we highlight the main differences:
- We need to specify the `yarpserver` port for the container to connect to the server. All other ports opened by `yarp` will be ok, but we need to open the one required by `yarpserver`:
```yml
ports:
  - "10000:10000"
```
- Instead of specifying which `networks` the container will be connected to, we instead specify a network mode for the container (e.g.: host machine network, or internal (docker) network):
```yml
network_mode: "host"
```
- If the services are meant to access any particular device from the host machine, we have to give `privileges` to the container:
```yml
privileged: true
```
With the differences to the container block, we will have the following block:
```yml
x-yarp-base: &yarp-base
  image: icubteamcode/grasp-the-ball:v2022.02.0_sources
  environment:
    - YARP_FORWARD_LOG_ENABLE=1
    - CALIB_COLOR
    - CALIB_OFFSETS
    - ARM
    - YARP_ROBOT_NAME
  volumes:
    - "${HOME}/${YARP_CONF_PATH}:/root/.config/yarp"
    - "${APPSAWAY_DEMOREDBALL_CONTEXT}:/usr/local/share/ICUBcontrib/contexts/demoRedBall/"
  ports:
    - "10000:10000"
  network_mode: "host"
  privileged: true
```
#### Defining your services

Services for a `compose` `YML` file are also similar to `swarm`, with some differences. As in `swarm`, you start defining the service the following way:
- name and pointer to the container block
```yml
yMicrophone:
  <<: *yarp-base
```
- `compose` files don't use the `deploy` identifier (all services are deployed in the same machine...). 
- You can specify specific resources/devices used by this service, using the `devices` identifier:
```yml
devices: 
  - "/dev/snd:/dev/snd"
```
- You can also create direct dependencies between services, e.g.: service 1 waits until service 2 is launched before starting:
```yml
depends_on:
  - yMicrophone
```
- Finally, like in the `swarm` `YML` files, you specify the command:
```yml
command: sh -c "if [ -f "/root/.config/yarp/yarp_namespace.conf" ]; then yarp wait $$(echo $$(cat /root/.config/yarp/yarp_namespace.conf)); else yarp wait /root; fi; yarpdev --device AudioRecorderWrapper --from /root/startaudio.ini"
```

<details>
<summary>Click here for a complete example of a compose <code>YML</code> file:</summary>

```yml
version: "3.7"

x-yarp-base: &yarp-base
  image: icubteamcode/speech:v2022.02.0_sources
  environment:
    - DISPLAY=${DISPLAY}
    - QT_X11_NO_MITSHM=1
    - XAUTHORITY=/root/.Xauthority
    - YARP_FORWARD_LOG_ENABLE=1
    - YARP_ROBOT_NAME
    - FILE_INPUT=${KEY_FILE}
    - PULSE_SERVER=unix:${XDG_RUNTIME_DIR}/pulse/native
    - XDG_RUNTIME_DIR
  volumes:
    - "/tmp/.X11-unix:/tmp/.X11-unix"
    - "${XAUTHORITY}:/root/.Xauthority"
    - "${HOME}/${YARP_CONF_PATH}:/root/.config/yarp"
    - "${HOME}/${APPSAWAY_APP_PATH_NOT_CONSOLE}/key_folder:/root/authorization"
    - "${XDG_RUNTIME_DIR}/pulse/native:${XDG_RUNTIME_DIR}/pulse/native"
    - "~/.config/pulse/cookie:/root/.config/pulse/cookie"
    - "/dev:/dev"
  ports:
    - "10000:10000"
  network_mode: "host"
  privileged: true
  #ipc: host

services:
  yMicrophone:
    <<: *yarp-base
    devices: 
      - "/dev/snd:/dev/snd"
    command: sh -c "if [ -f "/root/.config/yarp/yarp_namespace.conf" ]; then yarp wait $$(echo $$(cat /root/.config/yarp/yarp_namespace.conf)); else yarp wait /root; fi; yarpdev --device AudioRecorderWrapper --from /root/startaudio.ini"
  
  yconnect_audio:
    <<: *yarp-base
    depends_on:
      - yMicrophone
    command: sh -c "yarp wait /microphone/audio:o; yarp wait /googleSpeech/sound:i; yarp connect /microphone/audio:o /googleSpeech/sound:i tcp"

  yconnect_rpc:
    <<: *yarp-base
    depends_on:
      - yMicrophone
    command: sh -c "yarp wait /microphone/rpc; yarp wait /googleSpeech/commands:rpc; yarp connect /googleSpeech/commands:rpc /microphone/rpc tcp"

```

</details>

</details>

**Important Note:** `docker swarm` `YML` files are not equivalent to `docker compose` ones. Generally, files created for `docker compose` will work in `docker swarm`, with some limitations (some parameters are simply ignored), but **the opposite is almost never true!!!!**

## Using XML files

It is quite common in the world of research using the `iCub` robot and friends to use `XML` files to configure your applications, since it is used by `yarpmanager` to launch and connect your different modules in your machine.

<details>

<summary><h3>Building your XML file</h3></summary>

To create your application in an `XML` file, you will have to add each individual `module` using the following format:

```xml
<module>
    <name>yarpview</name>
    <parameters>--name /dataPlayerOutput</parameters>
    <node>localhost</node>
</module>
```

In particular, you need the following identifiers here:
- `<module>`, `</module>`: this is how we identify a block corresponding to an individual module being executed; 
- `<name>`, `</name>`: this is the name of your module executable, that is, **in the same way you would run it on a terminal**; 
- `<node>`, `</node>`: this identifies which machine this module is meant to run on. This is particularly important for modules that have specific requirements, e.g.: `icub-head` or `GPU` powered machines;
- `<parameters>`, `</parameters>` (optional): this identifies optional parameters that can be passed to the module, that you use in your application;

You will also have to add `connection` blocks to the `XML` file to identify which `yarp` ports are connecting to each other:

```xml
<connection>
    <from>/icub/camcalib/left/out</from>
    <to>/dataPlayerOutput</to>
    <protocol>fast_tcp</protocol>
</connection>
```

The identifiers in this case are:
- `<connection>`, `</connection>`: identifies a block corresponding to an individual connection;
- `<from>`, `</from>`: identifies which `yarp` port the connection is coming from;
- `<to>`, `</to>`: identifies which `yarp` port it is connecting to;
- `<protocol>`, `</protocol>` (optional): identifies which protocol to use for this connection. Defaults to TCP if not specified;

<details>
    <summary>Click here for an example of a complete `XML` file </summary>

```xml
<application>
<name>Example XML application</name>
    <module>
        <name>yarpdataplayer</name>
        <parameters>--withExtraTimeCol 1</parameters>
        <node>localhost</node>
    </module>
    <module>
        <name>yarpview</name>
        <parameters>--name /dataPlayerOutput</parameters>
        <node>localhost</node>
    </module
    
    <connection>
        <from>/icub/camcalib/left/out</from>
        <to>/dataPlayerOutput</to>
        <protocol>fast_tcp</protocol>
    </connection>
</application>
```
</details>

</details>