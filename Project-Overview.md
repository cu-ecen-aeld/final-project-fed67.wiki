# Overview
The Project is a control unit for a themperature sensor (DS18B20). 
The sensor send the themperature data to a Raspberry Pi, which processes it and sends the data to an external device.
The system uses a Linux kernel module to interface with the sensor. Then a daemon is used to trigger reading from the sensor, processes the data and sends the data to the host.


The kernel and the daemon code is also tested using unit tests. The test framework for the kernel is KUnit.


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
- Test frameworks for the kernel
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



The project sources are [here](https://github.com/cu-ecen-aeld/final-project-fed67) . \
All components are stored in a single repository.

# Group Overview

fed67

# Schedule Page
The project schedule is [here](https://github.com/users/fed67/projects/1) .