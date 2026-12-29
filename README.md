# Protomesh
The Protomesh Collective is an *Antiprofit Mutualist Democratic-Federalist Scientific Productive Collective*, with the Dual Mission of deploying radio mesh networks which enable hyper-resilient communications for our neighbors, and fostering technical capabilities amongst our neighbors and the general public. In pursuit of that mission, we are committed to making all of our designs, knowledge, and resources freely available whenever possible. 

## Organization
The following Chapters are currently working towards the Dual Mission of the Protomesh Collective in accordance with the [Foundational Charter](./charter.pdf):
* Null Chapter, [Prototype x Oakland](https://prototypepgh.org/), Pittsburgh, PA, USA ([charter](./charter.pdf)).

## Designs 
### Meshtastic/LoRa Nodes
* [HACKERSBLOOM](./designs/HACKERSBLOOM) - A Heltec T114-based waterproof solar node built from a repurposed 1W Harbor Breeze solar light available at Lowe's.
* [NOMAD](./designs/NOMAD) - A Heltec ESP32v4-based handheld mobile node intended for everyday carry.
### Fabrication Equipment
* [KILN](./designs/KILN) - A DIY solder reflow oven with touchscreen interface and Wifi/Bluetooth connectivity, and associated firmware.
* [YANINEKO](./designs/YANINEKO) - A DIY fume hood with 3'x2'x2' ventilated work area 

## Educational Materials
### Slidedecks
* [Protomesh Meshtastic 101 Workshop](./education/intro_workshop) - An introductory workshop by Danielle McGuire aimed at adults with no particular technical background, offered free to the public 3-5 PM every [third Saturday](https://www.eventbrite.com/e/intro-to-meshtastic-x-oakland-tickets-1995610369335) of the month at [Prototype x Oakland](https://prototypepgh.org/).
* [Mesh Hack Tricks](./education/mesh-hack-tricks/) - An introductory conference presentation by Danielle McGuire for [BSidesPGH 2026](https://www.bsidespgh.com/2026), aimed at current and aspiring cybersecurity professionals with varying levels of technical expertise and a particular interest in hacking/hardening cybernetic signal traffic.
* [Advanced Mesh Hack Tricks](./education/advanced-mesh-hack-tricks/) - A collaboration between Danielle McGuire and Greyfox for the [Society of Hackers](https://societyofhackers.com/keynotes), which covers RF measurement and granular system settings, intended for an audience that has some experience with Meshtastic, LoRa, and/or radio hacking.
* [Transmissions A&&C 2026](./education/transmissions26/) - A collaboration between Greyfox and Danielle McGuire for an introductory workshop at the [Transmissions: Art&&Code](https://studioforcreativeinquiry.org/events/artcode-transmissions) conference hosted by the Frank Ratcheye Studio for Creative Inquiry at Carnegie Mellon University.
  
## Join the Collective!
General body meetings of the Protomesh Collective are held from 6-8 PM on the third Thursday of the month at Prototype x Oakland; pre-registration via [Eventbrite](https://www.eventbrite.com/e/the-protomesh-collective-general-meeting-x-oakland-tickets-2002912801105) is encouraged but not required.

## Acknowledgments
The Protomesh Collective would like to thank:
* [aBoyCanDream](https://github.com/aBoyCanDream/) for his [solder reflow oven design](https://github.com/aBoyCanDream/Solder-Reflow-Oven), which was used as the main inspiration for the design of the KILN.  
* [chipguyhere](https://github.com/chipguyhere/) for creating "[a self-contained display + touch driver for the generic ESP32-32E LCDs in 3.5" and 4.0" sizes](https://github.com/chipguyhere/ESP32-32E_4inch_display)" which serves as the foundation for KILN firmware development
* [gargomoma](https://github.com/gargomoma/) for starting the [FakeTec](https://github.com/gargomoma/fakeTec_pcb) project, and [lupusworax](https://github.com/lupusworax/) for creating the Heltec v4 PCB design used in this project
* [Ivan Ignáth](https://www.printables.com/@IvanIgnath_4025955) for the [3D models](https://www.printables.com/model/1583636-heltec-v4-case-with-gps-18650-and-switch) used as the NOMADv1.1.4 case design
* Krohsis for his Steven's Stinger [v2](https://youtu.be/KlO1MGENUPs?si=rEUcjGCvlDSrAl1E) and [v3](https://intofpv.com/t-gen-3-sleeve-antenna-for-915mhz) build guides
* tavdog (Tavis Gustafson) for the detailed [solar node design & build instructions](https://meshtastic.org/docs/community/enclosures/rak/harbor-breeze-solar-hack/) available at meshtastic.org, which serves as the foundation for the HACKERSBLOOM solar node.
* LCDWiki for their wealth of resources for the [3.5in ESP32-32E Display](https://www.lcdwiki.com/3.5inch_ESP32-32E_Display)
