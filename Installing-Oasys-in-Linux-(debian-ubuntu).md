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

## 3) Some dependencies needed by some packages require administrator privileges to install. To install in linux (debian+ubuntu):

```
cd ./OASYS_ENV/Release\ 1.0/
./prepare_installation.sh
```
Answer all questions. Approve the license. Confirm the installation directory of miniconda (~/miniconda3). Accept to prepend the Miniconda3 install location to PATH in ~/.bashrc (you may delete it manually afterwards).
Then:
```
source ~/.bashrc
```

## 4) Launch the installation script (cross fingers and go for a coffee):
```
./install_oasys1.sh
```

## 5) Start oasys:

```
cd ..
./start_oasys.sh
```


## 6) Install the oasys applications (ShadowOui, etc.)
From the oasys application, install the Add-ons. 
Alternatively, but discouraged, it is possible to install them with pip:
```
~/miniconda3/bin/python3 -m pip install OASYS1-ShadowOui --upgrade
~/miniconda3/bin/python3 -m pip install OASYS1-XOPPY --upgrade
~/miniconda3/bin/python3 -m pip install OASYS1-WISE --upgrade
~/miniconda3/bin/python3 -m pip install OASYS1-XRayServer --upgrade

