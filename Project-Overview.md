# Overview
This project aims to be a fully custom snake game using tact switches and an i2c-based OLED

## Components

### Raspberry Pi 5
- Target compute platform
- Tracks snake position, size, and location of next piece of food in userspace.
- Handles interfacing with buttons and the display via custom device drivers.

### Dpad Subsystem
- To control the snake
- Four tact switches represent directions up, down, left, and right
- Each button will interface with the Pi via a dedicated GPIO pin
- For simplicity, a device driver will abstract this into a simple 5 state system (up, down, left, right, and none)

### Display Subsystem
- 0.96 inch SSD1306 OLED display
- Uses i2c to interface with the display.
- Updates with the current game state regularly

![Block Diagram](./images/block_diagram.jpg)

## Motivation
This project aims to focus more on the device driver aspect of the specialization. A snake game is a fun interactive demo that can showcase that functionality. It also acts as a demo piece of a userspace application interfacing with multiple I/O drivers and producing results based that data.



# Target Build System
This project will be using buildroot

# Hardware Platform
The target platform is a Raspberry Pi 5 I have already sourced.

# Open Source Projects Used
N/A

# Previously Discussed Content
The drivers will be derived from the aesdchar driver work in ECEA 5306

# New Content
I plan to use this opportunity to work with hardware via i2c/gpio. I also want to work with timers and threading in kernel space.
# Shared Material
N/A

# Source Code Organization
Buildroot Repository will be hosted at [Final Project Buildroot Repo](https://github.com/cu-ecen-aeld/final-project-BrawlPaul)

Snake game and drivers will be hosted in in a repository at [Final Project Drivers + Game Repo](https://github.com/BrawlPaul/ECEA-5307-FinalProject)

# Schedule Page
[Schedule Page](https://github.com/users/BrawlPaul/projects/1/views/1)



