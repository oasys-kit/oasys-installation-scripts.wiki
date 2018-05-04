You can run Oasys by running virtualbox in your computer (of any type) and load all Oasys necessary modules bundled into a virtual linux system. This needs to install Oracle VirtualBox in your machine, and download and load the Oasys box in it. This is working for all machines (Windows, Mac and Linux), but it has special interest for users that want to run Oasys in Windows, because the native Oasys and dependences are not yet ready for Windows. 

Please follow these steps: 

Install VirtualBox
==================
Install Oracle VirtualBox from https://www.virtualbox.org/wiki/Downloads

Download Oasys image
====================
Download (copy) the image of the virtual machine with Oasys in your machine (make a local copy, avoid access it remotely).  from here: 

http://ftp.esrf.eu/pub/scisoft/Oasys/OASYS-Ubuntu%2018.04.vdi 

or 

https://drive.elettra.eu/f/be326d538f9b4fb3a8aa/?dl=1 

It is a very large file (~12 GB).

Create new Oasys machine
========================
Start Virtual Box. Click the "New" button, and fill the fields as follows:

![VBImages/new.png](/Users/admin/Desktop/Screenshots/new.png)

**(_WINDOWS ONLY_) If VirtualBox is only showing 32 bit versions in the Version list make sure:**
* Your Host OS is 64-bits
* The Hyper-V platform is disabled in your Windows Feature list.
* Intel Virtualization Technology and VT-d are both enabled in the BIOS

In the memoy size, select about half of your total memory:

[[VBimages/memory_size.png]]

Select an existing disk, and browse the file you have previously downloaded:

[[VBimages/hard_disk.png]]

That's it. You have your new virtual machine ready. However, before starting do these two things: 
In Settings-Display, select the maximum memory for your display:

[[VBimages/display.png]]

And allow copy/paste. In Settings-General-Advanced select:

[[VBimages/copypaste.png]]

Start the virtual machine
=========================
Select the Oasys virtual machine and click "Show":

[[VBimages/globalview.png]]

You should be automatically loged in, after the virtual machine has started. Be patient, it can take a while.

If for any reason the session is logged out, or if you want to install additional software packages:

Enter _oasys_ as username and _oasys_ as password.

Create a shared folder with the Windows file system
=========================

Follow instructions at this link:

https://www.htpcbeginner.com/mount-virtualbox-shared-folder-on-ubuntu-linux/
 