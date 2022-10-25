# Setting IRQ/DMA jumpers

Choose a free IRQ and DMA on your system. A single jumper sets the IRQ, and two jumpers are used to set the DMA. In the following image, the jumpers are set for IRQ 5 and DMA 1.

![jumpers](https://user-images.githubusercontent.com/1544908/197695585-e54e5560-c1c1-41b9-8023-5f44b8ccc8c9.jpg)

# Set the ULTRASND environment variable

Set the ULTRASND environment variable by placing the following in your `autoexec.bat` or temporarily on the DOS prompt, where `x` is the configured DMA and `y` is the IRQ. Note that the released firmware for PicoGUS is currently set to port 240. Alternate builds for different ports will be made available in the future.

`SET ULTRASND=240,x,x,y,y`

# Run PGUSINIT.EXE

The software release archive available at https://github.com/polpo/picogus/releases includes the PGUSINIT.EXE program which will detect and initialize the PicoGUS. If running it reports success, your PicoGUS is working!

In the future, PGUSINIT.EXE will have options to enable/disable certain features in the firmware to work around compatibility issues, etc.

On a real GUS, you'd run ULTRINIT.EXE to initialize the card. Some versions of ULTRINIT do run on the PicoGUS, but I recommend using PGUSINIT instead.

# Run some GUS software!

Pick a program from the [[Compatibility list]] page to run to put your PicoGUS through its paces!

Some software needs the GUS software installed for MIDI patches, typically games with MIDI music. You can install the GUS_411.zip file available at http://www.gravisultrasound.com/installdisks.htm, but skip the part of the installation that detects your card's IRQ and DMA as that will fail. One thing to note is that currently most games that use the GUS MIDI patches do not work.