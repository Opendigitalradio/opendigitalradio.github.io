---
layout: odr
title: Software
permalink: /software/
lang: en
home: false
---
> Historical content recovered from the WordPress archive (last edited 2017-05-14). Some details and external links may need updating.




Opendigitalradio develops a set of software tools called [ODR-mmbTools](/mmbtools/) that can be used to transmit DAB and DAB+. These tools can be composed together to form an entirely free and open-source DAB+ transmission chain.

They are used in several trials and also 24/7 production broadcasts. To give some examples: in Switzerland, the [LIMUS](http://limus.ch/) project is using these tools; they are used by a [cable operator](/2015/05/citycable-offers-80-dab-radio-stations-on-cable); in the UK, the [Small Scale DAB Trial](/2015/06/sixty-small-scale-radio-stations-take-to-the-air-in-uk-ofcom-trials) runs with them; [SDN](http://diffusionnumerique.org/) uses the tools in France; other projects known to use the tools are running in Denmark and Germany.

In addition to the ODR-mmbTools, there are some small helper tools, like [etisnoop](https://wiki.opendigitalradio.org/etisnoop), and a set of [scripts](https://github.com/Opendigitalradio/dab-scripts) to simplify encoding of webstreams.

## Other helpful tools

Other helpful tools, mostly for reception (all open-source unless mentioned otherwise):

- [Welle.io](http://www.welle.io) is a QT based SDR DAB+ receiver based on sdr-j with high-DPI and touch display support.
- [Qt-DAB and derived tools](http://www.sdr-j.tk/) are open-source SDR DAB and DAB+ receivers with a QT GUI that can use the RTL-SDR USB dongles. Formerly known as SDR-J.
- [QIRX](http://softsyst.com/qirx) is a C# SDR receiver that can show some information about the DAB signal.
- [sdrdab](https://sdr.kt.agh.edu.pl/sdrdab-decoder/) is a C++ DAB receiver library that comes with a CLI and GUI tool.
- [rtl-dab](https://github.com/maydavid/rtl-dab/) is a command-line open source receiver that decodes FIC data.
- [dabtools](https://github.com/linuxstb/dabtools) can receive from RTLSDR and write an ETI file. It combines well with dablin and etisnoop.
- [dablin](https://github.com/Opendigitalradio/dablin) plays a DAB/DAB+ audio service - either from a received live transmission or from ETI files.
- [gr-dab](https://github.com/andrmuel/gr-dab) is a set of GNURadio modules for DAB reception.
- [XPADxpert](http://www.basicmaster.de/xpadxpert/) (freeware, not open source) can analyse the Programme Associated Data (PAD) information.
- [DAB Player von Andreas Gsinn](http://ukwtv.de/cms/downloads-aside/281-dab-player-von-andreas-gsinn.html)(freeware, not open source) plays audio/slideshow/DLS using RTL-SDR


[Transmission chain](/mmbtools/) · [Releases](/odr-mmbtools-releases/) · [Hardware](/hardware/) · [Capacity calculator](/cu_calc/)
