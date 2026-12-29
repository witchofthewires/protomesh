# NOMAD

The Protomesh NOMAD is a portable handheld Meshtastic node that enables hyperresilient decentralized encrypted text messaging. Based on the Heltec ESP32-V4 board, itself built off the HT-RA62 LoRa chipset and the ESP-32S3 Wifi/Bluetooth chipset, it supports 915 MHz LoRa radio, 2.4GHz Wifi, and 2.4GHz Bluetooth connectivity. Capable of operating without access to cellular networks or the Internet, while also able to use MQTT over Internet to talk to nodes all over the United States today, the NOMAD is perfect for disaster recovery, emergency response, and hyperlocal community organization.

![Photograph of an assortment of plastic handheld radios, each with a sticker which reads, 'Protomesh NOMAD v1.1.4, Meshtastic Client (4-digit hardware ID), HTv4-915-GT800-3.3'](/static/NOMAD//NOMAD_v1.1.4.jpg "NOMAD v1.1.4")

## Hardware
The NOMAD is constructed from the following components (all prices from October 2026 and given before taxes/shipping)
- Board: [Heltec ESP32S3-V4](https://heltec.org/project/wifi-lora-32-v4/) ($19.90)
- Battery: Custom 18650 battery pack with >=2.5Ah capacity
- Antenna: [GT-800](https://heltec.org/project/gt-800-whip-antenna/) ($3.90)
- Case: [3D Printed PETG](/cases/NOMAD/stl)

## Software
Any working nodes distributed by the Protomesh Collective (after having been assembled, flashed, and configured by community volunteers) utilize the latest stable beta version of the Meshtastic client software (2.7.26 as of 2026 Oct 10) configured to operate in the US region (over 915 MHz).

## Version History
### Stable Beta Release
- 1.1.4: New [case design](https://www.printables.com/model/1583636-heltec-v4-case-with-gps-18650-and-switch)
- 1.1.3: Updated case design to include clip ridge, to prevent case from bulging when shut
- 1.1.2: Updated case design to physically clip shut
- 1.1.1: Replaced adhesive-joined battery pack design (v1.0.0 design utilized spring pressure inside a single rigid case mainbody, an approach which is not compatible with v1.1.0 case design) with spot-welded battery packs
- 1.1.0: Upgraded board from Heltec ESP-32V3, requiring new case design
- 1.0.0: Initial working build

### Unstable Alpha Research
 - 1.2.0-ALPHA: Replaces GT-800 antenna with RP-SMA connector with DIY Steven's Stinger Gen2 antenna
