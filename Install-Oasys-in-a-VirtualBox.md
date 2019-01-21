You can run Oasys by running virtualbox in your computer (of any type) and load all Oasys necessary modules bundled into a virtual linux system. This needs to install Oracle VirtualBox in your machine, and download and load the Oasys box in it. This is working for all machines (Windows, Mac and Linux), but it has special interest for users that want to run Oasys in Windows, because the native Oasys and dependences are not yet ready for Windows. 

Please follow these steps: 

Install VirtualBox
==================
Install Oracle VirtualBox from https://www.virtualbox.org/wiki/Downloads

Install Ubuntu 18.04 LTS
====================
Install Ubuntu from http://releases.ubuntu.com/18.04/
At the end of the installation, check the system for updates and update all the suggested applications/libraries.
Open a terminal and type: 
```
sudo apt-get update
```

Install Oasys
========================
Follow the instructions for Linux installation in this Wiki: https://github.com/oasys-kit/oasys-installation-scripts/wiki/Installing-Oasys-in-Linux-(debian-ubuntu)
 