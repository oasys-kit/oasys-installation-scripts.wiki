
Notes
=====

High DPI displays may cause some problem to run Oasys. The solution is to override high DPI scaling behavior for the python executable of your Miniconda installation:


1. Right-click ```C:\Users\<user name>\Miniconda3\python.exe``` and select "Properties"
2. In the Compatibility tab, Click "Change high DPI settings"
3. Check "Override high DPI scaling behavior" and select "System (Enhanced)"
4. Click Ok and then Ok or Apply.

[[images/windows_high_dpi.png]]