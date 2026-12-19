# QUAD

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Quad.png" height="380" alt="QUAD in VCV Rack">

The main voice. Up to four oscillators blending triangle, saw, square and sine, plus a sub oscillator, with FM and PWM CV. Built-in filter with its own envelope, an ADSR with glide and accent, and an LFO with rate, range, fade-in, morph, retrigger and sync. Clock in and out.

## In this repo

Module: **QUAD**. Code as in SynTHBloK 2.4.1:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/Growl_dsp.hpp`](src/Growl_dsp.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/QuadCore.hpp`](src/QuadCore.hpp)
- [`src/SynTHBloK.cpp`](src/SynTHBloK.cpp)
- [`src/SynTHBloK.hpp`](src/SynTHBloK.hpp)
- [`src/SynTHBloKFXModule.hpp`](src/SynTHBloKFXModule.hpp)
- [`src/SynTHBloKMix24.hpp`](src/SynTHBloKMix24.hpp)
- [`src/SynTHBloKPoly.hpp`](src/SynTHBloKPoly.hpp)
- [`src/SynTHBloKStereo.hpp`](src/SynTHBloKStereo.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-Quad/commits): from when QUAD was its own plugin, then these updates from SynTHBloK
- [Every change to `src/SynTHBloK.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloK.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
