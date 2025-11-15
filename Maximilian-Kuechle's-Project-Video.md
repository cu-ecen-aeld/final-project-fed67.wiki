# Overview
I did everything in the Project.

# Video Outline
See [Final Project Video]( https://youtu.be/ABmF3J-7lCU )

The Video shows the following:
- Showing the DS18B20 temperature sensor
- Showing the whole setup
- Connecting to the Raspberry Pi TCP server using the GUI
- Enable the CRC Check
- Reading the temperature
- Verify the communication is happening through a oscilloscope
- Verify the temperature of the sensor is correct

# Challenges
The most difficult challanges were:
- Setup Yocto for the raspberry
- Implementing the 1-Wire communication. Especially configuring the 1-Wire pin as Pull-Up
- Mating the timing contraints of the 1-Wire protocol of the sensor DS18B20 sensor
- Graph plotting using QT

# Lessons Learned
The most important topics I learned from this project were:
- Setting up Yocto
- Debugging a kernel driver
- Analyzing the 1-Wire communication on the electrical level
- Creating a new device in the device tree and load its driver
- Writing a driver in linux
