This guide explains how to run M8 Headless on the R36S/H (RG351) retro handheld using a Teensy 4.1 and CME H4MIDI interface with working external MIDI IN/OUT support.\
Since I own an Boyhom R36H (**H**orizontal) and have gone through the process of updating, configuring, and customizing it, I’d like to share my findings and knowledge gathered along the way. Most of guides you can find are moro focused on H36S (**S**traight) version of that console. There are few differences not only by design.

This project is not intended to replace the original Dirtywave M8 hardware.\
It is mainly an experimental and affordable way to explore the M8 workflow using commonly available hardware.

## MIDI IN/OUT & External Synth Support
One of the known limitations of the public Dirtywave M8 Headless release is the lack of native MIDI functionality.

Although the original Dirtywave M8 hardware supports MIDI, the publicly released M8 Headless version for PJRC Teensy 4.1 does not provide working native MIDI IN/OUT support.
This also affects onboard USB MIDI host functionality, which remains disabled in the public build.

The original creator of M8, Tim Lamb, intentionally restricted these features in the public headless release.

Fortunately, there is a reliable workaround.

Using a programmable CME H4MIDI WC MIDI/WIDI host interface makes it possible to integrate M8 Headless with external MIDI hardware, including synthesizers, grooveboxes, MIDI controllers and sequencers.

H4MIDI is currently one of the few compact devices capable of acting simultaneously as:
* USB MIDI host
* USB ↔ DIN bridge
* programmable MIDI router
* WIDI/Bluetooth MIDI interface

This setup effectively restores practical MIDI connectivity for M8 Headless running on the R36 retro gaming console.

**Important notes**
* Native MIDI support is still blocked in the public M8 Headless build
* The workaround relies on external MIDI host hardware
* Some advanced MIDI features may require custom routing/configuration inside CME tools

**Hardware used in this guide**
* R36 retro gaming console running ArkOS
* M8 Headless (Teensy 4.1 with flashed M8 Headless firmware)
* CME H4MIDI WC (be sure you are using H-host version not U) + 9V-1A DC adaptor to power up the device
* USB hub (its powering is optional, depending on setup)

## Basic wiring diagram to use MIDI
The diagram below shows the most basic working setup for running M8 Headless on the R36S/H handheld console using a CME H4MIDI interface to use with MIDI hardware.

![M8Headless MIDI basic wiring diagram](https://github.com/smartin77/m8-headless-on-r36-game-consoles/blob/main/images/M8Headless-MIDI-basic.png)

## Connection Overview
**1. R36S/H → USB Hub**\
Connect the USB-C/OTG port of the R36S/H to a simple USB hub.

_**Important:**_
> _Use the USB-C/OTG connector only._\
> _The second USB-C connector on the R36S/H is used only for charging/power._

The R36S/H acts as:
* display
* controls/input device
* audio output device

Internal M8 synth engines and samples are played back through the R36S/H audio output (3.5mm TRS jack).

**2. Teensy 4.1 → USB Hub**\
Teensy 4.1 board running flashed M8 Headless firmware is connected directly to the USB hub.\
The Teensy board is the actual M8 hardware host running the tracker engine.

**3. CME H4MIDI → USB Hub**\
The CME H4MIDI is connected from its:

USB-C device port\
to:\
USB port of the USB hub

This allows MIDI communication between:

* M8 Headless
* external MIDI hardware
* USB MIDI devices
* wireless WIDI devices

**4. Powering H4MIDI (Mandatory)**\
The CME H4MIDI must be externally powered using:

9V-1A DC power adapter

Power polarity:

* Positive (+) outside
* Negative (-) inside

The H4MIDI will not work correctly without external power.

## Setup

For this setup I am using:

* [m8c_arkOs_4.0 (M8C 1.7.8 for ArkOS 2.0)](https://github.com/miotislucifugis/m8c_arkOs_4.0?utm_source=chatgpt.com)
* [Teensy 4.1 running M8 Headless firmware](https://github.com/Dirtywave/M8HeadlessFirmware/tree/main/Releases)
* [CME H4MIDI WC](https://www.cme-pro.com/support/#tools)
* [ArkOS 2.0 on R36/RG351](https://github.com/christianhaitian/arkos)

This approach is different from the standalone bootable M8 Headless images.

Instead of booting directly into M8 Headless, M8C runs as a normal application inside ArkOS.
This provides several advantages:

M8 Tracker can coexist with games and emulators
no dedicated SD card image required
easier file management
easier updates
faster switching between applications
ability to use helper scripts and custom routing

One very important advantage is the ability to use the midi_connect script.

### CME H4MIDI physical MIDI OUT1 and OUT2 routing

The following routing configuration inside the CME HxMIDI Tools application forwards MIDI data coming from M8 Headless to both physical DIN MIDI outputs of the H4MIDI.

![H4MIDI physical MIDI OUT1 and OUT2 routing](https://github.com/smartin77/m8-headless-on-r36-game-consoles/blob/main/images/H4MIDI-OUT1-2-routing.png)

With this setup, all MIDI data generated by M8 Headless will be simultaneously transmitted to both physical 5-pin DIN MIDI outputs on the H4MIDI interface. You can diferentiate MIDI data between two connected MIDI devices by sending MIDI information on different channels.

### Starting MIDI Connectivity
After configuring internal routing inside the CME HxMIDI Tools application, you must start the midi_connect script before launching M8 Headless.

![M8 midi_connect](https://github.com/smartin77/m8-headless-on-r36-game-console/blob/main/images/ArkOS-M8-midi_connect.png)

The script can be found directly inside the M8 menu in ArkOS.

midi_connect creates the required ALSA MIDI routing between:
* M8 Headless
* Teensy 4.1
* CME H4MIDI

Without running this script, M8 Headless will not recognize the H4MIDI as an available USB MIDI host/interface, and external MIDI communication will not work properly.

The script only needs to be started once after booting the system.

### Controlling External MIDI Hardware Inside M8 Headless
After starting `midi_connect` and launching M8 from the M8 folder, external MIDI devices can be controlled directly from M8 Headless.

1. Create a new instrument
2. Set instrument type to: MIDI OUT
3. Inside the MIDI OUT instrument configuration, set: PORT → 02USB
 > Do not use: 01MIDI\
 > Because the CME H4MIDI is connected and recognized as a USB MIDI device/interface, all MIDI communication is routed through the USB MIDI port.

After selecting 02USB, M8 Headless can transmit:
* notes
* MIDI CC
* clock
* transport
* program changes

to external MIDI hardware connected through the H4MIDI interface.

Different external devices can be controlled independently by assigning different MIDI channels inside M8 instrument settings.

## Useful Links
- 🎵 [Dirtywave M8 Headless Tracker Project](https://github.com/Dirtywave/M8HeadlessFirmware)  
- 📕 [M8 Headless Setup](https://github.com/Dirtywave/M8Docs/blob/main/docs/M8HeadlessSetup.md)  
- 🏭 [Teensy® 4.1 Development Board](https://www.pjrc.com/store/teensy41.html)  
- 🛒 [Buy Teensy® 4.1 Development Board (from Slovakia)](https://www.elecom.sk/sparkfun-teensy-4-1-2/)  
- 📚 [Teensy® MIDI Library](https://www.pjrc.com/teensy/td_libs_MIDI.html)  
- [TyTools](https://github.com/Koromix/tytools/releases)  
- [Rufus](https://rufus.ie)  
- [Laamaa m8c Headless Display](https://github.com/laamaa/m8c)  
- [Web based M8 Headless Display](https://m8.run)  
- [ARMbianm8c](https://github.com/roterodamus/armbianm8c) (Operating System for the R36S/H game console running only M8C based on Armbian)  
- [M8C 1.7.8 for ArkOs2.0](https://github.com/miotislucifugis/m8c_arkOs_4.0)  
- [How to slice drumloops on M8 tracker](https://www.youtube.com/watch?v=pkkZmnVqLEg)
- [Jack 3.5mm to 5pin MIDI DIN cable standards](https://midi.org/updated-how-to-make-your-own-3-5mm-mini-stereo-trs-to-midi-5-pin-din-cables)

## Final Notes

The public M8 Headless release is an amazing opportunity to explore the unique M8 workflow using accessible hardware and experimental setups like the R36S/H.

At the same time, it is important to remember that the original Dirtywave M8 Tracker hardware was designed and developed by Tim Lamb as a complete and highly optimized music production device.

M8 Headless should be viewed mainly as:

* an experimental platform
* a learning tool
* a workflow test environment
* a portable alternative setup

If you discover that the M8 workflow truly fits your creative process, please consider supporting the original creator by purchasing official M8 hardware from [Dirtywave](https://dirtywave.com/?utm_source=chatgpt.com).

The original device provides the intended experience, polished hardware integration, official support, and helps support further development of the M8 ecosystem.