Want to add a compatibility report to this list? Please [open an issue](https://github.com/polpo/picogus/issues/new).

Key:
🟢 - Perfect
⚠️ - Works with issues
🛑 - Does not work at all

# Demos

| Status | Name | Notes |
|---|---|---|
| 🟢 | Crystal Dream II by Triton | Some reports of freezing |
| 🟢 | Headache by Psychic Link | |
| 🟢 | Juice by Psychic Link | |
| 🟢 | Paper by Psychic Link | |
| 🟢 | Robot by Orange | |
| 🟢 | Legend by Impact Studios | |
| 🟢 | Verses by EMF | |
| 🟢 | 303 by Acme | sound glitch at beginning of demo, same behavior with real GUS |
| 🟢 | Facts of Life (House part) by Witan | |
| 🟢 | bakkslide 7 by Hellcore & Omnicolour | |
| 🟢 | cöncept by Ümlaüt Design | |
| 🟢 | Bomb by Impact Studios | |
| 🟢 | Xtal by Complex | |
| 🟢 | Deesbab by Orange | |
| 🟢 | The Secret Life of Mr. Black by Orange | |
| 🟢 | Megablast by Orange | |
| 🟢 | Super Television by Orange | |
| 🟢 | Transgression 2 by MFX | |
| 🟢 | Unreal by Future Crew | |
| 🟢 | Astral Blur by The Black Lotus | |
| ⚠️ | Dope by Complex | audio playback randomly hangs during demo |
| ⚠️ | Inside by CNCD | DMA sample upload must be disabled by running setup.exe, otherwise plays perfectly |
| ⚠️ | Second Reality by Future Crew | clicks and pops in the audio, not all the time |
| ⚠️ | Television by Orange | Hangs on title screen or transition after credits |
| 🛑 | Stars by Nooon | Worked on prototype PicoGUS hardware |
| 🛑 | Babylon by Psychic Monks | no sound or playback occurs with samples already in RAM |
| 🛑 | Sea Robot of Love by Orange | hangs at beginning of demo |
| 🛑 | X14 by Orange | hangs at beginning of demo |
| 🛑 | te-2rb by tpolm | no sound |

# Trackers

| Status | Name | Notes |
|---|---|---|
| 🟢 | Scream Tracker 3.21 | |
| ⚠️ | Impulse Tracker 2.14 | changes sampling rate on the fly as channel count changes. Songs play but it results in strange effects |

# Module players

| Status | Name | Notes |
|---|---|---|
| 🟢 | CapaMod | Start with `/NDM /TMR` to disable DMA upload and IRQs |
| 🟢 | Cubic Player | Edit `cp.ini` to disable DMA upload and IRQs |
| ⚠️ | Mod Master XT | playback has issues |

# Games

Many games use DMA for sample upload and/or streaming audio playback so are not expected to work currently. Tread carefully!

| Status | Name | Notes |
|---|---|---|
| 🟢 | Xixit | |
| 🟢 | Jazz Jackrabbit | |
| 🛑 | Doom | Fails with message: `Dude.  The GUS ain't responding.` | 

# Utilities

| Status | Name | Notes |
|---|---|---|
| 🟢 | GUSDUMP by Firelight | |
| ⚠️ | ULTRINIT | some versions run, some don't. Use PGUSINIT instead. |