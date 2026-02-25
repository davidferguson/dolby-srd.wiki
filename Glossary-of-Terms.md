- [AC-2](#ac-2)
- [AC-3](#ac-3)
- [ATSC A/52](#atsc-a52)
- [Bogus Blocks](#bogus-blocks)
- [CA10](#ca10)
- [Cat. 699/700/701/702](#cat-699700701702)
- [Concatenated Code](#concatenated-code)
- [DA10](#da10)
- [DA20](#da20)
- [DMU](#dmu)
- [DS10](#ds10)
- [Dynamic Loader](#dynamic-loader)
- [EC](#ec)
- [Error Rate](#error-rate)
- [Fixel](#fixel)
- [MME](#mme)
- [Printmaster](#printmaster)
- [Splice Cache](#splice-cache)
- [SR](#sr)
- [SR•D](#srd)
- [SR•D Block](#srd-block)

---

### AC-2

A backronym for Audio Codec 2, Advanced Codec 2, or Acoustic Coder 2; AC-2 is the codec developed by Dolby as an improvement on AC-1. It is the codec used on the [Printmaster](#printmaster) for [SR](#sr) audio.

### AC-3

A backronym for Audio Codec 3, Advanced Codec 3, or Acoustic Coder 3; AC-3 is the codec developed by Dolby to hold up to six discrete channels of sound. It is formalised in the standard [ATSC A/52](https://www.atsc.org/atsc-documents/a522012-digital-audio-compression-ac-3-e-ac-3-standard-12172012/). It is the codec used on the [Printmaster](#printmaster) for [SR•D](#srd) audio.

### ATSC A/52
The _Advanced Television Systems Committee_ published standard for [AC-3](#ac-3).

### Bogus Blocks
3 of every 128 [SR•D blocks](#srd-block) are not used for the [EC9/EC11](#ec) audio, and are instead a data channel for the [splice cache](#splice-cache) and [dynamic loader](#dynamic-loader).

### CA10
Dolby _Camera Adapter_ 10 - the `10` being 1s and 0s designating it a digital device. Used by film labs, it takes the [Printmaster](#printmaster) and converts it to the SR•D [SR•D blocks](#srd-block) to be recorded onto the film.

### Cat. 699/700/701/702
The soundhead for reading the the SR•D [SR•D blocks](#srd-block) off the 35mm film. There were several different models with small differences (eg. some with LED and older ones with incandescent lamps), but all had the same functionality. They output analog video signals and connect to the [DA20](#DA20).

### Concatenated Code
The type of error correction used by [SR•D](#srd). These are "a class of error-correcting codes that are derived by combining an inner code and an outer code". In the case of SR•D both the inner and outer codes are Reed Solomon.

### DA10
Dolby _Digital Adapter_ 10 - the `10` being 1s and 0s designating it a digital device. A rack-mount unit, this was the device installed in cinemas to take the the video input from a [SR•D](#srd) reader, and decode 6 channel analog audio. The DA10 would be connected to the main cinema processor such as the CP65. The DA10 was [reported to have issues](http://www.film-tech.com/ubb/f1/t004420.html), and was quickly replaced by the [DA20](#da20).

### DA20
Dolby _Digital Adapter_ 20 - the `20` being the upgrade from the [DA10](#da10). A rack-mount unit, this was the device installed in cinemas to take the the video input from a [SR•D](#srd) reader such as a [Cat. 699/700/701/702](#cat-699700701702), and decode 6 channel analog audio. The DA20 would be connected to the main cinema processor such as the CP65. Compared to the DA10, it was more reliable, used a Zoran IC for the Dolby Digital decoding, and displayed a [error rate](#error-rate) number.

### DMU
_Dolby Mastering Unit_. Used to encode analogue or digital audio into a Dolby [Printmaster](#printmaster). This likely replaced the earlier [DS10](#ds10). These are loaned from Dolby to mixing studios/audio post houses so that once a film audio has been finalised, it can be converted into the [SR•D](#srd) format on a Dolby [Printmaster](#printmaster). The DMU consists of a rack mount unit, as well as a remote control panel.

### DS10
Dolby _Digital ?_ 10 - the `10` being 1s and 0s designating it a digital device. Not currently known what the "S" in DS stands for. The original device to encode analogue audio (usually from a mag dubber/follower) into a Dolby [Printmaster](#printmaster). It consists of a 3U Coder Unit to perform the audio encoding and connect to a DOS PC program, and a 3U Studio Interface to connect to the studio audio equipment. The more modern [DMU](#dmu) performs this same action, but can accept digital audio input.

### Dynamic Loader
The [DA10](#da10) (and probably the [DA20](#da20) and CP650?) has the ability to perform updates to the [EC](#ec) by reading data from [bogus blocks](#bogus-blocks) in 35mm films. Once loaded from the film the DA10 would revert to analog whilst the update was performed, which was unpopular with cinema owners and distributors, meaning that only one update ever happened (I think? Or it could be that the DA10s were recalled, and then more updates were performed).

### EC

Engineering Code. The Dolby-internal name for the version of the codec used in [SR•D](#srd). This codec is the pre-cursor of what became [AC-3](#ac3), but is not compatible with it. Updates were performed using the [Dynamic Loader](#dynamic-loader). Three versions are known about:

- EC9
- EC11
- EC14: Possibly having the ability to automatically enable the Dolby Digital Surround EX decoding.

### Error Rate
The process of decoding [SR•D](#srd) involves error correction. The DA10 displays the "error rate" behind the front cover using an array of 8 LEDs, while The DA20 and CP500 display this same value as a number between `0` and `7`.

The numbers map to:
- `0`: 1 in 31250
- `0.`: 1 in 17857
- `1`: 1 in 10000
- `1.`: 1 in 5555
- `2`: 1 in 3125
- `2.`: 1 in 1785
- `3`: 1 in 1000
- `3.`: 1 in 555
- `4`: 1 in 132 (this is probably a typo in the manual, and should probably be 312)
- `4.`: 1 in 178
- `5`: 1 in 100
- `5.`: 1 in 55
- `6`: 1 in 31
- `6.`: 1 in 18
- `7`: 1 in 10

All of these "error rates" are correctable, meaning the audio will be reproduced as perfectly as if there were no errors. Any more than 1 in 10 errors will cause the audio to not be correctable. On the DA10 this is displayed as all 8 LEDs lit, and on the DA20/CP500 this is displayed as a "-" on the segment display.

### Fixel
A _film-element_ - similar to a pixel of an image. A single fixel refers to a single dot of a [SR•D](#srd) [SR•D block](#srd-block).

### MME

Music Mix Engineer - an apparent replacement to the [DMU](#dmu). Not much is known about this, but it appears to be a hardware device that does the job of a DMU, from online reports. It seems to have additional features such as FTP access. It is not clear whether it does the encoding in software or hardware. [[1]](https://gearspace.com/board/post-production-forum/532046-final-construction-yellow-box-studio-dub-stage-singapore.html#post5815738), [[2]](https://gearspace.com/board/post-production-forum/855504-quot-dolby-certified-quot-what-does-mean.html#post9260688), [[3]](https://web.archive.org/web/20240416064941/https://www.mmedolby.com/).

### Printmaster
The "golden master" for [SR•D](#srd) audio on 35mm for a film. Generated by a studio with a [DMU](#dmu), it consists of files stored originally on a Magneto Optical (MO) disk, but is now more common to be a Compact Flash card, or the files are delivered electronically.

### Splice Cache
[Bogus blocks](#bogus-blocks) would be used on a 35mm reel to cache the audio data for the section of the film at the end of the reel and the start of the next reel. These sections were likely to get damaged due to handling and wear, so caching the audio data allowed the audio to be uninterrupted even if the [SR•D blocks](#srd-block) at the end of the reel / start of the next one were unreadable.

### SR
Dolby _Spectral Recording_ - a noise reduction format for analog audio developed by Dolby in the 80s. As well as being used in professional audio studios, it was used for the analog track on 35mm film - the first films using it were _Innerspace_ and _Robocop_ in 1987. It is stored in the [AC-2](#ac-2) codec on the [Printmaster](#printmaster).

### SR•D
_Spectral Recording Dolby Stereo Digital_, the original name for Dolby Digital on 35mm. This project uses `SR•D` to mean Dolby Digital on 35mm film, including the audio compression and physical encoding on the 35mm film. As the name suggests, 35mm films with SR•D will always have a [SR](#sr) analog backup track.

### SR•D Block
The physical encoding of [SR•D](#srd) onto the 35mm film. Blocks are placed between the sprocket holes of the film on the side that is also used for analog audio. The blocks are made of up 76x76 [fixels](#fixel), and have the Dolby "double D" logo in the middle.