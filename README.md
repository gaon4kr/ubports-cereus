# ubports-cereus
tryna port ubuntu touch to cereus

# device donor as its own ubuntu touch kernel
Lenovo Tab M10 FHD plus 

# to install
1.boot to twrp


2.flash ubport 'boot.img' to boot partition


3.adb push ubuntu.img /data/ubuntu.img

## troubleshoot
if it doesn't show anything, it could mean work, but idk.
try it using [sudo dmesg -w] to check the usb

try to do it using [fastboot boot 'boot.img] first

adb push in twrp = failed, try to do adb push while in custom rom
(with root)


# backup
backup boot.img first to make sure you can go back to android 

