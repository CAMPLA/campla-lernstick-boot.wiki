# Boot Process
This page describes the Lernstick boot sequence for typical Windows and Apple ([Intel](#boot-a-macos-intel-machine) or [Apple Silicon](#boot-a-macos-apple-silicon-m1m2-machine)) devices and shows the needed steps to [prepare Mac-computers with M1, M2, or M3 Processors](#installation-for-apple-silicon-m1m2-machines).

See Wiki-Page [Boot Problem-Handling](../Boot-Problem-Handling) for help on troubleshooting booting issues by making required settings on PC or other-generation Apple Devices.

## Boot a Windows machine

[Video tutorial for Windows boot (in German)](https://tube.switch.ch/videos/jeJDuy8JS6)

1. Start your Windows PC and login with your user

2. Plugin the USB flash drive on your USB 3.0 ports

3. Windows 10: A Explorer window like the one bellow pops up: **Double click on start.bat**

<img width="803" height="532" alt="grafik" src="https://github.com/user-attachments/assets/5be7e77f-f67a-4b45-92ff-b4bfd7f90c26" />

4. The device will now restart and jumps into the Boot Manager menu: **Click on 'Ein Gerät verwenden'**

![lernstick-start-2](https://user-images.githubusercontent.com/83334352/225842661-24b8f31e-478b-47aa-a46f-cc288650bdbe.png)

5. Next view differs from device to device: **Select USB drive**

![lernstick-start-3](https://user-images.githubusercontent.com/83334352/225849346-1e524134-14e0-493f-8472-454df4e8f38d.png)

**PC starts now from the Lernstick**

## Boot a macOS intel machine

[Video tutorial for macOS intel machine boot (in German)](https://tube.switch.ch/videos/hbljZfcvOx)

1. Power off your device
2. Hold **Option** or **Alt** key while starting and single click on the start button

![lernstick-start-1-macos](https://user-images.githubusercontent.com/83334352/225865455-44a092ae-cdad-492c-880d-6e856746d37b.png)

3. Select **EFI Boot** on the right

![lernstick-start-2-macos](https://user-images.githubusercontent.com/83334352/225865577-9ebe5ece-15f8-47ff-9208-743b2b129b7d.png)

**Apple device starts now from the Lernstick**

## Boot a macOS Apple Silicon (M1/M2/M3) machine

**Important: To boot from an Apple Silicon system you need an one-time-installation: [see installation instructions below](#installation-for-apple-silicon-m1m2-machines)**

[Video tutorial for Apple Silicon (M1/M2/M3) machine boot (in German)](https://tube.switch.ch/videos/JdKSVqS58O)

0. **Make sure the Lernstick is plugged directly into the device (not connected via a adapter or similar)**
1. Shutdown your device
2. Plug-in the Lernstick USB Stick device
3. Wait **10 seconds** for the system to fully shut down
4. Press and hold down the power button to power on the system
   * It is important that the system be fully powered off before this step,
     and that you press and hold down the button once, not multiple times.
     This is required to put the machine into the right mode.
5. Release it once you see **'Loading startup options...'** or a spinner
6. Wait for the volume list to appear
7. Choose **'Lernstick'**
8. Lernstick OS should start

## Installation for Apple Silicon (M1/M2/M3) machines

### Prerequisites

- Update your macOS to the latest version: **Minimum: macOS Sonoma 14.3**
- Apple device with an Apple Silicon processor of **generation M1, M2, or M3**
- 3GB will be used, installer only proceeds if **free-space > 37GB** 
- On shared computers, log out all other users (or reboot)
- Your personal user account has administrative permissions

### Installation
1. Start your macOS device and login with **your user**
2. Open the **Terminal** application
3. Enter the following command:
```
curl -L https://i.lernstick.ch | sh
```
or with the direct URL

```
curl -L https://releases.lernstick.ch/apple-silicon-asahiboot/bootstrap.sh | sh
```

<img width="899" alt="Screenshot 2023-10-16 at 21 16 17" src="https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/202bb6fa-dedb-492c-9e17-e2979e2d167a">

4. Enter the password of **your user** and press **Enter** -> There will be no password character prompt. This is correct!
5. In the following menu: Press enter to select the standard option **r** (Resize an existing partition to make space for a new OS)

<img width="899" alt="Screenshot 2023-10-16 at 21 18 03" src="https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/b8bd1ca3-9398-4132-a82b-b80609be1973">

6. In the following menu: Enter **y** and press **Enter** to accept resizing

<img width="899" alt="Screenshot 2023-10-16 at 21 19 32" src="https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/9b7df1dc-3a6c-4be4-ac38-35d141737469">

7. Wait until the resize of your partition is done

<img width="899" alt="Screenshot 2023-10-16 at 21 21 28" src="https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/d1c66763-42e1-453e-9278-831dccf405d1">

8. In the following menu: Enter **f** and press **Enter** -> **Install an OS into free space**

<img width="899" alt="Screenshot 2023-10-16 at 21 42 26" src="https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/9bcad479-dd44-42f8-aed5-2efd4d91e63f">

9. Enter again the password of **your user** and press **Enter** -> There will be no password character prompt. This is correct!

<img width="899" alt="Screenshot 2023-10-16 at 21 45 31" src="https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/737799e0-b290-47a7-8c74-ab90f6162d14">

10. Wait until the installation is done

<img width="899" alt="Screenshot 2023-10-16 at 21 50 18" src="https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/8828b7ca-1b2e-49a9-9c5a-b5c06da02cf8">

11. Wait **10 seconds** for the system to fully shut down
12. Press and hold down the power button to power on the system
   * It is important that the system be fully powered off before this step,
     and that you press and hold down the button once, not multiple times.
     This is required to put the machine into the right mode.
13. Release it once you see **'Loading startup options...**' or a spinner
14. Wait for the volume list to appear
15. Choose **'Lernstick'**
16. You will briefly see a 'macOS Recovery' dialog
   * If you are asked to 'Select a volume to recover',
     then choose your normal macOS volume and click Next
     You may need to authenticate yourself with your macOS credentials.
17. Once the **'Lernstick installer'** screen appears:

![step2_1](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/3f74c8bb-1719-4ac2-a8f7-6e007b4744f4)

18. Press enter to continue, enter **your user** password and press **Enter** -> There will be no password character prompt. This is correct!

![step2_2](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/b53f585a-c7c0-4e0f-82a7-ed1899a8bb3a)

19. Enter **your user** password again and press **Enter** -> There will be no password character prompt. This is correct!

![step2_3](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/47c32f5b-cd53-4a02-aff5-c57c8ada5a12)

20. If everything was successful you should see the following screen:

![step2_4](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/9f1ee4df-f6ac-4100-8b76-dba4c6cbe896)

21. Press **Enter** to reboot your system -> macOS should start 

## Uninstallation Lernstick OS on Apple Silicon (M1/M2/M3) machines

### Prerequisites

- Existing installation of the local Lernstick OS (3 GB)
- Optional but recommended: A recent TimeMachine backup of your device

### Uninstall
1. Start your macOS device and login with **your user**
2. Open the **Terminal** application
3. Enter the following commands:
```
curl -L https://u.lernstick.ch > remove-lernstick-os.sh
sudo bash remove-lernstick-os.sh
```
or with the direct URL

```
curl -L https://releases.lernstick.ch/apple-silicon-asahiboot/remove-lernstick-os.sh > remove-lernstick-os.sh
sudo bash remove-lernstick-os.sh
```
![Uninstall_Lernstick_OS_1](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/c7d7fa9e-ee8c-43bf-8772-c17dbc6e6f3f)

4. It remove the Lernstick OS Partition from your disk: Press **enter twice** to continue or **Control + C** to abort -> This will result in changes on your disk. Do any changes at your on risk.

![Uninstall_Lernstick_OS_2](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/43dc98b1-e87a-4c53-bafb-15b79f7c509b)

5. Bring the free space back to your disk: Press **enter twice** to continue or **Control + C** to abort -> This will result in changes on your disk. Do any changes at your on risk.

![Uninstall_Lernstick_OS_3](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/62464ef9-419c-49d5-bc67-4a88aa4c738d)

6. Lernstick OS was successfuly removed