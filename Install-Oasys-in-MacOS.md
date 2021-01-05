<!--- You have binary packages for MacOSX >= 10.12 at: 

<!--* ESRF Server: http://ftp.esrf.eu/pub/scisoft/Oasys/Oasys1.1.dmg
* ANL-APS Server: https://anl.box.com/v/oasys12macdownload  -->

## 1) Install the Oasys App in your system 

For MacOS 10.14 and 10.15 the binary version is available [here](https://anl.box.com/s/dkeo08rgexoi7s4ezj5rg34gnqpcrnup)

For MacOS 11 (Big Sur) the binary version is available [here](https://anl.box.com/s/chv6uxvnnamtk9f4rajax6ggjqe6qgzb) <div class="text-purple">(**not completely tested: please report issues [here](https://github.com/oasys-kit/oasys-installation-scripts/issues)**)</div>

## 2) Fix the App attributes

**After installing and running the application for the first time, a popup with the message: "Oasys1.2 is damaged and can't be opened. You should move it to the trash." could appear.**

To fix the problem, <!--you have different solutions (see [here ](http://www.youtube.com/watch?v=6FF1c_7lnGo) and [here](http://www.youtube.com/watch?v=lIsYMgagJz4)), but -->a quick solution is to open a terminal (Applications-->Utilities-->Terminal):

[[images/terminal_mac.png]]

and type the following command:

```
xattr -cr /Applications/Oasys1.2.app/
```

Then, you should be able to run the application normally.