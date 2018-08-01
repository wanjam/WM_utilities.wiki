[[toc]]

## Windows x64 & Matlab x64 (THIS DOESN'T WORKON PRE-2015b VERSIONS!!!)

There's a free driver which needs to be installed.  [Wanja's Github page](https://github.com/wanjam/wm_utilities) contains that driver plus some custom wrapper functions and is the most straight-forward solution.

Note that, just so scripts will be compatible, these wrapper functions have the same name as Niko's old ones. However, I've rewritten them and they work in a different manner. So make sure to remove all the old functions from your path.


Add all files to a folder, and add that folder to your Matlab path (e.g., by adding it to startup.m).
```
addpath('C:\Users\Administrator\Documents\MATLAB\toolbox\EEG_Trigger')
```


**(The hard way, without the wrappers, would be to download {{io64.mexw64}}, {{inpoutx64.dll}}, {{config_io.m}}, {{inp.m}}, and {{outp.m}} from [http://apps.usd.edu/coglab/psyc770/IO64.html here]. )**

Now you need admin priviledges, to copy {{inpoutx64.dll}} to 

```
C:\Windows\System32
C:\Windows\SysWOW64
```

If you now execute {{OpenTriggerPort}} in Matlab, you should see:
```
64-bit Windows
InpOutx64 driver is open
```

You might also need the MinGW C++ compiler. For some reason, just downloading and installing it doesn't work, as Matlab then can't find MinGW. Instead click on Matlab's Addon Button:
[[=image MinGW1.PNG size="medium"]]
Search for MinGW 
[[=image MinGW2.PNG size="medium"]]
and follow the installation routine.
If you don't have a Mathworks account yet, you can create one using the uni's license number: ``272200``

Just in case this warning doesn't pop up on all versions of Matlab:
[[=image MinGW3.PNG size="medium"]]

### You will now have 4 functions:

```
OpenTriggerPort
SendTrigger
GetTrigger
CloseTriggerPort
```

They pretty much do what the names say.

### Only One Parallel Port of the Stimulus-PC works with this

Only the on-board Port works with this solution. In the current setup, that's the upper one with a serial port right next to it. It's addresses are 'LPT1' and '0378'.