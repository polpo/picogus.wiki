# Setting IRQ/DMA jumpers

Choose a free IRQ and DMA on your system. A single jumper sets the IRQ, and two jumpers are used to set the DMA. In the following image, the jumpers are set for IRQ 5 and DMA 1, which are typical for GUS emulation.

![jumpers](https://user-images.githubusercontent.com/1544908/197695585-e54e5560-c1c1-41b9-8023-5f44b8ccc8c9.jpg)

# GUS Emulation

When the PicoGUS is loaded with the picogus-gus_220.uf2, picogus-gus_240.uf2, or picogus-gus_260.uf2 firmware, it is in GUS emulation mode. This is the most-developed emulation on the PicoGUS.

## Set the ULTRASND environment variable

Set the ULTRASND environment variable by placing the following in your `autoexec.bat` or temporarily on the DOS prompt, where `x` is the GUS port, `y` the configured DMA, and `z` is the IRQ. Depending on the firmware loaded on your PicoGUS, it will be on port 220, 240, or 260.

`SET ULTRASND=x,y,y,z,z`

## Run PGUSINIT.EXE

The software release archive available at https://github.com/polpo/picogus/releases includes the PGUSINIT.EXE program which will detect and initialize the PicoGUS. If running it reports success, your PicoGUS is working!

PGUSINIT.EXE has an option, `/a n` to set the audio rendering buffer size. Tweaking this value may help with freezes or audio glitches in some programs.

On a real GUS, you'd run ULTRINIT.EXE to initialize the card. Some versions of ULTRINIT do run on the PicoGUS, but I strongly recommend using PGUSINIT instead.

## Run some GUS software!

Pick a program from the [[Compatibility list]] page to run to put your PicoGUS through its paces!

Some software needs the GUS software installed for MIDI patches, typically games with MIDI music. You can install the GUS_411.zip file available at http://www.gravisultrasound.com/installdisks.htm, but skip the part of the installation that detects your card's IRQ and DMA as that will fail. One thing to note is that currently most games that use the GUS MIDI patches do not work.

# AdLib emulation

When the PicoGUS is loaded with the picogus-adlib.uf2 firmware, it is in AdLib emulation mode. The AdLib port is hard coded to 388h, the standard AdLib port. Most AdLib software will run. Accuracy is not perfect, but is better than SBOS... 😉

# MPU-401 emulation

When the PicoGUS is loaded with the picogus-mpu401.uf2 firmware, it is in MPU-401 emulation mode. This is only the result of about one night of work, so don't expect much. However, with some more work this should be a very good MPU-401 emulation.

The upper 3.5mm jack on the PicoGUS is the MIDI output port. This port uses the MIDI TRS "Type A" standard. Cables to this standard have the following wiring:

<img width="1050" alt="midi-trs" src="https://user-images.githubusercontent.com/1544908/206978489-8854036b-ce30-40fe-8d57-2d3fdd56a7a9.png">

The least expensive pre-made cable option in the US I've found is [this cable on Sweetwater](https://www.sweetwater.com/store/detail/0-COASTMidi--make-noise-0-coast-midi-cable-1-8-inch-trs-to-5-pin-midi). Sweetwater is a well-regarded musical instrument and equipment retailer, but be warned, their sales engineers are pretty enthusiastic...