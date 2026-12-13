# OrangeFox for the Samsung Galaxy Tab Advanced2

OrangeFox device tree for Samsung Galaxy Tab Advanced2 (`gtaxladwifi`, Exynos 7870), based on Android 12.1.

## Build
```bash
source build/envsetup.sh
lunch twrp_gtaxladwifi-eng
mka recoveryimage
```
The recovery image is `out/target/product/gtaxladwifi/recovery.img`.
