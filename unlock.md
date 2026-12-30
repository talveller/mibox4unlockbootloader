⚠️ Warning
I am not responsible for bricked devices, missing recovery partitions, dead xiaomi factoryline workers cowboys, dead pmics, dead sd cards, dead ram, dead cpus, any xiaomi shenanigans, dead cats or dogs, nuclear wars or you getting fired.

This is a delicate process, do it under your own risk and follow all the steps carefully.

IF YOU AREN'T COMFORTABLE MODDING YOUR DEVICE OR ITS PARTITION TABLE OR YOU ARE PARANOID OF BRICKING YOUR DEVICE CLICK AWAY NOW!!! (it can be fixed in a brick) YOU HAVE BEEN WARNED!!!


So this is a guide to unlock the bootloader on a mibox 4. as you may know the bootloader comes locked with no way to unlock it.
SO LAST WARNING READ THIS GUIDE AND DONT SKIP ANY STEPS IF YOU DO IT CAN BIRCK YOUR DEVICE AND DELETE NETFLIX ESN WHICH WILL BRICK NETFLIX

Step 1:
Prep work:
First download every in [here](https://github.com/talveller/mibox4unlockbootloader/releases/tag/files),
and have a usb-a to a powered hub or usb-a to usb-c powered hub and incase of a brick have a usb-a to usb-a cable.

Step 2:
Flash usb.img to a 4gb or more usb stick. Balena etcher then update your device to android 12, If you are on android 8.1 update to android 9 then android 12.

Step 3:
connect the usb stick with the image to the powered hub, and a keyboard too and have wireless debugging or adb debugging. Then adb reboot update it should boot to armbian. If it wont try from the start of step 2 (Without the upgrade to android #).
If it booted to armbian follow the on screen text, after that run armbian-ddbr, Then type r, It will backup the full emmc to an image, after it finishes press b and select the one thats called backup.img.gz (If copid to the root of the flash drive).
(It will restore the backup that has a unlocked bootloader) <- Only if flashed the backup. IT WILL DELETE NETFLIX ESN OR WILL FLASH A BAD ONE SO NETFLIX WILL NOT WORKING UNTIL THE ORIGINAL BACKUP IS FLASHED.

Step 4:
When the restore is finished reboot the system, And it will boot to android 12, It may factory reset the device, If not reenable wireless debugging or adb and if it did factory reset, Still reenable wireless debugging or adb.

Step 5:
After connect with a pc run with adb: adb reboot bootloader, If it doesn't work try: adb reboot recovery or the button combo to get to recovery then reboot bootloader.

Step 6:
When it gets to the bootloader run: fastboot getvar unlocked.
If done correctly it will display: unlocked: yes.

Step 7:
Done enjoy you're mibox 4 with an unlocked bootloader
