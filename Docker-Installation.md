## ℹ Introduction

This page is meant to be used by users as a guideline to install and configure Docker on a machine. 
You can download and install Docker on multiple platforms. Refer to the following section and choose the best installation path for you.

## 🛠 Installation
### <img src="https://docs.docker.com/images/linux_48.svg"/> Install Docker Desktop on Linux 

Please follow the [official Ubuntu instructions](https://docs.docker.com/engine/install/ubuntu/) to proceed with the installation. Installation on other distributions can be found [here](https://docs.docker.com/engine/install/)
 
### <img src="https://docs.docker.com/images/apple_48.svg"/> Install Docker Desktop on Mac
A native application using the **macOS** **sandbox** security model which delivers all Docker tools to your Mac.


Please follow the [official instructions](https://docs.docker.com/docker-for-mac/install/) to proceed with the installation.

In order to enable GUI rendering from the docker to your host machine you will need to complete these **simple extra steps**:

1. **Install socat** ([homebrew](https://brew.sh/) required) 

    The first thing we need is **socat**, a unix tool that creates two bidirectional streams between two endpoints. Our end goal is to create a connection between the docker container that runs a graphical application and the X window system on our OS X host operating system. 

    `brew install socat`

    to launch **socat** please use the following command:
    
    `socat TCP-LISTEN:6000,reuseaddr,fork UNIX-CLIENT:\"$DISPLAY\"`

2. **Install Xquartz** 

   `brew install --cask xquartz`

3. **Setup Xquartz**

    Once installed, **logout** and **log back in**, and add special flag to Xquartz: 

    `open -a Xquartz` and open up the preferences from the top menu and go to the last tab, **security**. There you need to make sure the **allow connections from network clients** is checked **on** as shown below. 

<p align="center">
<img src="https://miro.medium.com/max/700/1*zMO-bPar1Z1AUUH-O2WBfw.png" alt="drawing" width="400"/>
</p>

4. **Test it out** 
    To test it out, find your **IP address** and enter the following command: 

    `docker run -e DISPLAY=**YOUR_IP_ADDR**:0 gns3/xeyes`
    
    You should now see some **rolling eyes** (hopefully 😄 )
    
<p align="center">
<img src="https://i.stack.imgur.com/B9vIw.png" alt="drawing" width="200"/>
</p>

### <img src="https://docs.docker.com/images/windows_48.svg"/> Install Docker Desktop on Windows
A native **Windows** application which delivers all Docker tools to your Windows computer.

Please follow the [official instructions](https://docs.docker.com/docker-for-windows/install/) to proceed with the installation.



### 👨🏻‍💻 Maintainers
This repository is maintained by:

| | |
|:---:|:---:|
| [<img src="https://github.com/vtikha.png" width="40">](https://github.com/vtikha) | [@vtikha](https://github.com/vtikha) |