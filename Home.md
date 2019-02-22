## Compatibility

Result:

* 👍: means it can successfully go into launcher, and has *wifi*, *fingerprint*, *bluetooth*, *nfc*, *mobile*
* 🤒: means it can successfully go into launcher, but some of the above components not work. 

Tags:

* `NO_LED`: no LED indicator
* `NFC_CRASH`: nfc service constantly crash, settings panel no responding when switching 
* `NFC_PATCH`: need manually overwritten `/system/phh/libnfc-nci-oreo.zip`, see [contrib/README.md](https://github.com/a3sf6f/sharp_s2_treble_vendor_image/tree/adapt_for_aosp90/contrib), or use [the script](https://github.com/a3sf6f/sharp_s2_scripts/blob/master/install_libnfc_nci_conf.sh). **Since [f4f6d0](https://github.com/a3sf6f/sharp_s2_treble_vendor_image/commit/f4f6d0c11ce9d7a59f9e3e9bda14930b4854dc2c), the patch has been integrated into vendor tree, you don't have to patch it manually**
* `CAMERA_OC`: no problems when taking shots/videos with OpenCamera app
* `APTX`: verified APTX works

Partitions: all other partitions except for `/system`, `/vendor`, `/boot`

----


| Result | System | Vendor | Kernel | Partitions | TAGS |
| :----: | :----- | :----- | :----- | :--------- | :--- |
| 🤒 | [AOSP9 v110](https://github.com/phhusson/treble_experimentations/releases/tag/v110) | `593edf8` | `SS2/2080WW` | `SS2/135F` | `NFC_CRASH` `NO_LED` |
| 🤒 | [AOSP9 v110](https://github.com/phhusson/treble_experimentations/releases/tag/v110) | `593edf8` | `SS2/2080WW` | `SS2/2080WW` | `NFC_CRASH` `NO_LED` |
| :+1: | [AOSP81 v28](https://github.com/phhusson/treble_experimentations/releases/tag/v28) | [86f872b](https://github.com/a3sf6f/sharp_s2_treble_vendor_image/commit/86f872bc95dfd51910ef8aa7f840e857bacff17b) | `SS2/2080WW` | `SS2/2080WW` | `CAMERA_OC` `NO_LED` `APTX` |
| :+1: | [AOSP9 v110](https://github.com/phhusson/treble_experimentations/releases/tag/v110) | [6f218b9](https://github.com/a3sf6f/sharp_s2_treble_vendor_image/commit/6f218b9ac0bdff85be0e932f9433d7c2b40f28a2) | `SS2/2080WW` | `SS2/2080WW` | `CAMERA_OC` `NO_LED` `APTX` |
| :+1: | [PE@190213](https://forum.xda-developers.com/nokia-7-plus/development/9-0-pixelexperience-p-unofficial-t3885225) | [19176c7](https://github.com/a3sf6f/sharp_s2_treble_vendor_image/commit/19176c785fa29abd1a90552a609783b60d9b5fe8) | `SS2/2080WW` | `SS2/2080WW` | `CAMERA_OC` `NO_LED` `APTX` |

----

## Work with NOKIA PixelExperience P

As of the writing, I suggest to work with [unofficial NOKIA PixelExperience P](https://forum.xda-developers.com/nokia-7-plus/development/9-0-pixelexperience-p-unofficial-t3885225) **system image**, as it is made for Nokia 7 Plus, which was cooked by the product team the same as as our SHARP AQOUS S2. Means that the software architecture and layout are nearly the same. Our **vendor image** can thus work more seamless without minor annoying issues.

### Steps

1. Use 1.1 release **vendor image**.
2. Download [unofficial NOKIA PixelExperience P](https://forum.xda-developers.com/nokia-7-plus/development/9-0-pixelexperience-p-unofficial-t3885225) **system image**.
3. Mount *rw* **system image**.
4. ~Run [install_libnfc_nci_conf.sh](https://github.com/a3sf6f/sharp_s2_scripts/blob/master/install_libnfc_nci_conf.sh) to the mounted folder.~
5. Run [sharpize_nokia_pixelexperience_p.sh](https://github.com/a3sf6f/sharp_s2_scripts/blob/master/sharpize_nokia_pixelexperience_p.sh) to the mounted folder (remember customize your needs inside).

Currently everything works well. It could be daily driven.

For GCAM 6.x port, it may need to set SELinux to permissive mode (which can be update in the `boot.img`, but not suggest to for a daily-use phone). I tried just a short period and found out it may need new polices to run without problems, not very sure.