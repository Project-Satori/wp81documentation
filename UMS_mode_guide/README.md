# Mass Storage Mode

This document describes several ways to put a phone into Mass Storage Mode. The methods that work differ from one device to another, and even between versions of the same device, so try them one by one.

## Using a key combination

You can try to enter Mass Storage Mode by holding a specific combination of keys while the phone is booting. The combination depends on the device (and sometimes on the version of the same device). Common combinations are:

* `[Volume Down] + [Volume Up] + [Power]`
* `[Volume Up] + [Power]`
* `[Camera] + [Power]`

## Using the FFUTool command line

Requirement: the device can enter the FFU Loader (User Invoked) mode (the screen shows a lightning-and-gear icon).

1. Put the device in FFU Loader (User Invoked) mode (usually by holding `[Volume Up]` while powering it on) and connect it to the computer.
2. Open a command prompt, go to the folder containing `ffutool.exe` and run:

```
ffutool -MassStorage
```

## Using the Thor2 command line

Requirement: the device responds to Thor2 commands at boot. Thor2 is shipped with the WDRT (Windows Device Recovery Tool).

1. Power off the device.
2. Open a command prompt, go to the folder containing `thor2.exe` and run:

```
thor2 -mode rnd -bootmsc
```

3. Thor2 now waits for the device. Connect the device to the computer.

If Thor2 reports a problem with the GPT of the device and the operation fails, you may have to add the `-skip_gpt_check` option to skip the GPT check:

```
thor2 -mode rnd -bootmsc -skip_gpt_check
```

## Using the BDS menu

1. Power on the device while holding `[Volume Up]` and `[Power]`, and keep holding both keys until the text `BDS Menu` appears on the screen.
2. Use the volume keys to move the cursor `->` to `UEFI Mass Storage Mode`, then press `[Power]` to confirm. This opens the Mass Storage Mode menu.
3. Use the volume keys to move the cursor `->` to `User`, then press `[Camera]` to confirm. A `**` marker appears in front of `User`.
4. Use the volume keys to move the cursor `->` to `<Mount Partitions>`, then press `[Camera]` to confirm. A `**` marker appears in front of `<Mount Partitions>` and some text is displayed. The partitions are now mounted and the computer should recognize the device.

Notes:

* Some versions of the BDS menu do not offer a Mass Storage Mode option.
* Some versions of the BDS menu do not let you choose the partitions to mount: the whole storage is mounted automatically once you select the option.
* The Windows 10 ARM64 images commonly used contain a UEFI extracted from build 14822. That UEFI has a bug that makes the `[Camera]` key unusable, so the partitions cannot be mounted.

## Using the developer menu

After the device vibrates at boot (or when the screen turns on), hold `[Power]` (on some versions you have to press `[Power]` repeatedly in short presses). If the device supports it, the developer menu, also called Windows Phone Boot Menu, is displayed.

In this menu, the cursor is on `USB Mass Storage Mode` by default. Press `[Power]` to confirm and enter the UEFI Mass Storage Mode.

Note: the Mass Storage Mode entered this way may have a short automatic disconnection timeout. If you leave the device idle for a while, it may disconnect by itself. Sometimes you can reconnect by unplugging and replugging the USB cable. In other cases you have to reboot the device and enter Mass Storage Mode again.

## Using an SD card to boot the developer menu

If the developer menu cannot be opened normally, you can try to boot the device from an SD card to reach the developer menu, then enter Mass Storage Mode.

1. Choose the version of the SD card boot menu that matches the architecture of the firmware running on your device:
   * ARM32: the `SD card boot menu (ARM32)` folder
   * ARM64: the `SD card boot menu (ARM64)` folder
2. Copy all the files of that folder to an SD card formatted with the FAT32 file system.
3. Insert the SD card in the SD card slot of the device and power it on. Usually, the device automatically loads the boot files from the SD card and starts the developer menu. If it doesn't, try holding `[Volume Down]` while powering on.
4. Once in the developer menu (Windows Phone Boot Menu), the cursor is on `USB Mass Storage Mode` by default. Press `[Power]` to confirm and enter the UEFI Mass Storage Mode.

Note: the Mass Storage Mode entered this way may have a short automatic disconnection timeout. If you leave the device idle for a while, it may disconnect by itself. Sometimes you can reconnect by unplugging and replugging the USB cable. In other cases you have to reboot the device and enter Mass Storage Mode again.

## Credit&Retweet from
https://pc-dos.scp-eq.org/enter-mass-storage-mode
