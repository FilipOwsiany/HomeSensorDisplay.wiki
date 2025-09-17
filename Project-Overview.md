# Overview

The goal of this project is to create a custom image using Yocto, on which the application will run. The application will provide a graphical user interface (GUI) for displaying data from remote sensors. These sensors are based on ESP32 microcontrollers and measure temperature, humidity, and pressure. The backend acts as a server and an intermediate layer in the hierarchy, while the application serves as a client. The sensors send data to the backend via a REST API, and the application also communicates with the backend through the same REST API to retrieve and display the data. The GUI application, running on a Raspberry Pi, will additionally support automatic screen management — it will go to sleep and wake up depending on motion detection. This application will serve as an additional user interface alongside the existing website frontend.

<img width="1229" height="783" alt="image" src="https://github.com/user-attachments/assets/815428b2-1e0e-43a8-ac2e-93114bac72f5" />

# Target Build System
The project will use Yocto as the target build system.

# Hardware Platform
* Raspberry Pi 5 (https://www.raspberrypi.com/products/raspberry-pi-5/)
* Raspberry Pi Touch Display 2 (https://www.raspberrypi.com/products/touch-display-2/)
* PIR HC-SR501 motion detector (https://botland.store/motion-sensors/1655-pir-hc-sr501-motion-detector-green-justpi-5903351241359.html)
* Self-developed remote sensor (https://github.com/FilipOwsiany/ESP32_HomeSensor)

# Open Source Projects Used
* meta-raspberrypi (https://github.com/agherzan/meta-raspberrypi)
* meta-openembedded (https://github.com/openembedded/meta-openembedded)
* lvgl (https://github.com/lvgl/lvgl)

# Previously Discussed Content
For this project, I am planning to use scripts related to Yocto assignments.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

# Team project members:
TBD: list members. List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.
