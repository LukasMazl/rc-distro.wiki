# Overview

This repository includes Rc Linux distribution targeted to RaspPi 4. Mainly, this section is the outcome of [Coursera`s course.](https://www.coursera.org/learn/linux-embedded-systems-topics-projects)

For the final project proposal, I want to create a Linux distribution that will help me control a 3D-printed RC car. For controlling RC, a one servo motor and RC car engine are used (controlled over PWM). Wireless control will be provided by an access point created by the Raspberry Pi board on the RC car.

## System requirements

1. The System shall boot during 1-2 minute 
2. The System shall be accessible via Wifi
3. The system might be compiled with RT_PREEMPT

## Block scheme

   ![](https://github.com/LukasMazl/rc-distro/blob/main/img/block.svg)

# Target Build System

I selected the Yocto build system for this project because I have little experience with it.

# Hardware Platform
The selected hardware platform is Raspberry Pi [https://www.raspberrypi.com/products/raspberry-pi-4-model-b/].

# Other hardware
For the RC car, it was important to find a powerful engine and strong servo motor.

   1. As a servo motor which controls the car's direction SA-1258TG motor was selected.
   2. I have selected QuicRun Brushed 540 40T as a car engine.
   3. The car engine needs a regulator to run. For this reason, I used QuicRun 1060 V2.
   4. RC car model (I have selected this one https://www.printables.com/cs/model/472530-yet-another-rc-car-chassis) **
   5. Raspberry requires at least 3,3V for running (5V if you need USB and HDMI), but the engine/regulator requires about 12V. Therefore, I have to use two separate power modules. For the engine/regulator, I used a 12V 3S Li-Po battery. The servo motor for direction control requires at least 5V. Four AA batteries (5V) are used to power Raspberry Pi. For power in the development and testing phase, I plan to use a USB-C power supply cable included in the Raspberry Pi box.

** **Notes**: 
    1. As a demo, I want to show only this project's electronic and software parts.
    2. In the future I plan to use just one Li-Po battery connected to a voltage regulator which will power the engine, servo motor and RaspberryPi. I am taking this project as proof of concept for the software part.

# Open source projects
Because I want to connect to the Linux system wirelessly, I installed an OpenSSH server on it. Other open-source projects, including OpenSSH, are listed below:

  1. OpenSSH server and client https://github.com/openssh/openssh-portable
  2. Python libraries:
        1. Flask - For making a web API (https://github.com/pallets/flask)

This section is still open because I am unsure if it is enough.

# Other content
This project does not use any other project and does not contain any resources from courses. Everything published in this project was written while absolving the course.

# Source Code Organization
The source is divided into three separate repositories.
   1. Central repository, which includes links to git submodules. https://github.com/LukasMazl/rc-distro
   2. Yocto distribution - https://github.com/LukasMazl/rc-distro-yocto
   3. Application layer - https://github.com/LukasMazl/rc-distro-app-layer

# Team members
It is very sad actually, but I have to work on the project alone, soo..
   
  1. Lukas Mazl (Only member, implementing the OS part, application layer part.. The alone guy).

# Schedule Page
https://github.com/users/LukasMazl/projects/1/views/1?groupedBy%5BcolumnId%5D=67003940
 

 