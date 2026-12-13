# TWRP for the Samsung Galaxy J6

TWRP device tree for Samsung Galaxy J6 (`gtaxladwifi`), based on the TWRP AOSP 12.1 manifest.

## Build
```bash
source build/envsetup.sh
lunch twrp_gtaxladwifi-eng
mka recoveryimage
```
The recovery image is `out/target/product/gtaxladwifi/recovery.img`.
