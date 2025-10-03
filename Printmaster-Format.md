The [DMU](./Glossary-of-Terms#dmu) creates a [Printmaster](./Glossary-of-Terms#printmaster) from a 6 channel (5.1) analog or digital source, that is sent to the lab to use in the [CA10](./Glossary-of-Terms#ca10) to record the [SR•D](./Glossary-of-Terms#srd) onto the film.

## Storage
The Printmaster consists of several computer files stored on a storage medium. Originally the storage medium was Magneto Optical (MO) disc - a form of writable media that could store a few gigabytes, which in the early 90s when Dolby Digital was developed was a large amount of data. In the 2010s (ish) Dolby has added support for using Compact Flash cards instead of MO discs, and also allows the sending of the raw files contained in the Printmaster.

## Files
The Printmaster contains several different files for each reel of the movie. Movies are split into reels of max length ~2000ft - which is about 22 mins of runtime - and the audio is considered separately for each of these.

For each movie reel, the Printmaster contains:
- **a `.SRD` file**

    The `.SRD` file contains the [EC9](./Glossary-of-Terms#ec9)/[EC11](./Glossary-of-Terms#ec11) encoded [SR•D](./Glossary-of-Terms#srd) audio for the reel. It is not known if this file is a container/wrapper of the EC9/EC11 codec, or a raw file containing it. More information about this file format is available on the [[Printmaster Format: .SRD File]] page.

- **a `.CAT` file**

    The `.CAT` file contains information about the movie and file name. This is likely a legacy artifact from the days of DOS where filenames were limited to 8 characters, with a three character extension.

- **a `.LOG` file**

    The `.LOG` file contains a plaintext log of the run from the DMU that was used to create the audio from this reel. It will contain information such as the timestamp of creation, the number of blocks written, the username of the operator of the DMU, etc.

- **Optionally: a `.SVA file`**

    The `.SVA` file contains a digital encoding of the SR encoded two analog channels (LtRt) that will be recorded onto the film. SVA is Stereo Variable Area - the most common type of analog soundtrack on 35mm these days. The format of this file appears similar to the `.SRD file`, and more information about it can be found on the [[Printmaster Format: .SVA File]] page. This file is apparently optional. If this file is omitted, then the lab is instead sent the analogue track in another way (fullcoat mag film, digital WAV, etc.) and the lab is responsible for converting it to the 4:2 matrix and performing the SR encoding, before recording it on the film.

The Printmaster also contains a few other files:

- **A `dsp-boot.bin` file**

    Presumably this is a ROM file for a DSP - but for what? Maybe something in the CA10? The AC3 and AC2 cards in the CA10 get their data from other files here, maybe the system services card gets its data from this?

- **A `dsp.ldc` file** 

    No clue what this is or what it's for, but the file contents start with the text `#define DSP_LDC_VERSION      "1.4.0.2"` before continuing with binary data.

- **A `dyn.ldr` file**

    Contains the current [Dynamic Loader](./Glossary-of-Terms#dynamic-loader) data.

- **A `PROTECT.DMU` file**

    Zero bytes, likely a lock file?

- **`srd_e5.ehx` and `srd_d4.ehx` files**

    The programs that run the AC3 decoder DSP cards in the [CA10](./Glossary-of-Terms#ca10), for the [SR•D](./Glossary-of-Terms#srd) monitoring. The CA10 will automatically update its coders if the version on the MO disk is different to that currently resident. It will also reboot as a matter of course if the disk is old.

- **`sva_e3.ehx`, `sva_d2.ehx` and `sva_d1.ehx` files**

    The programs that run the AC2 decoder DSP cards in the [CA10](./Glossary-of-Terms#ca10) for the [SVA](./Glossary-of-Terms#sva) monitoring. The CA10 will automatically update its coders if the version on the MO disk is different to that currently resident. It will also reboot as a matter of course if the disk is old.

- **A `?.MEP` file** - Where `?` is the project ID.

    This file contains metadata about the project, such as the `projectName`, the `encDolbyDigitalMode` (which can be EC11 - or presumably EC9) and `associatedReels`

## Example Printmaster
An [example of the Printmaster files](/davidferguson/dolby-srd/tree/main/files/printmaster) is included in the repo. This was created recently (2020) on a DMU.

These files are a test tone - on the `.SRD` a 1kHz tone that is played on all 5 channels and a 80Hz tone on the subwoofer channel, and on the `.SVA` a SR-encoded 1kHz tone is played on both the left and right track.