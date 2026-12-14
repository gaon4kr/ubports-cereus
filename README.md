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

# example
(after copy ubuntu.img to sdcard)
gaon4kr@securekr:~/Documents/ubports-cereus$ adb shell
certus:/ $ su
certus:/ # cp /sdcard/ubuntu.img /data/ubuntu.img
certus:/ # exit
certus:/ $ exit
gaon4kr@securekr:~/Documents/ubports-cereus$ stat -c '%s' /data/ubuntu.img
stat: cannot statx '/data/ubuntu.img': No such file or directory
gaon4kr@securekr:~/Documents/ubports-cereus$ adb shell
certus:/ $ stat -c '%s' /data/ubuntu.img
3145728000
certus:/ $ 

# backup
backup boot.img first to make sure you can go back to android 



# critical
my phone is hard bricked, don't use this

try to recover using mtkclient, with battery unplugged
./mtk.py w boot /path/to/original_android_boot.img

./mtk.py payload

the command
./mtk.py w boot boot.img doesnt work

let's try
./mtk.py w boot boot.img --preloader preloader_cereus.bin



