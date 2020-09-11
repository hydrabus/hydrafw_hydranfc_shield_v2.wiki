The first place to look for open tasks that you can help with is the [Issues List](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/issues).

The following list will be removed once everything is moved to the Issues List, completed, or obsolete. If you are interested in helping with any of these tasks(or other tasks...).
Try IRC first (freenode channel [#hydrabus](http://webchat.freenode.net/?channels=hydrabus) and contact bvernoux), then email(https://hydrabus.com/contact).

Contributor/Developers are welcome if you implement a major feature in Firmware your HydraBus v1 + HydraNFC Shield v2 will be 100% refunded, for more details send an email to https://hydrabus.com/contact

## HydraNFC Shield v2 st25r3916 NFC chipset spi decoder/dumps for sigrok/PulseView
HydraNFC Shield v2 / ST25R39xx chipset NFC decoder available in [Sigrok/PulseView nigthly builds](https://sigrok.org/wiki/Downloads)
* st25r39xx Decoder available in official sigrokproject repository see https://github.com/sigrokproject/libsigrokdecode/tree/master/decoders/st25r39xx_spi
* st25r39xx Dumps available in official sigrokproject repository see https://github.com/sigrokproject/sigrok-dumps/tree/master/nfc/st25r39xx
* See also original repository https://github.com/hydrabus/st25r3916_decoder_dumps_sigrok

## HydraFW for HydraBus+HydraNFC Shield v2 TODO (with no specific order):
### Documentation / Wiki
- [x] Wiki Getting Started with HydraBus and STM32CubeIDE (Include also advanced debugging with SWO/ITM Traces) see https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/Getting-Started-with-HydraBus-and-STM32CubeIDE
- [ ] Write full documentation https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/HydraFW-HydraNFC-v2-guide
  - To be completed

### MCU Debug
- [x] Debug SWO/ITM Trace and added console UART
  - Thanks [AAsyunkin-se](https://github.com/AAsyunkin-se) for the pull request/contributions
  - Pull Requests [#1](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/pull/1) & [#2](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/pull/2)

### Debug/Developer mode for NFC Shield v2 with `dnfc` mode
See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/HydraFW-HydraNFC-v2-guide-dnfc-mode
- [ ] BBIO_NFC_LL
- [x] Add `dnfc` mode with Init of HydraNFC Shield v2 when entering in this mode (Added on 1 August 2020 commit [f35daef](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/f35daef1a4609b0c22ef2a3e96a8a1efccc6a337]))
- [x] Protocol configuration/information `frequency` (to change SPI frequency), `show`, `show pins`, `show registers` (Added on 1 August 2020 commit [f35daef](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/f35daef1a4609b0c22ef2a3e96a8a1efccc6a337]))
- [x] [SPI protocol interaction](https://github.com/hydrabus/hydrafw/wiki/HydraFW-SPI-guide#protocol-interaction-syntax-description) (Added on 1 August 2020 commit [f35daef](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/f35daef1a4609b0c22ef2a3e96a8a1efccc6a337]))
   - See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/HydraFW-HydraNFC-v2-guide-dnfc-mode for more details/examples

- [x] Set Mode (NFCA/B/V/F/Custom) & Speed (tx-speed, rx-speed) see command `set-nfc-mode` (Added on 4 August 2020 commit [483f115](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/483f1150705f9b6ce49cd581029db4449f35c8d0) & Modified on 16 August 2020 commit [118057c](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/118057c660fab054097ecee63d62d1d0d2383e6b))
   - See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/HydraFW-HydraNFC-v2-guide-dnfc-mode for more details/examples

- [x] RF field off/on, Send bytes (Raw byte data to send in Hex format, with options CRC_TX_AUTO...) (Added on 22 August 2020 commit [97b760c](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/97b760c7a9701514de49a32ffdb1ffdb44c2b239) & commit [a094a52](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/a094a52b84f702a849e21704863e0e368d4daea0))
   - Thanks [gvinet](https://github.com/gvinet) for the pull request/contributions
   - See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/HydraFW-HydraNFC-v2-guide-dnfc-mode for more details/examples

- [x] Transparent test mode see command `nfc-transp` (Added on 4 August 2020 commit [483f115](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/483f1150705f9b6ce49cd581029db4449f35c8d0) and commit [163bde1](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/163bde1d24980031e1558723264a43be40dd6dec))
- [x] Sniffer test mode see command  `sniff` (requires Logic Analyzer/Oscilloscope) (Added on 6 September 2020 commit [163bde1](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/163bde1d24980031e1558723264a43be40dd6dec))

- [x]  Add commands set-nfc-obsv / get-nfc-obsv in dnfc mode (it is a debug mode see ST25R3916 datasheet "Analog test and observation register 1" for more details) (Added on 6 September 2020 commit [163bde1](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/163bde1d24980031e1558723264a43be40dd6dec)

- [ ] Special stream mode

### User mode for NFC Shield v2 with `nfc` mode
#### NFC Scan (Polling) of one ore multi-tags with Anti-Collision for NFC Technology NFC-A/B/V/F
- [ ] BBIO_NFC_SCAN
- [x] Scan with options scan once(by default) or `continuous` with `period` of scan (in ms) (Added on 12 July 2020 commit [517cd8f](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/517cd8ffa63e80eefedb9fad09ddd84b434a5614))
- [x] Scan with options to scan tag NFC-A/B/ST25TB/V/F or ALL (NFC-A/B/V/F) (Added on 12 July 2020 commit [517cd8f](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/517cd8ffa63e80eefedb9fad09ddd84b434a5614))
- [x] Scan add more details (Added on 2 August 2020 commit [28a8d48](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/28a8d480702797df47e59c30db5a50254dfc00d3))
 - NFC-A/B/V/F add tag tx/rx bitrate in kbit/s
 - NFC-A add Tag Type
 - NFC-A add ATQA & SAK
- [x]  Scan add ATS details on tag supporting it
- [ ]  Scan return raw data of tags like NXP MIFARE Ultra Light tag

- [x] Connect, Send APDU data (for  (Added on 22 August 2020 commit [97b760c](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/97b760c7a9701514de49a32ffdb1ffdb44c2b239) & commit [e54dece](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/e54dececec9c16b1c9598100a43eb2a8d4d2ea15))
  - Thanks [gvinet](https://github.com/gvinet) for the pull request/contributions 
  - `connect` Connect to a smartcard (ISO 14443 A & B)
  - `send` Send APDU data to a card initialized with the connect command (only ISO 14443 A & B tags)
  - See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/HydraFW-HydraNFC-v2-guide for more details/examples

- [x]  Add commands set-nfc-obsv / get-nfc-obsv (it is a debug mode see ST25R3916 datasheet "Analog test and observation register 1" for more details) (Added on 6 September 2020 commit [c6ce078](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/c6ce0785417d5e53493b8f9e5e9758d3eac0e518)

- [ ] Add parameters to obtain details on tags RSSI, measure Antenna Amplitude(Vpp) and Phase(in °)
- [ ] Add parameters to measure VDD, VDD_A, VDD_D, VDD_RF, VDD_AM in V

#### NFC Antenna features
- [ ] BBIO_NFC_ANTENNA
- [ ] Automatic tuning of the Antenna (AAT_A(Serial Capacitance) / AAT_B(Parallel Capacitance))
- [ ] Manual tuning of the Antenna (to be done without any tag in final environment)
- [ ] Add parameters to measure Antenna Amplitude(Vpp) and Phase(in °)
- [ ] Add parameters to measure VDD, VDD_A, VDD_D, VDD_RF, VDD_AM in V

#### NFC Reader/Writer
- [x] BBIO_NFC_READER supporting different technology NFC-A/B/V (Added on 15 August 2020 commit See commit [7ddfa04](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/7ddfa04c92705aa2229dc46351a828d1703788fa) and commit [7f88198](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/7f88198edc4620c9ccccfb4e529ad342185773f0))
  - Thanks [gvinet](https://github.com/gvinet) for the pull request/contributions 
  - See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/issues/5

- [ ] BBIO_NFC_READER supporting NFC-F (FeliCa) 
- [ ] BBIO_NFC_READER supporting different non standard tags ...

    #### NFC Reader/Writer for NFC Forum Type 1 to 5 Tags
    For more details on NFC Forum Type 1 to 5 Tags see https://rfidcard.com/nfc-forum-tag-types/

    - [ ] Read / Write NFC Forum (ISO 14443A) Type 1 Tag
    - [ ] Read / Write NFC Forum (ISO 14443A) Type 2 Tag
    - [ ] Read / Write NFC Forum (ISO 14443A) Type 4 Tag
    - [ ] Read / Write NFC Forum (ISO 14443A) Type 5 Tag

    #### NFC Reader/Writer (other/non NFC Forum compliant...)
    - [ ] Write Vicinity (NFC-V) tag data
    - [ ] Read Vicinity (NFC-V) tag data

    - [ ] Read MIFARE Ultra Light tag
    - [ ] Write MIFARE Ultra Light tag

    - [ ] Read MIFARE DESFire EV1 tag
    - [ ] Write MIFARE DESFire EV1 tag

    - [ ] Read MIFARE DESFire EV2 tag
    - [ ] Write MIFARE DESFire EV2 tag

    - [ ] Read MIFARE Classic tag
    - [ ] Write MIFARE Classic tag

#### NFC Sniffer ISO 14443A
- [ ] BBIO_NFC_SNIFFER
- [ ] Sniffer ISO 14443A 106 kbit/s (for both side PICC / PCD)

#### NFC Emulation ISO 14443A
- [x] BBIO_CARD_EMULATION supporting different emulation
  - Thanks [gvinet](https://github.com/gvinet) for the pull request/contributions 
  - See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/pull/12
- [x] Emulation ISO 14443A Tag UID (Added on 13 August 2020 commit [430b22f](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/430b22fbca3c0b4a0bcfa375cf1e0620014fa280))
   - Thanks [AAsyunkin-se](https://github.com/AAsyunkin-se) for the pull request/contributions
   - See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/HydraFW-HydraNFC-v2-guide for more details/examples

- [x] Emulation ISO 14443A Tag (UID 4 or 7 Bytes), SAK(configurable), NDEF with Data URI (Added on 13 August 2020 commit [430b22f](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/430b22fbca3c0b4a0bcfa375cf1e0620014fa280))
   - Thanks [AAsyunkin-se](https://github.com/AAsyunkin-se) for the pull request/contributions
   - See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/wiki/HydraFW-HydraNFC-v2-guide for more details/examples

- [ ] Emulation MIFARE Ultra Light tag
- [ ] Clone MIFARE Ultra Light tag 
  - `clone-mf-ul` command add optional filename (64bytes raw file written to microsd same as `read-mf-ul`)
    - [ ] Read MIFARE Ultra Light card then Emulate it 
    - [ ] Add optional `filename` to save MIFARE Ultra Light tag data read (64bytes raw data of the Tag) to microSD

- [ ] Emulation Vicinity (NFC-V) tag
...
- [ ] Emulation MIFARE DESfire EV1 tag
- [ ] Emulation MIFARE DESfire EV2 tag
- [ ] Emulation MIFARE DESfire EV3 tag
- [ ] Emulation MIFARE Classic tag

