## 1) Install the Oasys App in your system 

[Oasys1.3](https://anl.box.com/s/esuyqed29d551nt88za1igagjkxfjun9) (MacOS >= 11.0), running on python 3.8.10 (suggested)

[Oasys1.2](https://anl.box.com/s/dkeo08rgexoi7s4ezj5rg34gnqpcrnup) (MacOS >= 10.14), running on python 3.7.3 (deprecated)

## 2) Fix the App attributes

**After installing and running the application for the first time, a popup with the message: "Oasys1.3 is damaged and can't be opened. You should move it to the trash." could appear.**

To fix the problem, <!--you have different solutions (see [here ](http://www.youtube.com/watch?v=6FF1c_7lnGo) and [here](http://www.youtube.com/watch?v=lIsYMgagJz4)), but -->a quick solution is to open a terminal (Applications-->Utilities-->Terminal):

[[images/terminal_mac.png]]

and type the following command:

```
xattr -cr /Applications/Oasys1.3.app/
```

Then, you should be able to run the application normally.