# Installation

Installation instructions can be found here: https://github.com/CAMPLA/campla-lernstick-boot/wiki/Boot-Process#installation-for-apple-silicon-m1m2-machines

# Solving too much overhead space

During installation you might get the following warning:
```
Warning: The selected partition has a large amount of overhead space.
This prevents you from resizing the partition to a smaller size, even
though macOS reports that space as free.
```
First make sure that there is currently no pending macOS update. Instructions on how to update macOS can be found here: [Update macOS on Mac](https://support.apple.com/en-us/108382).

The likely cause is that local Time Machine snapshots are enabled and taking up all the free space. 
Instructions on how to disable them can be found here: [About Time Machine local snapshots](https://support.apple.com/en-us/102154).

After installation, they can be enabled again.

You can check that there are no longer any local snapshots by opening a terminal and entering:
```
tmutil listlocalsnapshots /
```

If there are still snapshots listed they can be removed with: **Note that removes all local snapshots of the main disk**
```
sudo tmutil deletelocalsnapshots /
```

If that does not solve the issue, there might be an issue with the Mac disk. The Disk Utility includes the First Aid tool that likely fixes the issue. Instructions on how to use use can be found here: [How to repair a Mac disk with Disk Utility](https://support.apple.com/en-us/102611).

# Lernstick built-in Updater

When booting a Lernstick with an incompatible local Installation, we run an automatic Updater that corrects the version. 
When this happens the following message appears and the system shuts down:
```
System needed updates. Shutting down...
```

You can use the Lernstick normally again, when booting again the stick.  