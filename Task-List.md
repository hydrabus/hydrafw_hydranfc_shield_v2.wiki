The first place to look for open tasks that you can help with is the [Issues List](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/issues).

The following list will be removed once everything is moved to the Issues List, completed, or obsolete. If you are interested in helping with any of these tasks(or other tasks...).
Try IRC first (freenode channel [#hydrabus](http://webchat.freenode.net/?channels=hydrabus) and contact bvernoux), then email(https://hydrabus.com/contact).

HydraNFC Shield v2 st25r3916 spi decoder/dumps for sigrok/PulseView nightly build (tested with Nightly build from 11 July 2020)
- https://github.com/hydrabus/st25r3916_decoder_dumps_sigrok
- Waiting st25r3916 spi decoder pull request to be integrated in official libsigrokdecode https://github.com/sigrokproject/libsigrokdecode/pull/37
- Waiting st25r3916 spi dumps pull request to be integrated in official sigrok-dumps https://github.com/sigrokproject/sigrok-dumps/pull/21

### HydraFW v0.2 for HydraBus+HydraNFC Shield v2 TODO (with no specific order):
- [ ] Write documentation https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/HydraFW-HydraNFC-v2-guide
- [x] Scan with options scan once(by default) or `continuous` with `period` of scan (in ms)
  - Added on 12 July 2020 in commit https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/517cd8ffa63e80eefedb9fad09ddd84b434a5614
- [x] Scan with options to scan tag NFC-A/B/ST25TB/V/F or ALL (NFC-A/B/V/F)
  - Added on 12 July 2020  in commit https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/517cd8ffa63e80eefedb9fad09ddd84b434a5614
- [ ] Emulation ISO 14443A Tag UID
- [ ] Emulation ISO 14443A Tag (UID 4 or 7 Bytes), ATQA & SAK(configurable), NDEF with Data URI/Text/Image (from SD card file)
- [ ] Read Vicinity (NFC-V) tag data
- [ ] Write Vicinity (NFC-V) tag data
- [ ] Emulation Mifare Ultra Light tag
- [ ] Read Mifare Ultra Light tag
- [ ] Write Mifare Ultra Light tag
- [ ] Clone Mifare Ultra Light tag 
  - `clone-mf-ul` command add optional filename (64bytes raw file written to microsd same as `read-mf-ul`)
    - [ ] Read Mifare Ultra Light card then Emulate it 
    - [ ] Add optional `filename` to save Mifare Ultra Light tag data read (64bytes raw data of the Tag) to microSD
- [ ] Read Mifare Classic tag
- [ ] Write Mifare Classic tag
- [ ] Emulation Vicinity (NFC-V) tag
...

- [ ] Emulation Mifare Classic tag
