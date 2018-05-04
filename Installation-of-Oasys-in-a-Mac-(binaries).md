You have binary packages for MacOs X at: 

* (OSX >= 10.10) http://ftp.esrf.eu/pub/scisoft/Oasys/Oasys1.1.dmg \
* (OSX <= 10.9)  http://ftp.esrf.eu/pub/scisoft/Oasys/Oasys1.1_OSX10.8.dmg

or

* (OSX >= 10.10) https://drive.elettra.eu/f/2b5ee5e020054bcabe06/?dl=1 \
* (OSX <= 10.9)  https://drive.elettra.eu/f/61f478cf85c14e0680ab/?dl=1

****N.B. After installing and running the application for the first time, a popup with the message: "Oasys1.1 is damaged and can't be opened. You should move it to the trash." could appear.****

To fix the problem you have different solutions (see http://www.youtube.com/watch?v=6FF1c_7lnGo and http://www.youtube.com/watch?v=lIsYMgagJz4), but the simplest is to open a terminal (/Applications/Utilities/Terminal.app) and type the following command:

```
xattr -cr /Applications/Oasys1.1.app/
```

Then, you should be able to run the application normally.