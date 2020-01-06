## 1) Install Miniconda3 in your user home directory: 

download end execute the file: https://repo.continuum.io/miniconda/Miniconda3-4.7.12.1-Linux-x86_64.sh

The file is an executable, but the download process could remove this attribute. In case, restore it with the following command:

```
cd ~/Downloads/
chmod +x ./Miniconda3-4.7.12.1-Linux-x86_64.sh
```

## 2) Install pre-requisites and Oasys in Miniconda 
 
```
cd ~/Miniconda3/bin

python -m pip install numpy --upgrade
python -m pip install scipy --upgrade
python -m pip install matplotlib --upgrade

conda install -c conda-forge xraylib=3.3.0

python -m pip install oasys1
```

## 3) Launch the application
From a Terminal, run the following command:

```
~/Miniconda3/bin/python -m oasys.canvas
```

## 4) Install the oasys applications (ShadowOui, etc.)
From the oasys application, install the Add-ons. 
