## 1) Download the installation scripts 

You can obtain the installation scripts by going to the [code page](https://github.com/oasys-kit/oasys-installation-scripts) of this repository and downloading the content as a zip file:

[[images/download.png]]

We suggest to decompress the file in the Desktop, to have easy access of it.

## 2) Launch the installation script:

By using File Explorer, go to the folder `Desktop\oasys-installation-scripts\Windows`, and double-click the executable `install_oasys1.2.bat`.

[[images/oasys_launch.png]]

Alternatively, you can open a command prompt and type:

```
cd Desktop\oasys-installation-scripts\Windows

install_oasys1.2
```

If the procedure is correctly executed, Oasys should appear. Click the button "Add-Ons" in the initial form and install the required Add-ons. 

[[images/welcome2.png]]

## 3) Start Oasys:

Double-click the link to the application that has been created on your desktop. 

[[images/oasys_icon.png]]

Alternatively, you can open a Miniconda prompt:

[[images/miniconda.png]]

and type the command:

```
python -m oasys.canvas
```

Notes
=====

Recently, for not yet determined causes, the oasys-srwpy library is not found after the installation and OASYS won't start or some Add-ons are empty.

To fix the problem, it is necessary to manually reinstall the library:

1. open a miniconda3 prompt (Start Menu->Anaconda3 (64 bit)->Anaconda Prompt (Miniconda3)
2. type: python -m pip uninstall oasys-srwpy (then answer y)
3. do it again to make sure it is actually uninstalled (some users have a residual old version not properly uninstalled)
4. type: python -m pip install oasys-srwpy --upgrade

Then you should be fine.





High DPI displays may cause some problem to run Oasys. The solution is to override high DPI scaling behavior for the python executable of your Miniconda installation:


1. Right-click ```C:\Users\<user name>\Miniconda3\python.exe``` and select "Properties"
2. In the Compatibility tab, Click "Change high DPI settings"
3. Check "Override high DPI scaling behavior" and select "System (Enhanced)"
4. Click Ok and then Ok or Apply.

[[images/windows_high_dpi.png]]