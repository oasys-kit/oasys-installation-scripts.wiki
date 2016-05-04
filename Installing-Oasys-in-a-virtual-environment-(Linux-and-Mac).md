## 1) Be sure that you have installed in your system: 

* python3 (version >= 3.3). Test: enter the command python3: 

```
python3
Python 3.4.0 (default, Jun 19 2015, 14:20:21) 
[GCC 4.8.2] on linux
Type "help", "copyright", "credits" or "license" for more information.`
```

* pyqt: Test: inside python, enter:
```
>>> import PyQt4
>>> exit()
```
to install (linux debian+ubuntu): 
```
sudo apt-get install python3-pyqt4
```

* pip: Test: enter the command  pip3:
```
pip3

Usage:   
  pip <command> [options]
 ...
```
to install (linux debian+ubuntu): 
```
sudo apt-get install python3-pip
sudo pip3 install pip --upgrade
```
* virtualenv: Test: enter the command virtualenv:
```
virtualenv
You must provide a DEST_DIR
Usage: virtualenv [OPTIONS] DEST_DIR
...
```
to install (linux debian+ubuntu):
```
sudo pip3 install virtualenv
```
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

* other prerequisites

for matplolib (linux debian+ubuntu): 
```
sudo apt-get install libfreetype6-dev
```
for scipy (linux debian+ubuntu):     
```
sudo apt-get install libblas-dev liblapack-dev libatlas-base-dev gfortran
```
for xraylib (linux debian+ubuntu):     
```
sudo apt-get install swig
```
for PyMca (linux debian+ubuntu):
```
sudo apt-get update
sudo apt-get install build-essential libgl1-mesa-dev libglu1-mesa-dev
```

## 2) Download the installation scripts into a new directory where oasys is going to be installed (example OASYS_VE): 
```
git clone https://github.com/srio/oasys-installation-scripts OASYS_VE
```
## 3) Launch the installation script (cross fingers and go for a coffee):
```
cd ./OASYS_VE
./install_oasys_using_virtual_environment.sh
```

## 4) Start oasys:
````
./start_oasys.sh
```
Hope that it works. If not, continue reading.


## 5) Update Oasys
From time to time, or at developers' request you can update Oasys (in fact it deletes and reinstall only the basic Oasys components: oasys1, shadowOui, srxraylib and shadow3):
```
./update_oasys.sh
```

## 6) Troubleshooting

Try this: 
```
source ./oasys1env/bin/activate
python test_import_all.py
```

If it fails to import something, it will tell you where to go. Try to do the installation manually. For example, I got: 

```
(oasys1env)chac:~/Oasys/OASYS_VE % python test_import_all.py
numpy version: 1.9.2
scipy version: 0.16.0
Traceback (most recent call last):
  File "test_import_all.py", line 10, in <module>
    import bottlechest
  File "/users/srio/Oasys/OASYS_VE/oasys1env/lib/python3.4/site-packages/Bottlechest-0.7.2_dev-py3.4-linux-x86_64.egg/bottlechest/__init__.py", line 13, in <module>
    from . import func
  File "/users/srio/Oasys/OASYS_VE/oasys1env/lib/python3.4/site-packages/Bottlechest-0.7.2_dev-py3.4-linux-x86_64.egg/bottlechest/func.py", line 3, in <module>
    from .ss import *
  File "__init__.pxd", line 155, in init ss (bottlechest/src/func/64bit/ss.c:15156)
ValueError: numpy.dtype has the wrong size, try recompiling
(oasys1env)chac:~/Oasys/OASYS_VE % 
```

and I did: 

```
cd bottlechest
rm -rf build
python setup.py build
...
python setup.py install
cd ..
python
>>>import bottlechest
>>>exit()
```
Proceed in this way with all packages that present problems. Curiously, if I repeat the manually the commands in the installation script, the problems are sometimes fixed. 
Try again:
```
python test_import_all.py