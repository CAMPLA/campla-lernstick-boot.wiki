This is the official Lernstick boot problem soultion collection.

# Devices
The soultion collection is structured by the devices vendors

## Microsoft
Soultion workflows for different devices of Microsoft

### All devices

**Won't boot from Lernstick USB drive**

1. Start students device with Windows 10 / 11
2. Student has to login with it's user account
3. Open command line as administrator: Klick on Windows Icon, Enter **"cmd"** in the search field, **Right-Click on Command Line**, Select **"Als Administrator ausführen"**

![grafik](https://user-images.githubusercontent.com/83334352/207077653-ae869d6c-dd57-4398-804b-20ea8e43b67c.png)

4. Enter the following command:

````
manage-bde -protectors c: -get
````

5. Check if BitLocker is active. If BitLocker is active: **SAVE RECOVERY KEY -> Make a photo of the Recovery Key -> You need it later**

![grafik](https://user-images.githubusercontent.com/83334352/207071991-cdd02be1-66d5-49fc-ac85-4b1b7369cb03.png)


12. **IMPORTANT:** Save the Recovery Key after the following changes you will need it to unlock students data again
13. Shutdown the device
14. Press and hold the **Volume Up (F6) key** on your Surface, then **press and release the Power Key** next to the Del key.
15. When you see the Surface logo appear, release the Volume Up button. The Surface UEFI screen will appear in a few seconds.
16. Select page **"Security"**, click in section **"Secure Boot"** the button **"Change configuration"**

![grafik](https://user-images.githubusercontent.com/83334352/207056067-37a84df0-9efc-4e24-9833-a32c949aa05c.png)

Source: https://learn.microsoft.com/en-gb/surface/manage-surface-uefi-settings

17. Select option **"Microsoft & 3rd-party CA"** and accept with **"OK"**

![grafik](https://user-images.githubusercontent.com/83334352/207056923-03781bfe-9b5e-453b-aa77-3e2e04d14cf7.png)

_Source: https://learn.microsoft.com/en-gb/surface/manage-surface-uefi-settings_

18. Go to **"Exit"** page and restart device

![grafik](https://user-images.githubusercontent.com/83334352/207057844-cc408286-b0a9-49a4-a98c-9341fb5a6071.png)

_Source: https://learn.microsoft.com/en-gb/surface/manage-surface-uefi-settings_

19. (If BitLocker is active): Enter BitLocker Recovery Key

![grafik](https://user-images.githubusercontent.com/83334352/207058274-612264b8-bc0a-43ba-a964-f70c8c41446c.png)

_Source: https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-recovery-guide-plan_

## Lenovo
Soultion workflows for different devices of Lenovo

### All devices
**Won't boot from Lernstick USB drive**

1. Start students device with Windows 10 / 11
2. Student has to login with it's user account
3. Open command line as administrator: Klick on Windows Icon, Enter **"cmd"** in the search field, **Right-Click on Command Line**, Select **"Als Administrator ausführen"**

![grafik](https://user-images.githubusercontent.com/83334352/207077653-ae869d6c-dd57-4398-804b-20ea8e43b67c.png)

4. Enter the following command:

````
manage-bde -protectors c: -get
````

5. Check if BitLocker is active. If BitLocker is active: **SAVE RECOVERY KEY -> Make a photo of the Recovery Key -> You need it later**

![grafik](https://user-images.githubusercontent.com/83334352/207071991-cdd02be1-66d5-49fc-ac85-4b1b7369cb03.png)


12. **IMPORTANT:** Save the Recovery Key after the following changes you will need it to unlock students data again
13. Shutdown the device
14. Start and enter BIOS:
* Model ThinkPad/ThinkCentre/ThinkStation: Press start button -> Repeatedly tab the **F1** key when the Lenovo logo appears
* Model IdeaPad: Press start button -> Immediately and repeatedly press **F2** or **Fn + F2** key(s)
* Model Yoga-Serie / G-Serie: Press NOVO-Button

![grafik](https://user-images.githubusercontent.com/83334352/207088582-0b21f9ea-b04c-4ea6-9a2f-10e5db5dcf99.png)

15. Configure BIOS / UEFI
* Newer Model ThinkPad/ThinkCentre/ThinkStation: Go to page **"Security"**, enable **"Allow Microsoft 3rd party UEFI CA"**

![grafik](https://user-images.githubusercontent.com/83334352/207090157-c0475874-8e64-4b2c-b60a-30312fcca416.png)

* Older Models: Go to page **"Security"**, Select **"Secure Boot"**, Select **"Secure Boot \[Enabled\]"** and klick enter, Select **"Disabled"**, Press **F10 for Save and Exit**

**Important:** This configuration is only temporary after Lernstick use: Enable secure boot again

![grafik](https://user-images.githubusercontent.com/83334352/207093696-f611ce83-5fea-4d53-b265-bbd3b55bdce0.png)

![grafik](https://user-images.githubusercontent.com/83334352/207093816-d495c39f-3410-4250-87f6-c882cefc4c42.png)

## Asus
Soultion workflows for different devices of Asus

### All devices

**Won't boot from Lernstick USB drive**

1. Start students device with Windows 10 / 11
2. Student has to login with it's user account
3. Open command line as administrator: Klick on Windows Icon, Enter **"cmd"** in the search field, **Right-Click on Command Line**, Select **"Als Administrator ausführen"**

![grafik](https://user-images.githubusercontent.com/83334352/207077653-ae869d6c-dd57-4398-804b-20ea8e43b67c.png)

4. Enter the following command:

````
manage-bde -protectors c: -get
````

5. Check if BitLocker is active. If BitLocker is active: **SAVE RECOVERY KEY -> Make a photo of the Recovery Key -> You need it later**

![grafik](https://user-images.githubusercontent.com/83334352/207071991-cdd02be1-66d5-49fc-ac85-4b1b7369cb03.png)


12. **IMPORTANT:** Save the Recovery Key after the following changes you will need it to unlock students data again
13. Shutdown the device
14. While the computer isn’t powered on yet, press and hold the **"Esc"** key of the keyboard, and then press the **"Power button"** (Do not release [Esc] key until the BIOS configuration display.)
15. Select USB flash drive/CD-ROM that you want to use, then press Enter key to boot the system from USB flash

![grafik](https://user-images.githubusercontent.com/83334352/207098868-b4b152bf-acc7-4b94-a468-4f3293aa82a9.png)












