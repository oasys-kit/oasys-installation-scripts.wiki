## 1) Be sure that you have git in your system: 

Test: enter the command git:
```
git
usage: git [--version] [--help] [-C <path>] [-c name=value]
...
```
to install (linux Debian/Ubuntu 18.04): 
```
sudo apt-get update
sudo apt-get install git 
```

to install (linux RedHat7/CentOS7): 
```
sudo yum update
sudo yum install git 
```

## 2) Download the installation scripts 

Download the installation scripts into a new directory where oasys is going to be installed (example /home/`<user>`/oasys-scripts):
 
```
cd ~
git clone https://github.com/oasys-kit/oasys-installation-scripts oasys-scripts
```

## 3) Prepare the installation process:

```
cd ~/oasys-scripts/Linux

sudo ./prepare_installation.sh
```

Answer no to "Update apt/yum" and "Install Git" if you completed the step **#1**. Answer the default to all the other questions. 

## 4) Launch the installation script:
```
./install_oasys.sh
```

If the procedure is correctly executed, Oasys should appear. Click the button "Add-Ons" in the initial form and install the required Add-ons.

## 5) Start Oasys:

To make Oasys easier to launch, and available as an application, the procedure created a Desktop application.

In Ubuntu Oasys will appear in the list of applications as follow:

[[images/ubuntu1.png]]

In CentOS Oasys will appear in the "Other" Applications as follow:

![centos1](https://user-images.githubusercontent.com/6713598/71938059-d901df00-3173-11ea-8fbb-29cb8ad83ba5.png)