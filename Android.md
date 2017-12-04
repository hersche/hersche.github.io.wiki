Small, but may usefull stuff for androids..

## Galaxy S3 Mini - locked and recovery not avaible but factory-reset wanted
Well, i became phones out of electro-trash. One of these was the Galaxy S3 Mini, which was locked.

Now, you usually could press "Vol Up + Power + Home" to access recovery and do a factory reset there - i just don't reach this, don't know why. Also a TWRP-Installation was just not reachable.

Usually, you can enable Usb-Debugging on the Phone and type on the computer "adb reboot recovery" - but since, it was locked, not possible.

"Vol Down + Power + Home" brings you to a odin-interface where you can flash anything - but to find a factory userdata was not possible to me. 

Linux-users could use btw heimdall, which is in ubuntu's default repo.

So i made a empty file and formated it with ext4 and flash data-partition with it - much worse, don't do this (because it may use jffs?)!

Solution: Flash (via odin/ the system.img to DATAFS (userdata) - the phone starts up, most space used. But no userdata anymore (new setup). After, you can go to recovery via adb ("adb reboot recovery"), wipe the data-partition again, install custom roms or stock-rom via odin. 