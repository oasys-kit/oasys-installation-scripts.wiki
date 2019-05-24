

Oasys is now available under Windows. Please find here the instructions to install it using the miniconda environment. 

Install miniconda3 (64 bits)
============================
From the anaconda web site, download the file https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe and install it into the directory C:\miniconda3 (keep other options as recommended)

Then in your Windows menu, Start->Command-Prompt

All the actions needed and the launch of Oasys will be done from this command terminal. Enter:

```
c:\miniconda3\Scripts\activate.bat
```

Install Oasys
==============
Download the file https://github.com/oasys-kit/oasys-installation-scripts/blob/master/Release_1.1/Windows/install_oasys_windows.bat and run it: 

```
install_oasys_windows.bat
```

Or, better, copy and paste every command (or all together) into your terminal and watch that there are no errors. 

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
You can also "Change icon" to something fancy. You can download free icons from the internet. I have chosen a nice palm tree from here: https://www.iconfinder.com/icons/70875/palm_tree_icon (Download the "ico" format). 
  
