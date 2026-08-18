# Overview

This page provide's an overview of Benjamin Lappinga's contribution to the AESD Final Project
# Video Outline

See [Video Link](https://youtu.be/pzw5-rgzS0Y)

The video demonstrates:
- Hardware setup
- Initialization of game on boot
- Functionality of game
    

# Challenges

My most difficult challenge when implementing this project were:
- OLED Device Driver: Learning to work with actual hardware over i2c and probing it on driver initialization was difficult. This required probing via i2c and sending a specific set of commands to the display to initialize the panel.
- Threading in kernel space: While similar to pthreads, learning the new syntax and thread management of kthreads was a learning curve that I didn't account for
- Buildroot configuration: The minimal configuration for the raspberry pi 5 provided by buildroot includes very few options. Learning how to port over a config.txt via the overlay and also enable the correct kernel modules for i2c ended up taking significantly more time than expected.

# Lessons Learned

The most important topics I learned from this project were:
- Interfacing with real hardware in kernel space: Prior to doing this project, I only knew the basics of creating Linux drivers from prior assignments. Writing two drivers that interact via the Pi's IO from scratch helped further familiarize myself with the workflow of writing drivers.
- Device Trees: I knew conceptually what device trees were, but even having to write some simple DTS overlays proved challenging and rewarding. It helped clarify how hardware works in the Linux kernel space
- Buildroot: While the prior assignments helped me learn the buildroot workflow, actually having to implement a functional image on real hardware made me significantly more comfortable with the tooling than I was before.
