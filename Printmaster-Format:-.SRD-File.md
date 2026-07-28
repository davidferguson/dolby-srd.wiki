As explained in the [[Printmaster Format]], one of the files contained on the [Printmaster](./Glossary-of-Terms#printmaster) created by the [DMU](./Glossary-of-Terms#dmu) is a set of `.SRD` files. There is one of these files for every reel of audio.

An [example `.SRD` file](davidferguson/dolby-srd/tree/main/files/printmaster/tonefile.srd) is provided in this repo. This was created recently (2020) on a DMU, and is of a 1kHz tone that is played on all 5 channels and a 80Hz tone on the subwoofer channel. There may also be a section of silence at the start and end of the audio.

## Frame Structure
When viewed in a hex editor, a clear frame structure is visible. Frames are 512 bytes long, and contain the following data:

> Bytes 0-3: Sync Word - `0x372B3869`\
> Bytes 4: Container Type - 0x0B SR-D audio | 0x09 SVA/filler \
> Bytes 5: Container Sub Type - 0x05 SR-D audio | 0x0A SVA/filler \
> Bytes 6: Region Marker -   0x00 audio | 0xFF filler   \
> Bytes 7-9: 24-bit BE packet ordinal record stream position b7 = (n >> 16) & 0xFF     b8 = (n >> 8) & 0xFF     b9 = n & 0xFF \
> Bytes 10-41: Padding Bytes - `0x00`\
> Bytes 42-43: Constant `0x4499`\
> Bytes 44-45: Block Type (Audio=`0xFB0B`)\
> Bytes 46-475: Audio Payload Data \
> Bytes 476-477: Checksum \
> Bytes 478-480: Reel/Block Number - \
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b[478] = (block number >> 8) & 0xFF \
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b[479] = (reel number << 2) | ((block number >> 16) & 0x03)     ← high 6 bits = reel, low 2 = counter bits 16-17 \
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b[480] = block number & 0xFF \
> Bytes 481-483: Padding Bytes - `0x00`\
> Bytes 484-493: `DOLBY SR*D` ASCII\
> Bytes 494-511: Dolby "Double D" Logo, interleaved from its appearance on the film blocks


When the "padding" bytes are removed, each printmaster frame contains 471 bytes of data. In the `tonefile.srd` example file, there are 18,750 frames total.\
Since `.SRD` files contain audio blocks only, and not bogus blocks, the file runs at a rate of 93.75 frames/blocks per second. Not all of the blocks in the file are valid - valid blocks can be determined by a valid reel/block number and the presence of the `0x4499FB0B` word starting at byte 42.
