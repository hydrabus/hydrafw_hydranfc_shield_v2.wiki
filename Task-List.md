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
- [x] Debug SWO/ITM Trace and added console UART (Thanks [AAsyunkin-se](https://github.com/AAsyunkin-se) for the pull request/contributions)
  - Pull Requests [#1](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/pull/1) & [#2](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/pull/2)

### Debug/Developer mode for NFC Shield v2 with `dnfc` mode
- [ ] BBIO_NFC_LL
- [x] Add `dnfc` mode with Init of HydraNFC Shield v2 when entering in this mode (Added on 1 August 2020 commit [f35daef](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/f35daef1a4609b0c22ef2a3e96a8a1efccc6a337]))
- [x] Protocol configuration/information `frequency` (to change SPI frequency), `show`, `show pins`, `show registers` (Added on 1 August 2020 commit [f35daef](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/f35daef1a4609b0c22ef2a3e96a8a1efccc6a337]))
- [x] [SPI protocol interaction](https://github.com/hydrabus/hydrafw/wiki/HydraFW-SPI-guide#protocol-interaction-syntax-description) (Added on 1 August 2020 commit [f35daef](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/f35daef1a4609b0c22ef2a3e96a8a1efccc6a337]))

   Example usage for ST25R3916:
  - Write a register in Space A
    - Write register 0x00 to value 0x00
      - `[0x00 0x00]`
    - Write register 0x2C to value 0x84
      - `[0x2C 0x84]`
  - Read a register in Space A (Register OR 0x40)
    - Read register 0x00 in Space A
      - `[0x40 r]`
    - Read register 0x2C in Space A
      - `[0x6C r]`
  - Write a register in Space B
    - Write register 0x05 to value 0x00 in Space B
      - `[0xFB 0x05 0x00]`
    - Write register 0x33 to value 0x84 in Space B
      - `[0xFB 0x33 0x84]`
  - Read a register in Space B (Register OR 0x40)
    - Read register 0x05 in Space B
      - `[0xFB 0x45 r]`
    - Read register 0x2C in Space B
      - `[0xFB 0x73 r]`
  - Send direct command
    - Set Default (Puts the ST25R3916 into power-up state)
      - `[0xC0]`
  - Analog Test and Observation Register 1 (Test Output CSI/CSO)
    - Write Analog Test and Observation Register 1 to value 0x05 => Pin CSI = Tag demodulator analog / Pin CSO = Tag demodulator OOK digital out
      - `[0xFC 0x01 0x05]`
    - Read Analog Test and Observation Register 1 (Register OR 0x40)
      - `[0xFC 0x41 r]`
- [x] Set Mode (NFCA/B/V/F/Custom) & Speed (tx-speed, rx-speed) see command `set-nfc-mode` (Added on 4 August 2020 commit [483f115](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/483f1150705f9b6ce49cd581029db4449f35c8d0) & Modified on 16 August 2020 commit [118057c](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/118057c660fab054097ecee63d62d1d0d2383e6b))
  ```
  dnfc2> help set-nfc-mode
  Set NFC Mode and TX/RX BitRate in kbit/s
     nfc-mode       Set NFC Mode
          POLL_NFCA=1, POLL_NFCA_T1T=2, POLL_NFCB=3, POLL_B_PRIME=4, POLL_B_CTS=5, POLL_NFCF=6, POLL_NFCV=7
          POLL_PICOPASS=8, POLL_ACTIVE_P2P=9, LISTEN_NFCA=10, LISTEN_NFCB=11=, LISTEN_NFCF=12, LISTEN_ACTIVE_P2P=13
     nfc-mode-tx_br Set TX BitRate
          BR_106=0, BR_212=1, BR_424=2, BR_848=3, BR_52p97=235, BR_26p48=236, BR_1p66=237
     nfc-mode-rx_br Set RX BitRate
          BR_106=0, BR_212=1, BR_424=2, BR_848=3, BR_52p97=235, BR_26p48=236, BR_1p66=237
  ```
  Example usage:
  ```
  dnfc2> set-nfc-mode nfc-mode 1 nfc-mode-tx_br 0 nfc-mode-rx_br 0
  nfc-mode = 1
  nfc-mode-tx_br = 0
  nfc-mode-rx_br = 0
  rfalSetMode OK
  dnfc2> get-nfc-mode
  nfc-mode = 1
  nfc-mode-tx_br = 0
  nfc-mode-rx_br = 0
  ```

- [x] RF field off/on, Send bytes (Raw byte data to send in Hex format, with options CRC_TX_AUTO...) (Added on 22 August 2020 commit [97b760c](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/97b760c7a9701514de49a32ffdb1ffdb44c2b239) & commit [a094a52](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/a094a52b84f702a849e21704863e0e368d4daea0))
  - `rf-off-on` Set RF field off/on
  - `send` Send bytes according to the selected mode
  - `send-auto` Send bytes according to the selected mode and add the two-byte

  Example usage:
  ```
  dnfc2> set-nfc-mode nfc-mode 1
  nfc-mode = 1
  nfc-mode-tx_br = 0
  nfc-mode-rx_br = 0
  rfalSetMode OK
  dnfc2> rf-off-on
  dnfc2> reqa
  04 00
  dnfc2> send 9320
  B9 CC 13 71 17 
  dnfc2> send-auto 9370B9CC137117      
  20 
  ```

- [x] Transparent mode see command `nfc-transp` (Added on 4 August 2020 commit [483f115](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/483f1150705f9b6ce49cd581029db4449f35c8d0))
- [ ] Special stream mode

### User mode for NFC Shield v2 with `nfc` mode
#### NFC Scan (Polling) of one ore multi-tags with Anti-Collision for NFC Technology NFC-A/B/V/F
- [ ] BBIO_NFC_SCAN
- [x] Scan with options scan once(by default) or `continuous` with `period` of scan (in ms) (Added on 12 July 2020 commit [517cd8f](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/517cd8ffa63e80eefedb9fad09ddd84b434a5614))
- [x] Scan with options to scan tag NFC-A/B/ST25TB/V/F or ALL (NFC-A/B/V/F) (Added on 12 July 2020 commit [517cd8f](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/517cd8ffa63e80eefedb9fad09ddd84b434a5614))
- [x] Scan Add more details (Added on 2 August 2020 commit [28a8d48](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/28a8d480702797df47e59c30db5a50254dfc00d3))
 - NFC-A/B/V/F add tag tx/rx bitrate in kbit/s
 - NFC-A add Tag Type
 - NFC-A add ATQA & SAK

- [x] Connect, Send APDU data (for  (Added on 22 August 2020 commit [97b760c](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/97b760c7a9701514de49a32ffdb1ffdb44c2b239) & commit [e54dece](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/e54dececec9c16b1c9598100a43eb2a8d4d2ea15))
  - `connect` Connect to a smartcard (ISO 14443 A & B)
  - `send` Send APDU data to a card initialized with the connect command (only ISO 14443 A & B tags)

  Example usage:
  ```
  > nfc
  NFCv2> connect
  > 26
  < 04 00 
  > 93 20 
  < B9 CC 13 71 17 
  > 93 70 B9 CC 13 71 17 
  < 20 
  > E0 00 
  < 0A 78 80 82 02 20 63 CB A3 A0 
  > D0 01 
  < D0 
  ISO 14443-A card detected.
  NFCv2> send 00A4040002AABB00
  > 0A 00 00 A4 04 00 02 AA BB 00 
  < 0A 00 67 00 
  67 00 
  ```

- [ ] Add parameters to obtain details on tags RSSI, measure Antenna Amplitude(Vpp) and Phase(in °)
- [ ] Add parameters to measure VDD, VDD_A, VDD_D, VDD_RF, VDD_AM in V

#### NFC Antenna features
- [ ] BBIO_NFC_ANTENNA
- [ ] Automatic tuning of the Antenna (AAT_A(Serial Capacitance) / AAT_B(Parallel Capacitance))
- [ ] Manual tuning of the Antenna (to be done without any tag in final environment)
- [ ] Add parameters to measure Antenna Amplitude(Vpp) and Phase(in °)
- [ ] Add parameters to measure VDD, VDD_A, VDD_D, VDD_RF, VDD_AM in V

#### NFC Reader/Writer
- [ ] BBIO_NFC_READER supporting different technology NFC-A/B/V/F
  - See https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/issues/5
- [ ] BBIO_NFC_READER supporting different non standard tags ...
- [ ] BBIO_NFC_WRITER supporting different technology NFC-A/B/V/F
- [ ] BBIO_NFC_WRITER supporting different non standard tags ...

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
- [ ] BBIO_NFC_EMULATION supporting different emulation
- [x] Emulation ISO 14443A Tag UID (Added on 13 August 2020 commit [430b22f](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/430b22fbca3c0b4a0bcfa375cf1e0620014fa280))
   - Example usage for 4 bytes UID:
      - `ce uid 01020304 sak 20`
      - `emul-3a`
   - Example usage for 7 bytes UID:
      - `ce uid 01020304050607 sak 20`
      - `emul-3a`
- [x] Emulation ISO 14443A Tag (UID 4 or 7 Bytes), SAK(configurable), NDEF with Data URI (Added on 13 August 2020 commit [430b22f](https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/430b22fbca3c0b4a0bcfa375cf1e0620014fa280))
   - Example usage 4 bytes UID:
      - `ce uid 01020304 sak 20 uri "hydrabus.com"`
      - `emul-t4t uri`
   - Example usage 7 bytes UID:
      - `ce uid 01020304050607 sak 20 uri "hydrabus.com"`
      - `emul-t4t uri`
- [ ] Emulation ISO 14443A Tag (UID 4 or 7 Bytes), ATQA & SAK(configurable), NDEF with Data Text/Image (from SD card file)

- [ ] Emulation MIFARE Ultra Light tag
- [ ] Clone MIFARE Ultra Light tag 
  - `clone-mf-ul` command add optional filename (64bytes raw file written to microsd same as `read-mf-ul`)
    - [ ] Read MIFARE Ultra Light card then Emulate it 
    - [ ] Add optional `filename` to save MIFARE Ultra Light tag data read (64bytes raw data of the Tag) to microSD

- [ ] Emulation Vicinity (NFC-V) tag
...
- [ ] Emulation MIFARE DESfire EV1 tag
- [ ] Emulation MIFARE DESfire EV2 tag
- [ ] Emulation MIFARE Classic tag

