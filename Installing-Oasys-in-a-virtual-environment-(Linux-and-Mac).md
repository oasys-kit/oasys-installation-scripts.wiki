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

## 2) Download the installation scripts into a new directory where oasys is going to be installed (example /home/`<user>`/OASYS_VE):
 
```
cd ~
git clone https://github.com/srio/oasys-installation-scripts OASYS_VE
```

## 3) Some dependencies needed by some packages require administrator privileges to install. To install in linux (debian+ubuntu):

```
cd ./OASYS_VE/Release\ 1.0/
./prepare_installation.sh
```

## 4) Launch the installation script (cross fingers and go for a coffee):
```
./install_oasys1_using_virtual_environment.sh
```

## 5) Start oasys:
````
./start_oasys.sh
```
Hope that it works. If not, continue reading.

## 6) Troubleshooting

Try this: 
```
source ./oasys1env/bin/activate
python test_import_all.py
```

If it fails to import something, it will tell you where to go. Try to do the installation manually until no more errors appear.  


## 7) If wanted, create a desktop icon to start Oasys. In linux (Oasys+Ubuntu):
```
cd ..
sudo ./create_desktop_application.sh
```

## 8) Update Oasys
From time to time, or at developers' request you can update Oasys (in fact it deletes and reinstall only the basic Oasys components: oasys1, srxraylib and shadow3):
```
cd ./Developers
./update_oasys.sh
```
