# Installation

Installation instructions can be found here: https://github.com/CAMPLA/campla-lernstick-boot/wiki/Boot-Process#installation-for-apple-silicon-m1m2-machines

# Solving too much overhead space

During installation you might get the following warning:
```
Warning: The selected partition has a large amount of overhead space.
This prevents you from resizing the partition to a smaller size, even
though macOS reports that space as free.
```

This is is likely due to having local Time Machine snapshots enabled. 
Instructions on how to disable them can be found here: [About Time Machine local snapshots](https://support.apple.com/en-us/102154) 

You can check that there are no longer any local snapshots by opening a terminal and entering:
```
tmutil listlocalsnapshots /
```

If that does not solve the issue, there might be an issue with the Mac disk. The Disk Utility includes the First Aid tool that likely fixes the issue. Instructions on how to use use can be found here: [How to repair a Mac disk with Disk Utility](https://support.apple.com/en-us/102611)

# Lernstick built-in Updater

When booting a Lernstick with an incompatible local Installation, we run an automatic Updater that corrects the version. When this happens a message `System needed updates. Shutting down...` appears. You can use the Lernstick normally again, when booting again the stick.  