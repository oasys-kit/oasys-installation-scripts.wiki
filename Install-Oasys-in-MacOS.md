<!--- You have binary packages for MacOSX >= 10.12 at: 

<!--* ESRF Server: http://ftp.esrf.eu/pub/scisoft/Oasys/Oasys1.1.dmg
* ANL-APS Server: https://anl.box.com/v/oasys12macdownload  -->
You have binary packages for MacOSX >= 10.14 at: [Oasys1.2.dmg](https://anl.box.com/v/oasys12macdownload){:target="_blank"}

****N.B. After installing and running the application for the first time, a popup with the message: "Oasys1.2 is damaged and can't be opened. You should move it to the trash." could appear.****

To fix the problem you have different solutions (see http://www.youtube.com/watch?v=6FF1c_7lnGo and http://www.youtube.com/watch?v=lIsYMgagJz4), but the simplest is to open a terminal (/Applications/Utilities/Terminal.app) and type the following command:

```
xattr -c /Applications/Oasys1.2.app/
```

Then, you should be able to run the application normally.