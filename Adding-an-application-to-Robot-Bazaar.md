# Introduction

You can add your own demo or application to [Robot-Bazaar](https://robot-bazaar.iit.it/homepage)!

In this page we will describe all the necessary steps to create your own demo/application, your docker image, and how to add it to the website and RAPID deployment system. 

# Creating your own application

There are two main methods for adding your application to the `Robot-Bazaar` website: using an already existing `XML` file (common for `iCub` applications), or you can define your own `YML` files. To run your application with the RAPID system from `Robot-Bazaar` you need also to set up the application `GUI`, designing the corresponding `gui_conf.ini` file.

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

## Application GUI

When a user launches an application through the RAPID system, they will be presented with the application `GUI` containing a number of options. This `GUI` is how the user controls the application in his machine. They will be able to set options (depending on the application) and start/stop the application. This `GUI` runs entirely in a container, so no installation is required on the host machine. Check below to see how to configure the `GUI` for your specific application.

<details>
<summary><h3>Designing the gui_conf.ini file</h3></summary>

This `GUI` can go from extremely simple like here:

![image](https://user-images.githubusercontent.com/9463167/159875485-93fab875-7567-4de6-b1a9-d87a4149ae05.png)

To more complex ones, like below:

![image](https://user-images.githubusercontent.com/9463167/159874599-9d913e6c-2b82-4763-80a7-5565691642c4.png)

When you create your application, you can also configure which options will work with your application. This is done through a `gui_conf.ini` file that is uploaded together with the rest of the files of your application.

In this file, you need the following fields:
#### Setup 
This will have the title of your application, displayed on the top of the `GUI` window:
```
[setup] 
title "Google Dialog" 
```
#### Top options
This consists of a list of options to define the top portion of the `GUI`. In here you can specify the image to display in the `GUI` (path to the image inside the `demo` folder):
```
[top options] 
ImageName "images/googledialogflow_medium.png"
``` 
#### Right options 
This is a list of options to define the right portion of the `GUI`. This is usually the section with the different buttons, text boxes, etc. There are several different buttons/options you can use, and they are defined with the following structure:
```python
########################################################## right options ######################################################################
###############################################################################################################################################
# Button type     # button title                    # button text       # variable name     # value       # initial status  # ticked          #
# radioButton     # ""                              # "robot cameras"   # ROBOT_CAMERAS     # yes         # on              # None            #
# textEditButton  # ""                              # "text input"      # INPUT_BUTTON      # None        # on              # None            #
# textEditBox     # "Insert the name of your agent" # "text input"      # INPUT_BOX         # None        # on              # None            #
# fileInput       # ""                              # "Google file"     # FILE_INPUT        # None        # on              # None            #
# toggleButton    # ""                              # "Google Input"    # GOOGLE_INPUT      # true/false  # on              # ticked/unticked #
# dropdownList    # "Language of the dialogflow:"   # "Language sel"    # LANG_INPUT        # en-US/it-IT # off             # None            #
# audioInput      # ""                              # "Try your voice!" # AUDIO_INPUT       # None        # on              # None            #
###############################################################################################################################################
```
In particular:

**radioButton** 

This is a toggle button (selecting it **will** unselect all other `radioButtons`). The text associated to the button can be inserted on the <b><u>second</u></b> string. To use the result of this button on the application, you need to make sure the `variable name` is the exact same as the one listed in `environment:` in your `YML` files! The value in this variable is a `boolean`, set to `true` if the button is selected, `false` otherwise. An example of a `radioButton` can be seen below:
- Definition: 
```ini
radioButton "" "robot camera" RADIO_INPUT None on None
radioButton "" "Custom port" CUSTOM_PORT None on None
```

- Result:

![image](https://user-images.githubusercontent.com/9463167/159886177-864a7944-1fba-4f31-868e-7a2a0180ec3a.png)

**textEditButton**

This is a composite button, merging a toggle button with a text box that is only active if the button is selected. The text associated with the button is defined on the <b><u>second</u></b> string, while the `variable name` is displayed inside the text box. To use the result of this button on the application, you need to make sure the `variable name` is the exact same as the one listed in `environment:` in your `YML` files! The value in this variable will be the string the user inserts on the text box. An example of this button can be seen below:
- Definition:
```ini
textEditButton "" "Custom image-streaming port" CUSTOM_PORT None on None
```

- Result:

![image](https://user-images.githubusercontent.com/9463167/159889867-ef18a425-120c-4195-9ef4-4354a816aa33.png)

**textEditBox**

This button is not a button - it is a text box. The text associated with the button is defined on the <b><u>first</u></b> string, while the `variable name` is displayed inside the text box. To use the result of this button on the application, you need to make sure the `variable name` is the exact same as the one listed in `environment:` in your `YML` files! The value in this variable will be the string the user inserts on the text box. An example of this button can be seen below:
- Definition:
```ini
textEditBox "Left custom port" "" LEFT_CUSTOM_PORT None on None
```

- Result:

![image](https://user-images.githubusercontent.com/9463167/159892806-6d63105e-3029-42f4-a82e-ffb0155fda2f.png)

**fileInput**

This button is a text box specifically tailored for adding files to your application, e.g.: `key` files. The text associated with the button is defined on the <b><u>first</u></b> string, while the `variable name` is displayed inside the text box. Visually, there is no difference between this button and the **textEditBox**, however there are some differences when using the input from this box: name of the file will be stored in the variable defined by `variable name`, and the path to the file is saved in the same variable with `_PATH` appended to it, e.g.: `FILE_INPUT` and `FILE_INPUT_PATH`. To use either of these variables you need to make sure they are defined in `environment:` in your `YML` files! An example of this button can be seen below:
- Definition:
```ini
fileInput "Google key json file (required):" "" KEY_FILE None on None
```

- Result:

![image](https://user-images.githubusercontent.com/9463167/159895632-9b4a3561-2cea-4a93-be93-e5a081ef3487.png)

**toggleButton**

This button is an independent toggle button (selecting it **will not** unselect all other `toggleButtons`). The text associated to the button can be inserted on the <b><u>second</u></b> string. You can configure the initial status of the button (when the `GUI` first opens) by setting the `ticked` value to `ticked/unticked`. To use the result of this button on the application, you need to make sure the `variable name` is the exact same as the one listed in `environment:` in your `YML` files! There are two possible string output values, as defined in the `value` entry, where the first value is used if the button is `ticked` while the second is `unticked`, e.g.: `True/False`. An example of a `toggleButton` can be seen below: 
- Definition:
```ini
toggleButton "" "Speech-to-text" GOOGLE_INPUT True/False on unticked
```

- Result:

![image](https://user-images.githubusercontent.com/9463167/159898217-d1f0f86e-822e-4829-9fee-41fa58321765.png)

**dropdownList**

This is a drop-down type of button, with many possible choices. The text associated to the button can be inserted on the <b><u>first</u></b> string. To use the result of this button on the application, you need to make sure the `variable name` is the exact same as the one listed in `environment:` in your `YML` files! There are many possible string output values, as defined in the `value` entry, where the first value is the one set as `default` when the `GUI` is first opened, e.g.: `en-US/it-IT/pt-PT`. An example of a `dropdownList` can be seen below:
- Definition:
```ini
dropdownList "Language of the dialogflow:" "" LANGUAGE_SYNTHESIS_INPUT en-US/it-IT/pt-PT/fr-FR/en-GB on None
```

- Result:

![image](https://user-images.githubusercontent.com/9463167/159899508-3b834a14-e5c9-40ab-844e-87f48e465608.png)

![image](https://user-images.githubusercontent.com/9463167/159899587-c429d9e4-894a-4763-8c21-65568b49d104.png)

**audioInput**

This type of button is a particular case for our `googleSpeech` applications, and allows the user to play a voice depending on which language was selected. It will most likely not work unless you are working with this type of applications! Additionally, it is not an option "per-se", but a way for the user to test his current selections.
- Definition:
```ini
audioInput "" "Try your voice!" AUDIO_INPUT None on None
```

- Result:

![image](https://user-images.githubusercontent.com/9463167/159900761-651205d6-98e5-45d5-bace-c4da94333ca2.png)

#### Button Hierarchy

Many applications have some dependencies in their options, e.g.: you should not run `module A` unless you run also `module B`. This makes it harder for the user to decide which options to use, since they would have to know these dependencies. Instead, we provide an alternative, by building a `Button Hierarchy`!

This consist of a set of logical connections between the buttons and their respective options, so that a user is not able to select the option to run `module B` before selecting `module A`. 

The connections are defined as `logical operations` between `predicates`. 

`Predicates` are blocks contained by `{}`, defined as follows:
```
{variable trigger effect}
```
where:
- `variable` is the `variable name` used when defining the button, e.g.: `FILE_INPUT`;
- `trigger` is a boolean variable which can be `selected/unselected`;
- `effect` is a boolean variable which can be `enable/disable`;

An example would be, <i>enable button when FILE_INPUT is filled </i>:
```
{FILE_INPUT selected enable}
```

`Logical operations` are delimited by `()`, and may contain multiple `predicates`, `logical operands` and even other `logical operations` inside them.

A simple button dependency, without any `logical operands`, can then be written as:
```
Dependency - START_BUTTON - ( {FILE_INPUT selected enable} )
```

which would be translated into <i> START_BUTTON is only active when FILE_INPUT is filled </i>.

A button can depend on multiple other buttons (e.g.: you want to have the `start Application` button only when some options have been set). We can easily chain dependencies by creating `logical operations` with multiple `predicates` and `logical operands`. We have defined the following `logical operands`: `AND`, written as `&&`; and `OR`, written `||`. 

An example of the use of these operations is the following:

Statement - "I want my `start application` button to be on only when the user selects VOICE_INPUT and VOICE_LANGUAGE, or TEXT_INPUT"
```
Dependency - START_BUTTON - ( ( {VOICE_INPUT selected enable} && {VOICE_LANGUAGE selected enable} ) || {TEXT_INPUT selected enable} )
```

Using these `predicates` and `logical operations` you can control the combinations of available options that the user can select.

Finally, you can also set a starting state for the button (enabled/disabled) directly when you create the button. For this, you can change the `initial status` of a button directly in its definition within `right options`, e.g.:
- enabled: `toggleButton "" "Speech-to-text" GOOGLE_INPUT True/False on unticked`
- disabled: `toggleButton "" "Speech-to-text" GOOGLE_INPUT True/False off unticked`

#### Button Options

On final configuration option for the `GUI`, which is used **only if you have `dropdownList` buttons that depend on eachother**, os the configuration of `Button Options`. 

In here you can specify dependencies between entries of a `dropdownList`, and the entries that become available in another. To specify these dependencies, we can define a `OptionList` as follows:
```
OptionList - CHILD_LIST - PARENT_LIST [parent_list_options] [[child_options_based_on_parent_1],[child_options_based_on_parent_2]]
```
where:
- `PARENT_LIST` is the parent `dropdownList` button;
- `CHILD_LIST` is the child (dependent) `dropdownList` button;
- the first list is the list of options for `PARENT_LIST`;
- the second list is a list of lists, where each list is a list of options for `CHILD_LIST` when a particular value is selected for `PARENT_LIST`

For example, lets consider an application like `googleDialog`, where a user can select different languages, but then within each language, can select multiple voices. The list of available voices depends on the language the user selects, so we have two `dropdownList` buttons with dependencies between themselves.

```
OptionList - VOICE_NAME_INPUT - LANGUAGE_SYNTHESIS_INPUT [en-US/it-IT] [[en-US-Wavenet-A/en-US-Wavenet-B/en-US-Wavenet-C/en-US-Wavenet-D/en-US-Wavenet-E/en-US-Wavenet-F/en-US-Wavenet-G/en-US-Wavenet-H/en-US-Wavenet-I/en-US-Wavenet-J],[it-IT-Wavenet-A/it-IT-Wavenet-B/it-IT-Wavenet-C/it-IT-Wavenet-D]]
```

With this dependency defined, we will have different choices for the voice depending on the language:

![image](https://user-images.githubusercontent.com/9463167/159929698-53559825-0e7e-4666-bf19-7792ca325fb3.png)
![image](https://user-images.githubusercontent.com/9463167/159929823-83e67fca-0ed7-483c-8edb-0caa5fdba2a6.png)

<details>
<summary><h4>Example of complete <code>gui_conf.ini</code> file</h4></summary>

```ini
[setup] 
title "Google Dialog" 

[top options] 
ImageName "images/googledialogflow_medium.png"
 
[right options]
fileInput "Google key json file (required):" "" KEY_FILE None on None
textEditBox "Insert the name of your agent:" "" INPUT_BOX None on None
dropdownList "Language of the dialogflow:" "" LANGUAGE_SYNTHESIS_INPUT en-US/it-IT/pt-PT/fr-FR/en-GB on None
toggleButton "" "Speech-to-text" GOOGLE_INPUT True/False on unticked
toggleButton "" "Google dialog" GOOGLE_DIALOG_INPUT True/False off ticked
toggleButton "" "Text-to-speech" GOOGLE_SYNTHESIS_INPUT True/False on unticked
dropdownList "Voice types: " "" VOICE_NAME_INPUT en-US-Wavenet-A/en-US-Wavenet-B/en-US-Wavenet-C/en-US-Wavenet-D/en-US-Wavenet-E/en-US-Wavenet-F/en-US-Wavenet-G/en-US-Wavenet-H/en-US-Wavenet-I/en-US-Wavenet-J on None
audioInput "" "Try your voice!" AUDIO_INPUT ${HOME}/teamcode/appsAway/demos/googleDialog/gui/images/audioicon.png on None

[Button hierarchy]
Dependency - VOICE_NAME_INPUT - ( {GOOGLE_SYNTHESIS_INPUT selected enable} ) 
Dependency - AUDIO_INPUT - ( {GOOGLE_SYNTHESIS_INPUT selected enable} )
Dependency - START_BUTTON - ( {KEY_FILE selected enable} && {INPUT_BOX selected enable} )

[Button Options]
OptionList - VOICE_NAME_INPUT - LANGUAGE_SYNTHESIS_INPUT [en-US/fr-FR/en-GB/pt-PT/it-IT] [[en-US-Wavenet-A/en-US-Wavenet-B/en-US-Wavenet-C/en-US-Wavenet-D/en-US-Wavenet-E/en-US-Wavenet-F/en-US-Wavenet-G/en-US-Wavenet-H/en-US-Wavenet-I/en-US-Wavenet-J],[fr-FR-Wavenet-A/fr-FR-Wavenet-B/fr-FR-Wavenet-C/fr-FR-Wavenet-D],[en-GB-Wavenet-A/en-GB-Wavenet-B/en-GB-Wavenet-C/en-GB-Wavenet-D],[pt-PT-Wavenet-A/pt-PT-Wavenet-B/pt-PT-Wavenet-C/pt-PT-Wavenet-D],[it-IT-Wavenet-A/it-IT-Wavenet-B/it-IT-Wavenet-C/it-IT-Wavenet-D]]

```

</details>

### Setting up `gui` folder

When adding the application to the website, you will be asked to add a `gui` folder. This folder should contain the following files/folders:
- `images` folder - folder containing the images needed by the `GUI` (usually only the image specified in `ImageName` in the `gui_conf.ini`)
- `gui_conf.ini` file

</details>

# Adding your application to Robot-Bazaar

Now that you have your application well defined, either through a `XML` or `YML` files, it's time to add your application to the Robot-Bazaar website!

## Verifying your files

Before we start adding your application to the website, you should first double-check that you have all the required files. If your application is in an `XML` file, then you should be good-to-go, but if you developed your application directly with `YML` files (**recommended**) you should make sure you have the following:
- Your application should **always** have a `main.yml` file containing, at the very least, the `yarpserver` service. Check above to see how to create a `docker swarm` `YML` file;
- If your application is using any type of device (e.g.: microphone, headset, GUI display), you should have a `composeGui.yml` file including all the services using these devices. Check above on how to create a `docker compose` `YML` file;
- If your application is using the `iCub` or `iCub3` robot, you should have a `composeHead.yml` file including all services connected to the robot (e.g.: `yarprobotinterface`, icub cameras, etc). Check above how to create a `docker compose` `YML` file;

Once you are sure these files are set correctly, we can start adding your application to Robot-Bazaar! Don't worry if you made a mistake at any point, we will have a last opportunity to fix any issues before making anything public!

<details>
<summary><h2>Adding your application through Robot-Bazaar</h2></summary>

### Setting up your application on the website

To start this process, you should access [Robot-Bazaar](https://robot-bazaar.iit.it/homepage). The very first step is to login with your github account:

![login_scrnshot](https://user-images.githubusercontent.com/9463167/159508596-0f1693fb-883b-45df-ba3f-811911c2da72.png)

Clicking on the arrow and selecting `Login` will take you to the `Auth0` authentication page. Use your GitHub credentials to complete the login:

![image](https://user-images.githubusercontent.com/9463167/159508764-7996e4b5-f633-4be2-8ec3-2a7cbd40932a.png)

Once you have successfully logged in you should see your GitHub profile picture and username on the website!

Now we can proceed to the applications. Select the `Applications` tab on the left navigation bar:

![applications_scrnshot](https://user-images.githubusercontent.com/9463167/159510046-2c9cd842-3494-49ba-8c06-74e1de846657.png)

This will open the page with all the available applications in Robot-Bazaar! On this page, on the right, you should see the following button (you must be logged in):

![image](https://user-images.githubusercontent.com/9463167/159510472-0386a04f-a5f4-4e82-85bc-bb37fc6feedf.png)

Clicking it will open a form to add your application! The sections denoted with an * are mandatory. Some important aspects:
- When selecting a `Category`, bear in mind that `System` should be used for things like base applications (e.g.: Gazebo, Pytorch, robot startup, etc), while `Application` refers to demos and complete deployments with a concrete purpose (e.g.: speech processing, face recognition demos, etc);
- `Complexity` is an indication of how many steps are required to make the application work, not the amount of work put into it. This is an indication for the user;
- `Dependencies` allows you to add particular dependencies for your application. For example, in a speech application, you might want to add `microphone` as a dependency;
- `Requirements` is a list of the necessary steps taken before launching the application. For example, if you are using the robot, it might be necessary that the robot motors are on;
- `Available Platforms` indicates where this application can be used. You can specify one or both, depending on whether your applications runs only on the robots, only on a simulator/laptop, or in both situations;
- `Compatible Robots` indicates which robots allow the deployment of your application. Please keep in mind that the first versions of the iCub (with a `pc104` head) don't support `docker` running on the head;
- `Available file formats` indicates whether you want to submit your application in an `XML` or `YML` file. All `XML` files are automatically converted into the corresponding `YML` files on the server, however you should keep in mind that this might not be 100% accurate for more complex applications (particularly in relation to the modules that require `GUI` to run);
- You can upload some files to show for your application (e.g.: screenshots of the application running), and also some images explaining the architecture (both are optional);

Once these steps are completed, the user can select `Next` to proceed to the next page of the form. In this page we will fill some data regarding the setup of the application within [appsAway repository](https://github.com/icub-tech-iit/appsAway):
- GitHub folder name: this will be the name that will be given to your application folder within appsAway. You should make sure you don't use the same name as other demos - if this happens, look into the [demos](https://github.com/icub-tech-iit/appsAway/tree/master/demos) folder to check if it already exists;
- Upload your files: Here you can upload all the necessary files for your application:
  - If you selected `YML` in the previous page, you will be asked to submit the `swarm` (`main.yml`) and the two `compose` (`composeHead.yml` and `composeGui.yml`) files, of which only the `main.yml` is mandatory;
  - If you selected `XML` in the previous page, you will be asked to submit the `XML` file. Additionally, you will have to specify the images used for the application (mandatory);
  - in `Folders Files` you should submit the GUI folder (containing the `gui_conf.ini`, mandatory, and an image of your application), and any assets that are required by your application inside an `assets` folder (optional);

If you select both `Robot` and `Laptop` on the platforms, you will have to do this twice - **make sure you use a different, representative name for the GitHub folder!** (e.g.: `myAppGazebo` if on the `Laptop`).

Once these steps are completed, you can click `Next`. This will take you to a final confirmation page where you can verify all your submissions and fix any mistakes you see, before finally clicking `Save`. One you press `Save`, a message will appear saying your app was successfully saved, and it will be online as soon as we evaluate it!

### Evaluating and submitting the application

Now that you have submitted your application on Robot-Bazaar, two `pull-requests` will be opened in `appsAway` to evaluate and, if need be, change something in the application before we can add it to the database of applications available. To check on the status, you can check the available [`pull-requests`](https://github.com/icub-tech-iit/appsAway/pulls). You will also be tagged in the `pull-request`, so you can instead check your notifications on GitHub. **Note:** The pull-requests can take up to 5 minutes to be opened.

The `pull-requests` will tackle different things:
- A first `pull-request` will handle the information to be displayed in Robot-Bazaar, and will be named `Adding user changes into the website`. This will add the information you already submitted, plus some pre-generated text for guiding the users to run the application. Once this PR is merged, you can introduce further changes directly on the website, including explanation text and/or descriptions of the application;
- A second `pull-request` will handle the application files to be added to appsAway, and will be named `Adding new applications to the website`. This will add the `YML` files to the demo folder with the name you specified when adding the application, in the `demos` folder within appsAway repository. If you added your application using `XML` files, this is the right time to check if the files were converted correctly, and change any possible mistakes;

These `pull-requests` are then reviewed by our team and merged if no issues are found. The application will then be available on the website! **Note:** resetting the database is usually performed at midnight UCT.

</details>


