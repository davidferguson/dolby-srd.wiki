## Encoders

Dolby developed three [SR•D](./Glossary-of-Terms#srd) encoders:

- The [[DS10 Encoder]] was the original encoder. It consists of two 4U rackmount units: the Studio Interface, and the Coder Unit. It needed to be connected to an IBM PC which would download the software onto the unit at startup, control it during operation, and record the output to a SCSI connected Magneto Optical disc drive.

- The [[DMU]] was the update of the DS10 that could also do the encoding of the analogue track too. Rather than being connected to an IBM PC, it had an internal computer and Magneto Optical disc drive.

- The [MME](./Glossary-of-Terms#mme) was a replacement to the DMU. Not much is known about this device.

## Decoders

There are three implementations of the [SR•D](./Glossary-of-Terms#srd) decoder for cinema use. Each of these performs the same task of SR•D decoding, however uses different circuit boards/designs to achieve it.

- The [[DA10 Decoder]] was the original decoder. Because SR•D, Dolby Digital, and [AC-3](./Glossary-of-Terms#ac3) were all new, everything had to be implemented with lots of DSPs (and possibly FPGAs and CPLDs).

- The [[DA20 Decoder]] was an update of the [DA10](./Glossary-of-Terms#da10). By this time, ASICs had been produced with the task of performing AC-3 decoding, and so Dolby was able to use these inside the decoder rather than lots of DSPs (although the [DA20](./Glossary-of-Terms#da20) still has quite a few DSPs in there!). The DA20 decoder is identical to the CP500 decoder. The CP500 can be thought of having a DA20 inside it, except without the D->A conversion at the end.

- The [[CP650 Decoder]] is the last SR•D decoder made by Dolby, and has all the SR•D decoding on a single board. Rather than using a ASIC for the AC-3 decoding, DSPs and CPLDs are used instead (which is a curious regression back to the DA10 design).

Additionally, the DA10 and DA20 decoders are capable of outputting at least part of the digital data via the serial port. This seems to have been used with some revisions of a SA10 surround-sound adapter to get surround data out and with Dolby ScreenTalk and possibly with 3rd party devices and automations that used the embedded timecode as documented in a [technical paper](https://github.com/davidferguson/dolby-srd/files/9694317/Interface_Del.pdf). Reportedly the CP650 can output similar data over the Ethernet port but the data format for this is not known.

The CP650 is capable of decoding the surround channels directly and can output them in analog via an option card.

## Other hardware

- The [[CA10]] was a 4U rackmount unit that would take the encoded file from an Encoder, and record that onto 35mm sound negative film using a special LED matrix and Westrex sound camera.