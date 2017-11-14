Welcome to the Twrp-recovery-for-Panasonic-eluga-i2 wiki!
Hello GitHub I'm Vimal Kumar welcome to my first GitHub project of Twrp recovery for Panasonic eluga i2 lets see how do that.

**Requirements**
download these files given below
**1. Panasonic eluga i2 Twrp recovery.img**
**2. Terminal emulator.apk**
**3. Flashar/rashar.apk**
**4. Sp flash tool with mt6582 based scatter file.**

### I have thousands of many methods how to flash recovery of rooted device or not rooted devices.

# Step 1
## For Non rooted devices
1. Download sp flash tool and open it install vcom and adb drivers to your pc remove battery from your device and connect to pc and also select sp flash tool connection mode w/o battery and connect through data cable.
Select scatter file and select recovery option and check it and browse your custom Twrp recvery and press download only options.
After some moments you'll see a pop up download ok message.

## Step 2 for rooted devices
1. Download flasher apps and select Twrp recovery.IMG and flash recovery partitions that's all.

### Step 3
1. Download Android terminal emulator and gives some commands.
2. Be sure you rename downloaded custom recovery to **recovery.img **and paste to sd card directory.

> su

> dd if=/sdcard/recovery.img of=/dev/block/mmcblk0p8