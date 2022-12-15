Want to add a compatibility report to this list? Please [open an issue](https://github.com/polpo/picogus/issues/new).

Key:
🟢 - Perfect
⚠️ - Works with issues
🛑 - Does not work at all

**Compatibility as of firmware v0.2.0**

# Demos

| Status | Name | Notes |
|---|---|---|
| 🟢 | 303 by Acme | sound glitch at beginning of demo, same behavior with real GUS |
| 🟢 | Aeon Drift by Disaster Area | |
| 🟢 | Aquaphobia by RealTech | |
| 🟢 | Astral Blur by The Black Lotus | |
| 🟢 | Bomb by Impact Studios | |
| 🟢 | Boost by Doomsday | |
| 🟢 | Caero by Plant and EMF | |
| 🟢 | Contrast by Oxygene | |
| 🟢 | Crystal Dream II by Triton | Some reports of freezing - maybe fixed by FW v0.1.0? |
| 🟢 | DX Project by RealTech | |
| 🟢 | Deesbab by Orange | |
| 🟢 | Facts of Life (House part) by Witan | |
| 🟢 | Fluid Motion by Valhalla | |
| 🟢 | Genocyd by GMF | |
| 🟢 | Headache by Psychic Link | |
| 🟢 | Heartquake by Iguana | |
| 🟢 | Jizz by The Black Lotus | |
| 🟢 | Juice by Psychic Link | |
| 🟢 | Lasse Reinbøng by Cubic Team & $eeN | |
| 🟢 | Legend by Impact Studios | |
| 🟢 | Machines of Madness by Cubic Team | |
| 🟢 | Megablast by Orange | |
| 🟢 | Mindtrap by Trauma | |
| 🟢 | My Summer Demo by Byterapers | |
| 🟢 | Paper by Psychic Link | |
| 🟢 | Pump by Iguana | |
| 🟢 | Robot by Orange | |
| 🟢 | Robotnik by Rage | |
| 🟢 | Solstice by Valhalla | |
| 🟢 | Stash by The Black Lotus | |
| 🟢 | Sunflower by Pulse | |
| 🟢 | Super Television by Orange | |
| 🟢 | Television by Orange | |
| 🟢 | Transgression 2 by MFX | |
| 🟢 | Unreal by Future Crew | |
| 🟢 | Verses by EMF | |
| 🟢 | X14 by Orange | |
| 🟢 | Xtal by Complex | |
| 🟢 | bakkslide 7 by Hellcore & Omnicolour | |
| 🟢 | cöncept by Ümlaüt Design | |
| ⚠️ | Disgust by Camorra | Credits at the end have strange timing |
| ⚠️ | Dope by Complex | Run `PGUSINIT /a 8` before running demo if audio hangs during playback |
| ⚠️ | Inside by CNCD | DMA sample upload must be disabled by running setup.exe, otherwise plays perfectly |
| ⚠️ | Second Reality by Future Crew | clicks and pops in the audio, not all the time |
| ⚠️ | The Secret Life of Mr. Black by Orange | Run `PGUSINIT /a 256` before running demo |
| 🛑 | Babylon by Psychic Monks | no sound or playback occurs with samples already in RAM |
| 🛑 | Not Foolish 2 by Green Grapes | Freezes at beginning of demo |
| 🛑 | Stars by Nooon | Uses DMA, but worked on prototype PicoGUS hardware |
| 🛑 | State of Mind by Bomb | Uses DMA for audio streaming |
| 🛑 | te-2rb by tpolm | No sound, gets stuck at beginning of demo |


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

Many games use DMA for sample upload and/or streaming audio playback so are not expected to work 100% currently. Tread carefully!

| Status | Name | Notes |
|---|---|---|
| 🟢 | Epic Pinball | |
| 🟢 | Jazz Jackrabbit | |
| 🟢 | Xixit | |
| ⚠️ | Star Control II | DMA sample upload works, kind of. Glitches in samples |
| 🛑 | Doom | Fails with message: `Dude.  The GUS ain't responding.` | 

# Utilities

| Status | Name | Notes |
|---|---|---|
| 🟢 | GUSDUMP by Firelight | |
| ⚠️ | ULTRINIT | some versions run, some don't. Use PGUSINIT instead. |