

Oasys is now available under Windows 10. Please find here the instructions to install it using the miniconda environment. 

Install miniconda3 (64 bits)
============================
From the anaconda web site, download the file https://repo.continuum.io/miniconda/Miniconda3-4.7.12.1-Windows-x86_64.exe and install it (right click on the downloaded file and "Run as administrator"). Change the installation to directory C:\miniconda3 (keep other options as recommended). If you are not administrator, you can install it in your User space, in a folder like: C:\Users\<user name>\miniconda3.

Open command prompt terminal: in your Windows menu, Start->Command-Prompt, or at window search, type "cmd".

All the actions needed and the launch of Oasys will be done from this command terminal. Enter:

```
c:\miniconda3\Scripts\activate.bat
```

Install Oasys
==============
Run in the command terminal: 

```
pip install pip --upgrade

conda install -c conda-forge xraylib=3.3.0

pip install oasys1
```

After that, you should be able to start Oasys (without add-ons) from the command line: 
```
python -m oasys.canvas -l4 --force-discovery
```

Install Add-Ons
===============
In the OASYS menu, select Options->Add-ons. Do not install X-ray Server (not yet working).

Get an icon
===========

You can create a shortcut in your desktop (Right click->New->Create shortcut), then edit parameters (Right click->Properties), enter the target: 
```
c:\miniconda3\Scripts\activate.bat & python -m oasys.canvas
```
You can also "Change icon" to the Oasys icon by downloading: https://github.com/oasys-kit/oasys-installation-scripts/blob/master/oasys.ico or use what picture you like for the icon.

Notes
=====

- High DPI displays may cause some problem to run Oasys. The solution is to override high DPI scaling behavior for the python executable of your Miniconda installation:


1. Right-click ```c:\miniconda3\python.exe``` and select "Properties"
2. In the Compatibility tab, Click "Change high DPI settings"
3. Check "Override high DPI scaling behavior" and select "System (Enhanced)"
4. Click Ok and then Ok or Apply.

[[images/windows_high_dpi.png]]

- These instructions also work well for Windows 7 
  