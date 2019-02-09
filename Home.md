## Compatibility

Result:

* 👍: means it can successfully go into launcher, and has *wifi*, *fingerprint*, *bluetooth*, *nfc*, *mobile*
* 🤒: means it can successfully go into launcher, but some of the above components not work. 

Tags:

* `NFC_CRASH`: nfc service constantly crash, settings panel no responding when switching 
* `NFC_PATCH`: need manually overwritten `/system/phh/libnfc-nci-oreo.zip`, see [contrib/README.md](https://github.com/a3sf6f/sharp_s2_treble_vendor_image/tree/adapt_for_aosp90/contrib)
* `CAMERA_OC`: no problems when taking shots/videos with OpenCamera app

Partitions: all other partitions except for `/system`, `/vendor`, `/boot`

----


| Result | System | Vendor | Kernel | Partitions | TAGS |
| :----: | :----- | :----- | :----- | :--------- | :--- |
| 🤒 | [AOSP9 v110](https://github.com/phhusson/treble_experimentations/releases/tag/v110) | `593edf8` | `SS2/2080WW` | `SS2/135F` | `NFC_CRASH` |
| 🤒 | [AOSP9 v110](https://github.com/phhusson/treble_experimentations/releases/tag/v110) | `593edf8` | `SS2/2080WW` | `SS2/2080WW` | `NFC_CRASH`|
| :+1: | [AOSP9 v110](https://github.com/phhusson/treble_experimentations/releases/tag/v110) | `593edf8` | `SS2/2080WW` | `SS2/2080WW` | `NFC_PATCH` `CAMERA_OC` |
| :+1: | [PE@190124](https://forum.xda-developers.com/nokia-7-plus/development/9-0-pixelexperience-p-unofficial-t3885225) | `e349003` | `SS2/2080WW` | `SS2/2080WW` | `NFC_PATCH` `CAMERA_OC` |


----

For PE ROMs, https://github.com/a3sf6f/sharp_s2_scripts/blob/master/sharpize_nokia_pixelexperience_p.sh is the script I used to customize my need.