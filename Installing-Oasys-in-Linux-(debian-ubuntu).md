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

## 3) Remove or rename any previous Miniconda-based installation of Oasys: 

```
rm -fR ~/miniconda3
```

or

```
mv ~/miniconda3 ~/miniconda3_OLD
```

## 3) Some dependencies needed by some packages require administrator privileges to install. To install in linux (debian+ubuntu):

```
cd ./OASYS_ENV/Release_1.1/VirtualEnvironment
./prepare_installation_VE.sh
```
Answer yes to all questions. 

## 4) Launch the installation script (cross fingers and go for a coffee):
```
./install_oasys1_VE.sh
```

## 5) Start oasys:

```
cd ../..
./start_oasys_VE.sh
```


## 6) Install the oasys applications (ShadowOui, etc.)
From the oasys application, install the Add-ons. 
Alternatively, but discouraged, it is possible to install them with pip:
```
source ~/oasys1env/bin/activate start

python -m pip install OASYS1-ShadowOui --upgrade
python -m pip install OASYS1-XOPPY --upgrade
python -m pip install OASYS1-XRayServer --upgrade
python -m pip install OASYS1-SRW --upgrade
```