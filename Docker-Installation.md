<img align="left" width="120" src="https://www.docker.com/wp-content/uploads/2022/03/Moby-logo.png"> 

# Introduction

<br />
Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly

This page is meant to be used by users as a guideline to install and configure Docker on a machine. 

You can download and install Docker on multiple platforms. Refer to the following section and choose the best installation path for you.

## Installation


<img align="left" width="40" src="https://docs.docker.com/images/linux_48.svg"> 

### Install Docker Desktop on Linux

<br />


Please follow the [official Ubuntu instructions](https://docs.docker.com/engine/install/ubuntu/) to proceed with the installation. Installation on other distributions can be found in the following [link](https://docs.docker.com/engine/install/).

X11 (X Windows System) is the **GUI environment in Unix operating systems**. Since it's a native Linux platform we don't need to install **xQuartz** or **XLaunch** as Linux already has it. We only need to run this command:

`docker run --rm -e DISPLAY -v ${XAUTHORITY}:/root/.Xauthority -v /tmp/.X11-unix:/tmp/.X11-unix gns3/xeyes`

 You should now see some **rolling eyes** 🤞🏼
    
<p align="center">
<img src="https://i.stack.imgur.com/B9vIw.png" alt="drawing" width="100"/>
</p>

Note: if you have `Xubuntu`, you might need to additionally run the following command: `xhost local:root`

<img align="left" width="40" src="https://docs.docker.com/images/apple_48.svg"> 

### Install Docker Desktop on Mac
<br />

A native application using the **macOS** **sandbox** security model which delivers all Docker tools to your Mac.


Please follow the [official instructions](https://docs.docker.com/docker-for-mac/install/) to proceed with the installation.

In order to enable GUI rendering from the docker to your host machine you will need to complete these **simple extra steps**:

1. **Install Xquartz** ([homebrew](https://brew.sh/) required) 

   `brew install --cask xquartz`

2. **Setup Xquartz**

    Once installed, **logout** and **log back in**, and add special flag to Xquartz: 

    `open -a Xquartz` and open up the preferences from the top menu and go to the last tab, **security**. There you need to make sure the **allow connections from network clients** is checked **on** as shown below. 


<p align="center">
<img src="https://miro.medium.com/max/700/1*zMO-bPar1Z1AUUH-O2WBfw.png" alt="drawing" width="400"/>
</p>


3. **bidirectional streams**

Our end goal is to create a connection between the `docker container` that runs a graphical application and the `X window system` on our OS X host operating system. We can do this in two ways. Either use Socat or xhost. We had success in using any of these methods. 

  * **Use Socat**

The first thing we need is **socat**, a unix tool that creates two bidirectional streams between two endpoints.

    brew install socat

    socat TCP-LISTEN:6000,reuseaddr,fork UNIX-CLIENT:\"$DISPLAY\"

  * **Use xhost**

The **xhost** program is used to add and delete host names or user names to the list allowed to make connections to the X server. In the case of hosts, this provides a rudimentary form of privacy control and security.
 
    ipconfig getifaddr en0 (use **en1** for **wired** connections or **en0** for **wi-fi** connections )
    
    xhost + YOUR_IP_ADDR

4. **Test it out** 
 
    `docker run --rm -e DISPLAY=YOUR_IP_ADDR:0 -v /tmp/.X11-unix:/tmp/.X11-unix gns3/xeyes`
    
    You should now see some **rolling eyes** 🤞🏼
    
<p align="center">
<img src="https://i.stack.imgur.com/B9vIw.png" alt="drawing" width="100"/>
</p>

<img align="left" width="40" src="https://docs.docker.com/images/windows_48.svg"> 

### Install Docker Desktop on Windows
<br />

A native **Windows** application which delivers all Docker tools to your Windows computer.

Please follow the [official instructions](https://docs.docker.com/docker-for-windows/install/) to proceed with the installation.

If you get any errors during the installation, just look at this file: 
[Troubleshooting when installing Docker on Windows.pdf](https://github.com/icub-tech-iit/appsAway/files/8632631/Troubleshooting.when.installing.Docker.on.Windows.pdf)

In order to enable GUI rendering from the docker to your host machine you will need to complete these **simple extra steps**:

1. **Install VcXsrv Windows X Server** 

    Download xServer from this [link](https://sourceforge.net/projects/vcxsrv/) and **Install & start XLaunch** with usual Windows setup (a.k.a. next next) until you get to **Extra Settings**. Check all options as below and finish configuration. It's important to disable access control. Otherwise, the request from Docker will be rejected.


<p align="center">
<img src="https://cuneyt.aliustaoglu.biz/en/content/images/2018/11/xlaunch.png" width="400"/>
</p>

2. **Test it out** 
    
    To test it out, find your **IP address** and enter the following command: 

    `docker run -e DISPLAY=YOUR_IP_ADDR:0 gns3/xeyes`
    

    You should now see some **rolling eyes** (🤞🏼)
    
<p align="center">
<img src="https://i.stack.imgur.com/B9vIw.png" alt="drawing" width="100"/>
</p>


### 👨🏻‍💻 Maintainers
This page is maintained by:

| | |
|:---:|:---:|
| [<img src="https://github.com/vtikha.png" width="40">](https://github.com/vtikha) | [@vtikha](https://github.com/vtikha) |