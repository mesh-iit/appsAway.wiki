# Introduction

You can add your own demo or application to [Robot-Bazaar](https://robot-bazaar.iit.it/homepage)!

In this page we will describe all the necessary steps to create your own demo/application, your docker image, and how to add it to the website and RAPID deployment system. 

# Creating your own application

There are two main methods for adding your application to the `Robot-Bazaar` website: using an already existing `XML` file (common for `iCub` applications), or you can define your own `YML` files.

## Using YML files

In the `RAPID` deployment system, we make use of `YML` files to identify which modules to run in which machines, using different images. In this section we will explain how a `YML` file is created for your own application, for the two different deployment systems: `docker swarm` and `docker compose`. For the description of these files we will use terms like `images`, `containers`, `services` and `volumes`.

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

### YML for docker swarm

A deployment using `docker swarm` is meant to divide the workload across machines, but only in situations that **don't have specific requirements** such as a display or control boards (e.g.: `icub-head`). As such, you should include in your swarm `YML` the following modules:
- modules that **don't require** a display or particular devices;
- modules that **require** GPU access;
- connections between ports;

#### defining your images/containers


The first block in any `YML` files consists of the generic definition of your containers. 

## Using XML files

It is quite common in the world of research using `iCub` robot and friends to use `XML` files to configure your applications, since it is used by `yarpmanager` to launch and connect your different modules in your machine.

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
