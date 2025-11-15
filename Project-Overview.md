# Overview
The Project is a control unit for a temperature sensor (DS18B20). 
The sensor send the temperature data to a Raspberry Pi, which processes it and sends the data to an external device.
The system uses a Linux kernel module to interface with the sensor. Then a daemon is used to trigger reading from the sensor, processes the data and sends the data to the host.  
For the external host there is a Python software written in QT to visualize the read temperatures and to do the network communication with the Raspberry Pi. 


The Project has the following **architecture**:
![Project Architecture drawio](https://github.com/user-attachments/assets/53045d79-9e91-48c0-9cfd-63eb37118312)


# Target Build System
As build system yocto is used. The hardware platform is the Raspberry Pi 3B.

# Open Source Projects Used
- Yocto
- Yocto layers: openembedded and meta-raspberry-pi
- Raspberry Pi
- KUnit test framework

# Previously Discussed Content
- Kernel Modules
- Daemons
- Communication

# New Content
- sensors
- 1-Wire comunication protocol
- driver implementation
- Linux device tree
- Interacting with a device specified in the device tree

# Shared Material
I do not plan to use source code from the previous courses.


# Source Code Organization
The project forlder has the following structure:
- poky
- meta-openembedded
- meta-raspberrypi
- additional-layers/recipes-demon
- additional-layers/recipes-onewire
- client-software

The directories contains the following code:
- *poky*: Yocto sources
- *meta-openembedded*, *meta-raspberrypi*: additional layers required for the raspberry pi and the graphical user inteface
- *additional-layers/recipes-demon*: the receipe for the demon on the raspberry
- *additional-layers/recipes-onewire*: the receipe for the onewire driver and the device tree overlay
- *client-software*: the interacting software on the external host to communicate with the embedded device

The project sources are [here](https://github.com/cu-ecen-aeld/final-project-fed67) . \
All components are stored in a single repository.

# Student Video Demos
[Video Wiki]( https://github.com/cu-ecen-aeld/final-project-fed67/wiki/Maximilian-Kuechle's-Project-Video )

# Group Overview

fed67

# Schedule Page
The project schedule is [here](https://github.com/users/fed67/projects/1) .