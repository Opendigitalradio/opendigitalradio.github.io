---
layout: odr
title: LEA-M8F GPSDO
permalink: /lea-m8f-gpsdo/
lang: en
home: false
---
> Historical content recovered from the WordPress archive (last edited 2018-04-08). Some details and external links may need updating.


We have developed a small PCB with a [u-blox LEA-M8F](http://www.u-blox.com/en/gps-modules/u-blox-6-timing-module/lea-m8f-precision-timing-gnss-module.html) GPSDO that fits on the USRP B200 and enables the use of the LEA-M8F as a time and frequency reference.

The board includes footprints for side-mounted SMA connectors and can also be used independently, powered by USB. The UART, USB and I2C interfaces to the LEA-M8F are available on the board.





---

The board has been designed with the latest [KiCAD](http://www.kicad-pcb.org) build, and the design files are available on [Github](https://github.com/Opendigitalradio/lea-m8f-board) and are released under a [CC-BY-SA](https://github.com/Opendigitalradio/lea-m8f-board/blob/master/LICENCE.txt) licence.

This board is compatible with ODR-DabMod combined with the USRP B200, but it requires a customised version of UHD available [here](https://github.com/Opendigitalradio/uhd).

The board was produced at the [Seeedstudio Fusion PCB](http://www.seeedstudio.com/service/index.php?r=pcb) service, with the following lea-m8f-productionfiles-may-2015 *(archived attachment unavailable)*. Schematics with soldering and setup instructions in PDF: lea-m8f-schematic-may-2015 *(archived attachment unavailable)*

The u-blox LEA-M8F can be bought on the [u-blox webshop](http://u-blox.com/en/online-shop.html). All other components are available on [Farnell](http://www.farnell.com), a BOM is available here *(archived attachment unavailable)*.

