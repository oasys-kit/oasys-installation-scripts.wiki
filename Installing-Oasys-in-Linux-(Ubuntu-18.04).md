## 1) Be sure that you have git in your system: 

* git: Test: enter the command git:
```
git
usage: git [--version] [--help] [-C <path>] [-c name=value]
...
```
to install (linux debian+ubuntu): 
```
sudo apt-get update
sudo apt-get install git 
```

## 2) Download the installation scripts into a new directory where oasys is going to be installed (example /home/`<user>`/OASYS_ENV):
 
```
cd ~
git clone https://github.com/oasys-kit/oasys-installation-scripts OASYS_ENV
```

## 3) Remove any previous Miniconda-based installation of Oasys: 

```
rm -fR ~/miniconda3
```

## 4) Some dependencies needed by some packages require administrator privileges to install. To install in linux (debian+ubuntu):

```
cd ./OASYS_ENV/Release_1.2/Linux
./prepare_installation_VE.sh
```
Answer yes to all questions. 

## 5) Launch the installation script (cross fingers and go for a coffee):
```
./install_oasys1_VE.sh
```

## 6) Start oasys:

```
./start_oasys_VE.sh
```

## 7) Install the oasys applications (ShadowOui, etc.)
From the oasys application, install the Add-ons. 

## 8) Create Desktop Application
To make Oasys easier to launch, and available as an application, run the following command:

```
sudo ./create_desktop_application_VE.sh
```

Oasys will appear in the list of applications as follow:

[[images/ubuntu1.png]]

and could be added to the Favorites:

[[images/ubuntu2.png]]