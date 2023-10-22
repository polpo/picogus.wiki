If you've [purchased a PicoGUS Femto Edition from my Tindie store](https://www.tindie.com/products/polpo/picogus-femto-edition-for-hand386-and-isa/) or [built your own with the design files in this repository](https://github.com/polpo/picogus/tree/main/hw-hand386), here's how to get started.

![IMG_5580](https://github.com/polpo/picogus/assets/1544908/42418004-2efc-42e7-a440-99b1f27905fd)

The PicoGUS Femto Edition (or just the "Femto") is a miniaturized version of the PicoGUS that is designed to plug into the ISA expansion connector on the Hand386 handheld computer, as well as the one on the Book8088. It also can plug into an ISA adapter to be used in a normal retro PC with ISA slots. The Pico being outside of the computer case means WiFi reception is good – emulating an NE2000 card over WiFi is on my firmware support roadmap!

## Getting started

The Femto board has a few jumpers on it - one labeled "RESET EN" for reset enable, and one to enable power on the Pico's USB port.
The jumper should almost always be on reset enable – if you are using your Femto on a Hand386 and are getting odd behavior, try removing this jumper. The USB OTG power jumper can be enabled if and only if you are using a USB device like a joystick with your PicoGUS. Use a commonly available micro USB OTG cable to plug your USB devices in. (Joystick support is also on the roadmap!)

<a href="https://github.com/polpo/picogus/assets/1544908/b75fa422-26d5-4a86-96e9-2bb608d0cdbc"><img src="https://github.com/polpo/picogus/assets/1544908/b75fa422-26d5-4a86-96e9-2bb608d0cdbc" width=500></a>

Plug your Raspberry Pi Pico (with headers) into the socket on the Femto. Be sure to orient it so the Pico's USB port is aligned with the "PICO USB vvv" marker. If you plug it in backwards, you _will_ fry your Pico!

<a href="https://github.com/polpo/picogus/assets/1544908/77b70b69-d47f-4002-bb65-cd949bb807c7"><img src="https://github.com/polpo/picogus/assets/1544908/77b70b69-d47f-4002-bb65-cd949bb807c7" width=500></a>

Program your Pico with the PicoGUS firmware from the [latest release](https://github.com/polpo/picogus/releases) by holding the BOOTSEL button down on your Pico while plugging it into your computer, then dragging the .uf2 file onto the "RPI-RP2" drive that appears on your computer.

## Using MIDI devices

The Femto has a 2.5mm TRS MIDI jack on it, wired for the "Type A" standard. If you want to use MIDI devices that use the standard DIN5 connector on it, you'll need an adapter. If you're in the US, I recommend [this adapter cable from Quilter Labs](https://www.quilterlabs.com/products/midi-adapter-breakout-cable-2-5mm-trs-to-5-pin-din-female).

The Femto Edition ISA adapter also has a standard wavetable header on it, so you can plug in any Waveblaster-type MIDI synth into it. The audio volume of the wavetable is controlled by the thumbwheel, and is mixed with the audio on the PicoGUS on the "Mixed audio out" 3.5mm jack.

<a href="https://github.com/polpo/picogus/assets/1544908/71d52b88-e0f2-4281-b957-bcbdef6f7e41"><img src="https://github.com/polpo/picogus/assets/1544908/71d52b88-e0f2-4281-b957-bcbdef6f7e41" width=600></a>

## Get to using it!

The rest is covered on the [Configuring and using your PicoGUS](https://github.com/polpo/picogus/wiki/Configuring-and-using-your-PicoGUS) page!
