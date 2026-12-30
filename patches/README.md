# Patches for the OrangeFox source tree

This device tree is only one part of OrangeFox R11.3_3. The parts here belong
in the OrangeFox source tree (fox_12.1).

## Needed

| Folder | Apply with `git am` in |
| --- | --- |
| `twrp-common/` | `device/qcom/twrp-common` |
| `build/` | `build/make` |
| `vold/` | `system/vold` |

Don't build this device tree without them. They fix the missing PIN prompt:
the recovery takes the Android version and patch level from the installed ROM.
Before, every start used up a place in the protected key storage of the phone,
until it was full.

## Smaller fixes

Find the files with `find bootable/recovery vendor/recovery -name NAME`.

- `files/fox_list_apps`: the old script left out some apps
- `files/foxstart.sh.patch`: fixes a typo, keeps the logs in `/cache/recovery`
- `files/languages/`: names of the super parts, missing German texts
- `bootable/recovery`, `partitionmanager.cpp`, `Setup_Super_Partition()`: set
  `Can_Flash_Img` and `Can_Be_Backed_Up` of `superPartition` to false. The
  entry "Super" only knows 3584 of 5120 MB on this phone.

## Kernel

`prebuilt/Image.gz-dtb` is built from the branch
[ofox-infinir](https://github.com/b3zib3zi/infinir_kernel_xiaomi_cepheus/tree/ofox-infinir)
with `make cepheus_defconfig ofox.config`.

## Note

The released R11.3_3 image was made from the R11.3 image of raystef66 with
these changes. A full build from source is not tested yet.
