# Boot Process
This page is about the Lernstick boot process.
It describes typical start sequence for standard Windows and Apple devices.

## Boot a Windows machine
1. Start your Windows PC and login with your user

2. Plugin the USB flash drive on your USB 3.0 ports

3. Windows 10: A Explorer window like the one bellow pops up: **Double click on start.bat**

![lernstick-start-win10](https://user-images.githubusercontent.com/83334352/225841638-eb3bf7dd-5706-4963-af1f-35eb4d9a95cc.png)

4. The device will now restart and jumps into the Boot Manager menu: **Click on 'Ein Gerät verwenden'**

![lernstick-start-2](https://user-images.githubusercontent.com/83334352/225842661-24b8f31e-478b-47aa-a46f-cc288650bdbe.png)

5. Next view differs from device to device: **Select USB drive**

![lernstick-start-3](https://user-images.githubusercontent.com/83334352/225849346-1e524134-14e0-493f-8472-454df4e8f38d.png)

**PC starts now from the Lernstick**

## Boot a macOS intel machine

1. Power off your device
2. Hold **Option** or **Alt** key while starting and single click on the start button

![lernstick-start-1-macos](https://user-images.githubusercontent.com/83334352/225865455-44a092ae-cdad-492c-880d-6e856746d37b.png)

3. Select **EFI Boot** on the right

![lernstick-start-2-macos](https://user-images.githubusercontent.com/83334352/225865577-9ebe5ece-15f8-47ff-9208-743b2b129b7d.png)

**Apple device starts now from the Lernstick**

## Boot a macOS M1/M2 machine

### Installation
1. Start your Windows PC and login with your user
2. Open the **Terminal** application
3. Enter the following command:
```
curl https://campla-dev.adm.ds.fhnw.ch/downloads/asahi | sh
```

### Boot from Stick
