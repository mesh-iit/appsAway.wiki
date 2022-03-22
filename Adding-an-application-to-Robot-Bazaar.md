# Introduction

You can add your own demo or application to [Robot-Bazaar](https://robot-bazaar.iit.it/homepage)!

In this page we will describe all the necessary steps to create your own demo/application, your docker image, and how to add it to the website and RAPID deployment system. 

# Creating your own application

There are two main methods for adding your application to the `Robot-Bazaar` website: using an already existing `XML` file (common for `iCub` applications), or you can define your own `YML` files.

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
