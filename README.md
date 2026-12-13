# android_device_samsung_lykanlte

TWRP device tree for the Samsung Galaxy W2019 (SM-W2019, "lykanlte").

## Device specifications

Basic   | Spec Sheet
-------:|:-------------------------
SoC     | Qualcomm SDM845 Snapdragon 845
CPU     | Octa-core (4x2.8 GHz Kryo 385 Gold & 4x1.7 GHz Kryo 385 Silver)
GPU     | Adreno 630
Memory  | 6 GB RAM
Shipped Android Version | 8.1 (up to 10)
Storage | 128/256 GB UFS, microSD
Display | 2x 4.2" 1080 x 1920 Super AMOLED (flip)

## Notes

* Decryption is not supported: stock uses Samsung FDE, so `/data` has to be
  formatted to be usable in TWRP.
* The bootloader must be unlocked. Flash `recovery.img` packed in a tar
  through the Odin AP slot.
