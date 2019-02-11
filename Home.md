## Compatibility

Result:

* 👍: means it can successfully go into launcher, and has *wifi*, *fingerprint*, *bluetooth*, *nfc*, *mobile*
* 🤒: means it can successfully go into launcher, but some of the above components not work. 

Tags:

* `NO_LED`: no LED indicator support, remember to turn off both **notification** and **charge** lights in the _preferences settings_ to prevent the "_LightsService not supported...._" message spam your kernel.
* `NFC_CRASH`: nfc service constantly crash, settings panel no responding when switching 
* `NFC_PATCH`: need manually overwritten `/system/phh/libnfc-nci-oreo.zip`, see [contrib/README.md](https://github.com/a3sf6f/sharp_s2_treble_vendor_image/tree/adapt_for_aosp90/contrib), or use [the script](https://github.com/a3sf6f/sharp_s2_scripts/blob/master/install_libnfc_nci_conf.sh).
* `CAMERA_OC`: no problems when taking shots/videos with OpenCamera app

Partitions: all other partitions except for `/system`, `/vendor`, `/boot`

----


| Result | System | Vendor | Kernel | Partitions | TAGS |
| :----: | :----- | :----- | :----- | :--------- | :--- |
| 🤒 | [AOSP9 v110](https://github.com/phhusson/treble_experimentations/releases/tag/v110) | `593edf8` | `SS2/2080WW` | `SS2/135F` | `NFC_CRASH` `NO_LED` |
| 🤒 | [AOSP9 v110](https://github.com/phhusson/treble_experimentations/releases/tag/v110) | `593edf8` | `SS2/2080WW` | `SS2/2080WW` | `NFC_CRASH` `NO_LED` |
| :+1: | [AOSP9 v110](https://github.com/phhusson/treble_experimentations/releases/tag/v110) | `593edf8` | `SS2/2080WW` | `SS2/2080WW` | `NFC_PATCH` `CAMERA_OC` `NO_LED` |
| :+1: | [PE@190124](https://forum.xda-developers.com/nokia-7-plus/development/9-0-pixelexperience-p-unofficial-t3885225) | [202ebf9](https://github.com/a3sf6f/sharp_s2_treble_vendor_image/releases/tag/1.1) | `SS2/2080WW` | `SS2/2080WW` | `NFC_PATCH` `CAMERA_OC` `NO_LED` |

----

## Work with NOKIA PixelExperience P

As of the writing, I suggest to work with [unofficial NOKIA PixelExperience P](https://forum.xda-developers.com/nokia-7-plus/development/9-0-pixelexperience-p-unofficial-t3885225) **system image**, as it is made for Nokia 7 Plus, which was cooked by the product team the same as as our SHARP AQOUS S2. Means that the software architecture and layout are nearly the same. Our **vendor image** can thus work more seamless without minor annoying issues.

### Steps

1. Use 1.1 release **vendor image**.
2. Download [unofficial NOKIA PixelExperience P](https://forum.xda-developers.com/nokia-7-plus/development/9-0-pixelexperience-p-unofficial-t3885225) **system image**.
3. Mount *rw* **system image**.
4. Run [install_libnfc_nci_conf.sh](https://github.com/a3sf6f/sharp_s2_scripts/blob/master/install_libnfc_nci_conf.sh) to the mounted folder.
5. Run [sharpize_nokia_pixelexperience_p.sh](https://github.com/a3sf6f/sharp_s2_scripts/blob/master/sharpize_nokia_pixelexperience_p.sh) to the mounted folder (remember customize your needs inside).

Currently everything works well. It could be daily driven.

For GCAM 6.x port, it may need to set SELinux to permissive mode (which can be update in the `boot.img`, but not suggest to for a daily-use phone). I tried just a short period and found out it may need new polices to run without problems, not very sure.