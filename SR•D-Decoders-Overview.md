There are three implementations of the [SR•D](./Glossary-of-Terms#srd) decoder for cinema use. Each of these performs the same task of SR•D decoding, however uses different circuit boards/designs to achieve it.

- The [[DA10 Decoder]] was the original decoder. Because SR•D, Dolby Digital, and [AC-3](./Glossary-of-Terms#ac3) were all new, everything had to be implemented with lots of DSPs (and possibly FPGAs and CPLDs).

- The [[DA20 Decoder]] was an update of the [DA10](./Glossary-of-Terms#da10) by this time, ASICs had been produced with the task of performing AC-3 decoding, and so Dolby was able to use these inside the decoder rather than lots of DSPs (although the [DA20](./Glossary-of-Terms#da20) still has quite a few DSPs in there!). The DA20 decoder is identical to the CP500 decoder. The CP500 can be thought of having a DA20 inside it, except without the D->A conversion at the end.

- The [[CP650 Decoder]] is the most modern (~2000) SR•D decoder made by Dolby, and has all the SR•D decoding on a single board. Rather than using a ASIC for the AC-3 decoding, DSPs and CPLDs are used instead (which is a curious regression back to the DA10 design).