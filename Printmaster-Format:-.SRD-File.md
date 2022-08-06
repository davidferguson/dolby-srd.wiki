As explained in the [[Printmaster Format]], one of the files contained on the [Printmaster](./Glossary-of-Terms#printmaster) created by the [DMU](./Glossary-of-Terms#dmu) is a set of `.SRD` files. There is one of these files for every reel of audio.

An [example `.SRD` file](davidferguson/dolby-srd/tree/main/files/printmaster/tonefile.srd) is provided in this repo. This was created recently (2020) on a DMU, and is of a 1kHz tone that is played on all 5 channels and a 80Hz tone on the subwoofer channel. There may also be a section of silence at the start and end of the audio.

## Frame Structure
When viewed in a hex editor, a clear frame structure is visible. Frames are 512 bytes long, begin with the byte sequence `0x372B3869`, and end with the sequence `0x00000331`. In the `tonefile.srd` example file, there are 18,750 frames total.

## Frame Contents
Each frame includes the ASCII text `DOLBY SR*D` towards the end of each frame (at byte offset 484 of each frame).