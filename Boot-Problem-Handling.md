This is the official Lernstick boot problem solution collection.

# Devices
The solution collection is structured by the devices vendors

## Microsoft
Solution workflows for different devices of Microsoft

### All devices

**Won't boot from Lernstick USB drive**

1. Start students device with Windows 10 / 11
2. Plugin the USB flash drive on your USB 3.0 ports
3. Windows 10: A Explorer window like the one bellow pops up: Double click on **bitlocker-keys.bat**

<img width="804" height="581" alt="grafik" src="https://github.com/user-attachments/assets/3419b38c-c6bf-4dc7-ae73-00af5fc1858a" />

4. Check if BitLocker is active. If BitLocker is active: **SAVE RECOVERY KEY -> Make a photo of the Recovery Key -> You need it later**

![grafik](https://user-images.githubusercontent.com/83334352/207071991-cdd02be1-66d5-49fc-ac85-4b1b7369cb03.png)


5. **IMPORTANT:** Save the Recovery Key after the following changes you will need it to unlock students data again
6. Shutdown the device
7. Press and hold the **Volume Up (F6) key** on your Surface, then **press and release the Power Key** next to the Del key.
8. When you see the Surface logo appear, release the Volume Up button. The Surface UEFI screen will appear in a few seconds.
9. Select page **"Security"**, click in section **"Secure Boot"** the button **"Change configuration"**

![grafik](https://user-images.githubusercontent.com/83334352/207056067-37a84df0-9efc-4e24-9833-a32c949aa05c.png)

Source: https://learn.microsoft.com/en-gb/surface/manage-surface-uefi-settings

10. Select option **"Microsoft & 3rd-party CA"** and accept with **"OK"**

![grafik](https://user-images.githubusercontent.com/83334352/207056923-03781bfe-9b5e-453b-aa77-3e2e04d14cf7.png)

_Source: https://learn.microsoft.com/en-gb/surface/manage-surface-uefi-settings_

11. Go to **"Exit"** page and restart device

![grafik](https://user-images.githubusercontent.com/83334352/207057844-cc408286-b0a9-49a4-a98c-9341fb5a6071.png)

_Source: https://learn.microsoft.com/en-gb/surface/manage-surface-uefi-settings_

12. (If BitLocker is active): Enter BitLocker Recovery Key

![grafik](https://user-images.githubusercontent.com/83334352/207058274-612264b8-bc0a-43ba-a964-f70c8c41446c.png)

_Source: https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-recovery-guide-plan_

:warning: **In case the Recovery Key is not accepted or you lost the Recovery Key:**
* Click "Esc" and try to enter the BitLocker key again (if a new input mask appears). It was observed in some rare cases that only after clicking "Esc" and entering the correct key the problem could be solved
* Go back to the **Step 13** and select at **Step 17** **"Microsoft only"** -> **Reset the configuration**

**Revovery key are stored online too, if the device is linked with a Miscroft account:** https://account.microsoft.com/devices/recoverykey

## HP

### All devices

**Won't boot from Lernstick USB drive**

1. Start students device with Windows 10 / 11
2. Plugin the USB flash drive on your USB 3.0 ports
3. Windows 10: A Explorer window like the one bellow pops up: Double click on **bitlocker-keys.bat**

<img width="804" height="581" alt="grafik" src="https://github.com/user-attachments/assets/3419b38c-c6bf-4dc7-ae73-00af5fc1858a" />
````

4. Check if BitLocker is active. If BitLocker is active: **SAVE RECOVERY KEY -> Make a photo of the Recovery Key -> You need it later**

![grafik](https://user-images.githubusercontent.com/83334352/207071991-cdd02be1-66d5-49fc-ac85-4b1b7369cb03.png)


5. **IMPORTANT:** Save the Recovery Key after the following changes you will need it to unlock students data again
6. Shutdown the device
7. Continuously press the **F10** key on you HP Laptop until **Entering Setup Menu appears** left bottom corner of your screen
8. Navigate to the **Security** Tab

![hp_bios_2](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/69958787-5b2a-4a1e-9036-5362647a86ed)

9. Click on the menu item **BIOS Sure Start**

![hp_bios_3](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/8a4cba18-da8d-45ad-8332-2a2d6673e4c2)

10. Uncheck the option **Sure Start Secure Boot Keys Protection**

![hp_bios_1](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/b586216b-1e58-4da7-a058-0b775c42e066)

11. Press **ESC** key
12. Confirm changes with **Yes**

![hp_bios_4](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/54603a86-ae9c-4d79-8f57-3f54287a6659)

13. After a short reboot: Enter 4 digit confirmation code that is displayed on the screen.

![thumbnail_IMG_3868](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/4723846f-1fb1-46a2-ba32-9ee1b5f8d4c0)

14. Reboot and continuously press the **F10** key on you HP Laptop until **Entering Setup Menu appears** left bottom corner of your screen
15. Navigate to the **Security** Tab
16. Click on the menu item **Secure Boot Configuration**

![hp_bios_5](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/fa1f3ed1-64c7-46a1-b3c7-b81f0ab17974)

17. Check the option **Enable MS UEFI CA key**

![hp_bios_6](https://github.com/CAMPLA/campla-lernstick-boot/assets/83334352/0a6ff4f3-9c1d-4921-87a3-851d18a2e399)

18. (If BitLocker is active): Enter BitLocker Recovery Key

![grafik](https://user-images.githubusercontent.com/83334352/207058274-612264b8-bc0a-43ba-a964-f70c8c41446c.png)

_Source: https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-recovery-guide-plan_

:warning: **In case the Recovery Key is not accepted or you lost the Recovery Key:**
* Go back to the **Step 24** and uncheck **Enable MS UEFI CA key**

**Revovery key are stored online too, if the device is linked with a Miscroft account:** https://account.microsoft.com/devices/recoverykey

## Lenovo
Solution workflows for different devices of Lenovo

### All devices
**Won't boot from Lernstick USB drive**

1. Start students device with Windows 10 / 11
2. Plugin the USB flash drive on your USB 3.0 ports
3. Windows 10: A Explorer window like the one bellow pops up: Double click on **bitlocker-keys.bat**

<img width="804" height="581" alt="grafik" src="https://github.com/user-attachments/assets/3419b38c-c6bf-4dc7-ae73-00af5fc1858a" />

4. Check if BitLocker is active. If BitLocker is active: **SAVE RECOVERY KEY -> Make a photo of the Recovery Key -> You need it later**

![grafik](https://user-images.githubusercontent.com/83334352/207071991-cdd02be1-66d5-49fc-ac85-4b1b7369cb03.png)


5. **IMPORTANT:** Save the Recovery Key after the following changes you will need it to unlock students data again
6. Shutdown the device
7. Start and enter BIOS:
* Model ThinkPad/ThinkCentre/ThinkStation: Press start button -> Repeatedly tab the **F1** key when the Lenovo logo appears
* Model IdeaPad: Press start button -> Immediately and repeatedly press **F2** or **Fn + F2** key(s)
* Model Yoga-Serie / G-Serie: Press NOVO-Button

![grafik](https://user-images.githubusercontent.com/83334352/207088582-0b21f9ea-b04c-4ea6-9a2f-10e5db5dcf99.png)

8. Configure BIOS / UEFI
* Newer Model ThinkPad/ThinkCentre/ThinkStation: Go to page **"Security"**, enable **"Allow Microsoft 3rd party UEFI CA"**

![grafik](https://user-images.githubusercontent.com/83334352/207090157-c0475874-8e64-4b2c-b60a-30312fcca416.png)

* Older Models: Go to page **"Security"**, Select **"Secure Boot"**, Select **"Secure Boot \[Enabled\]"** and klick enter, Select **"Disabled"**, Press **F10 for Save and Exit**

**Important:** This configuration is only temporary after Lernstick use: Enable secure boot again

![grafik](https://user-images.githubusercontent.com/83334352/207093696-f611ce83-5fea-4d53-b265-bbd3b55bdce0.png)

![grafik](https://user-images.githubusercontent.com/83334352/207093816-d495c39f-3410-4250-87f6-c882cefc4c42.png)


**Revovery key are stored online too, if the device is linked with a Miscroft account:** https://account.microsoft.com/devices/recoverykey

## Asus
Solution workflows for different devices of Asus

### All devices

**Won't boot from Lernstick USB drive**

1. While the computer isn’t powered on yet, press and hold the **"Esc"** key of the keyboard, and then press the **"Power button"** (Do not release [Esc] key until the BIOS configuration display.)
2. Select USB flash drive/CD-ROM that you want to use, then press Enter key to boot the system from USB flash

![grafik](https://user-images.githubusercontent.com/83334352/207098868-b4b152bf-acc7-4b94-a468-4f3293aa82a9.png)

## Apple
Solution workflows for different devices of Apple

### Devices with Apple Silicon M1 and M2 CPUs (2021-now)

For setup instructions please see the wiki page [Boot-Process](https://github.com/CAMPLA/campla-lernstick-boot/wiki/Boot-Process#installation-for-apple-silicon-m1m2-machines)

#### Lernstick installation invisible after upgrade to macOS 27 Golden Gate

<img width="780" height="468" alt="macOS27-options" src="https://github.com/user-attachments/assets/e69ae551-1f37-4f69-a907-05a37cc23e50" />

1. Start the Lernstick installer, choose **Fix macOS 27 boot picker compatibility** by typing **7** and **Enter**:

<img width="798" height="295" alt="macOS27-fix" src="https://github.com/user-attachments/assets/a9b59322-16e2-446d-9acb-a00b17a544d5" />

2. Quit the program by typing **q** and **Enter**. Lernstick will be visible in the boot option menu again.

<img width="784" height="317" alt="macOS27-ready" src="https://github.com/user-attachments/assets/66ce6259-31fb-4c5a-a6cc-4d94dd8a370c" />

### Devices with Intel CPUs and T2-Security Chip (2018-2020)
#### Preparation
1. Boot into "recovery mode" by pressing and holding keys <kbd>cmd ⌘</kbd> + <kbd>r</kbd> at the startup sound.
2. Select startup security tool
![lernstick-recovery](https://user-images.githubusercontent.com/27869375/217533667-5bd99980-9dcd-49a9-9b8b-cbb3413854f6.jpg)
3. Allow booting **without** security contstraints and **from external** devices
![lernstick-recovery-t2-boot](https://user-images.githubusercontent.com/27869375/217533968-8c02e0eb-6078-4f64-b4b7-c7728b026839.jpg)

(Further information: https://support.apple.com/de-de/HT208198 )

#### Booting
1. At the startup sound press and hold <kbd>alt ⌥</kbd>-key
2. Select Device:
* select the **2nd orange EFI-drive** from a hybrid-lernstick (created from .ISO with dd or balena-etcher) 
* or select the **Lernstick-drive** (i.e. stick with data-partition, created by lernstick-drivemanager-application or dlcopy)
3. When being asked, perform a firmware update allowing to boot this startup media
* make sure you are connected to wifi/ethernet to be able to make the update!
* repeat the first two steps

#### Known issues
* some Broadcom wifi-interfaces don't work yet and need further customizations or [separate firmware-blobs](https://github.com/AdityaGarg8/Apple-Firmware/) (BCM4355 SoC, BCM4377b, ...)
* some integrated touchpads don't work yet and need further customizations 

# Failed login after booting Windows again

If your PIN, password, and face recognition do not work anymore to log in to to your system after you made changes to the UEFI settings try to solve the problem with the instructions below. You also might get a message like "Your PIN is no longer available due to a change in the security setting on this device. You can setup your PIN again by going to Settings > Account > Sign-in options" 

1. First, use password sign-in option on the login screen to get into your account.
2. Then try to change your PIN from Settings app > Accounts > Sign-in options.
3. If you receive “Something went wrong. Try again later” message while changing PIN, continue with the following steps
4 Navigate to PC Settings -> Accounts -> Sign-in options. Click on I forgot my PIN link.

<img width="551" height="384" alt="image" src="https://github.com/user-attachments/assets/56f91270-13fd-4daa-999e-cfc75e6dec66" />

_Source: https://www.kapilarya.com/something-went-wrong-try-again-later-pin-windows-10_

5 Next, click on the Continue button in the Are you sure you forgot your PIN? screen.

<img width="549" height="266" alt="image" src="https://github.com/user-attachments/assets/21375006-7cda-4a5c-9916-fd5e9174c4f9" />

_Source: https://www.kapilarya.com/something-went-wrong-try-again-later-pin-windows-10_

6 You can now add a new PIN and click OK.

<img width="552" height="363" alt="image" src="https://github.com/user-attachments/assets/2f795f61-6466-401e-9ec0-e32ba6d7f05e" />

_Source: https://www.kapilarya.com/something-went-wrong-try-again-later-pin-windows-10_

After adding new PIN, restart the machine to verify everything works fine. If issue still persists, and you can’t change or add new PIN as well continue with Fix 1 and/or 2.

#### Fix1 :

1. Press Windows + E to open File Explorer and click View > Show/hide and check Hidden items. Assuming Windows is installed on C: drive, navigate to C:\Windows\ServiceProfiles\LocalService\AppData\Local\Microsoft folder. Then right click on Ngc folder and select Properties.

<img width="584" height="559" alt="image" src="https://github.com/user-attachments/assets/f2248141-dcda-4eb2-bb8b-90c67db47e0a" />

_Source: https://www.kapilarya.com/fix-pin-not-working-in-windows-10_

2. On property sheet, switch to Security tab, click Advanced.

<img width="365" height="478" alt="image" src="https://github.com/user-attachments/assets/d0ff9a77-8530-4692-a406-a06a0dc2f198" />

_Source: https://www.kapilarya.com/fix-pin-not-working-in-windows-10_

3. Moving on, click on Change link against Owner under Advanced Security Settings for Ngc window. Take the ownership of Ngc folder

<img width="598" height="402" alt="image" src="https://github.com/user-attachments/assets/b639006f-e645-4314-ac91-1e21c8e3af1d" />

_Source: https://www.kapilarya.com/fix-pin-not-working-in-windows-10_

4. After taking ownership, you must check Replace owner on subcontainers and objects and Replace all child object permission entries with inheritable permission entries from this object. Now click Change permissions.

<img width="602" height="406" alt="image" src="https://github.com/user-attachments/assets/cee639c3-979b-417b-9fb0-3548cb45cfcd" />

_Source: https://www.kapilarya.com/fix-pin-not-working-in-windows-10_

5. Then click Add button.

<img width="598" height="405" alt="image" src="https://github.com/user-attachments/assets/d22f38c4-2b48-4e05-99cf-c045c63100b1" />

_Source: https://www.kapilarya.com/fix-pin-not-working-in-windows-10_

6. Next, in the Permission entry for Ngc, click Select a principal.

<img width="600" height="386" alt="image" src="https://github.com/user-attachments/assets/cf72803b-6fb8-482f-b776-ccebec56afee" />

_Source: https://www.kapilarya.com/fix-pin-not-working-in-windows-10_

7. Now enter SYSTEM as object name and click Check Names. Then click OK. Then back to above shown window, check Full control under Basic permissions. Click OK.

<img width="462" height="254" alt="image" src="https://github.com/user-attachments/assets/6a5c5a6b-1341-450e-aeef-cb3a09ea93f2" />

_Source: https://www.kapilarya.com/fix-pin-not-working-in-windows-10_

Once you provided full control to yourself, you should check the status of issue. It should be resolved by now.


#### Fix 2:

This problem might also occur, if Access Control Lists (ACLs) on Ngc folder are corrupted. Thus you must reset ACLs for Ngc folder to make PIN working again.

Right click on Start Button and select Command Prompt (Admin). In the Command Prompt window, type following command (replace C: with your system root drive) and press Enter.

````
icacls C:\Windows\ServiceProfiles\LocalService\AppData\Local\Microsoft\Ngc /T /Q /C /RESET
````

<img width="644" height="206" alt="image" src="https://github.com/user-attachments/assets/dcae75bd-d40b-4d3e-889c-5b819ff906e4" />

_Source: https://www.kapilarya.com/fix-pin-not-working-in-windows-10_

Close Command Prompt. You might need to add a new PIN now and it should work as expected.

# Get Bitlocker Key by Command line

1. Open command line as administrator: Klick on Windows Icon, Enter **"cmd"** in the search field, **Right-Click on Command Line**, Select **"Als Administrator ausführen"**

![grafik](https://user-images.githubusercontent.com/83334352/207077653-ae869d6c-dd57-4398-804b-20ea8e43b67c.png)

2. Enter the following command:

````
manage-bde -protectors c: -get
````

3. Check if BitLocker is active. If BitLocker is active: **SAVE RECOVERY KEY -> Make a photo of the Recovery Key -> You need it later**

![grafik](https://user-images.githubusercontent.com/83334352/207071991-cdd02be1-66d5-49fc-ac85-4b1b7369cb03.png)

# Linpus lite (USB)

In some cases – predominantly on Lenovo, Acer, and Asus devices – a boot option called “Linpus lite (USB)” may appear.
This does not indicate that Linpus Lite is installed.
Instead, some devices contain a predefined boot label in their UEFI firmware, and they use this label for the generic fallback bootloader (/EFI/BOOT/BOOTX64.EFI).
Whenever a USB stick provides this fallback loader, the firmware displays it under the name “Linpus lite (USB)”.

In case this occurs, proceed as follows:

1. Option (Best option)

As shown in the picture there is "Linpus lite" and "EFI USB Device". Choose "Linpus lite" in order to boot directly from the USB stick.

<img width="713" height="475" alt="image" src="https://github.com/user-attachments/assets/b6eefe43-9194-4e14-a2de-0e40aeb672a2" />


2. Option

In case "EFI USB Device" was clicked either because "Linpus lite" did not work or because it seemed intuitively the correct option you likely encounter the following message:

<img width="1021" height="122" alt="image" src="https://github.com/user-attachments/assets/72d8fd5e-0483-4f2c-8af0-3486fa4a1685" />

In this case click "OK", which leads to the follwoing menu:

<img width="1094" height="252" alt="image" src="https://github.com/user-attachments/assets/caad53a4-3bae-4c4b-b04d-7e195c1f706e" />

Use the arrow keys to move between the options and select "Linpus lite (USB) and press Enter. Thereafter the device will boot from the USB stick.




