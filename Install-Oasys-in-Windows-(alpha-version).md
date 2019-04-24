

Oasys will be soon available under Windows. Now, **ONLY FOR ALPHA TESTERS** we provide here the instructions to install it using the anaconda environment. If installed, please take into account that version is highly unstable and things will change a lot, therefore you may require periodic full re-installations. If you are invited to be a alpha-tester, or volunteer to do it, please follow these steps.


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
Download the file https://github.com/oasys-kit/oasys-installation-scripts/blob/master/Developers/Windows/install_oasys_windows.bat and run it from your home directory. 

```
install_oasys_windows.bat
```

Or, better, copy and paste every command into your terminal and watch that there are no errors. 

After that, you should be able to start Oasys (without add-ons) from the command line: 
```
python -m oasys.canvas -l4 --force-discovery
```

IMPORTANT: Please do not upgrade or install add-ons with the Oasys menu. For the moment only manual installation is possible (see next step)

Install Add-Ons
===============
Download or open this file https://github.com/oasys-kit/oasys-installation-scripts/blob/master/Developers/Windows/install_addons_windows.bat 

Copy and paste every command into your terminal and watch that there are no errors (at this moment some of the installations may need your interactive answer). 

After that, you should be able to start Oasys with all the addons from the command line: 
```
python -m oasys.canvas -l4 --force-discovery
```

Please do not upgrade or install add-ons with the Oasys menu. Only manual installation is possible.

Get an icon
===========

You can create a shortcut in your desktop (Right click->New->Create shortcut), then edit parameters (Right click->Properties), enter the target: 
```
c:\miniconda3\Scripts\activate.bat & python -m oasys.canvas
```
You can also "Change icon" to something fancy. You can download free icons from internet. I have chosen a nice palm from here: https://www.iconfinder.com/icons/70875/palm_tree_icon (Download the "ico" format). 
  
