HydraNFC Shield v2 must be plugged on the front side of HydraBus! (PowerOff the HydraBus before to plug HydraNFC)

This guide is updated towards firmware release [HydraBus v1 HydraNFC Shield v2 firmware v0.1 Beta](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/releases/tag/v0.1-beta) (`HydraFW (HydraBus v1/HydraNFC Shield v2) v0.1-beta-38-g1674a04 2020-08-16`)

# Read UID of any NFC [ISO/IEC_14443](http://en.wikipedia.org/wiki/ISO/IEC_14443) Tag (NFC-A/B/V/F)
* Using console type `nfc` + **Enter** to enter NFC mode dedicated to HydraNFC Shield v2.
* Choose the NFC technology to select for `scan` command using `nfc-all` (Note: you do not need to repeat this command all the time)
* Example to read Type A Tag (MIFARE Classic MF1ICS50), place the tag on NFC Antenna and type following commands:
```
NFC> nfc-all
NFC> scan
NFC-A 106-106 kb/s Type=0x00 ATQA=0x0004 SAK=0x08 UID:CD815F76
```
* Example to read Type B Tag, place the tag on NFC Antenna and type following commands:
```
NFC> nfc-all
NFC> scan
NFC-B 106-106 kb/s UID:00422099
```
* Example to read Type V Tag (ST25), place the tag on NFC Antenna and type following commands:
```
NFC> nfc-all
NFC> scan
NFC-V 26-26 kb/s UID:E00223001886A91D
```
You can also define options for `scan` like `continuous` mode and its `period` (in millisecond) (default period is 1000ms).

You can also read multiple tags (so far up to 4 on the reader) at same time as the firmware support full anti-collision (thanks to ST RFAL).

# Selection of specific NFC technology
You can use `nfc-a`, `nfc-b`, `nfc-st25tb`, `nfc-v` or `nfc-f` to select a specific NFC technology to be used with `scan` command

See help or press Tab for all commands:
```
NFCv2> help
Scan selected technology (NFC-A/B/V/F...)
   sd             SD card management
   show           Show NFC parameters
   nfc-all        Select technology NFC-A/B/V/F
   nfc-a          Select technology NFC-A (ISO14443A includes MIFARE...)
   nfc-b          Select technology NFC-B (ISO14443B)
   nfc-st25tb     Select technology NFC-B (ISO14443B ST25TB)
   nfc-v          Select technology NFC-V Vicinity (ISO/IEC 15693)
   nfc-f          Select technology NFC-F Felica
   scan           Scan selected technology (NFC-A/B/V/F...)
   emul-3a        Emul Tag ISO14443A
   ce             Set Tag properties for Card Emulation (UID, SAK, T4T params...)
   emul-t4t       Emulate Type 4 Tag with preset Tag properties
   exit           Exit NFC mode
```

Work In Progress todo add SD, Show & Card Emulation details ...
