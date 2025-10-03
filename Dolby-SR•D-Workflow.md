So you're making the latest film, and you want to have it released and shown on 35mm film, with a [Dolby SR•D](./Glossary-of-Terms#srd) soundtrack. How does that all happen?


### Part 1: At the audio post house
With the sound mix for the film finalised, it's needed to create a Dolby [Printmaster](./Glossary-of-Terms#printmaster) of it. This is an encoding of the sound mix in [EC9](./Glossary-of-Terms#ec9)/[EC11](./Glossary-of-Terms#printec11aster) - the encoding format for [SR•D](./Glossary-of-Terms#srd). This can only be done using a Dolby [DS10](./Glossary-of-Terms#ds10) or [DMU](./Glossary-of-Terms#dmu), which Dolby do not sell, but instead loan to studios that meet their criteria. And additionally, it must be operated by a Dolby engineer. While some of the larger audio post facilities can meet these requirements and therefore can make a Printmaster in house, most do not so will need to send your audio mix away to a facility to have this conversion process done.

At the facility with the DS10/DMU, the Dolby engineer will convert your mix to EC9/EC11 using the DMU. The output of this conversion is a Printmaster. This is a set of files, that used to be stored on a Magneto Optical disc (it was the only format large enough to store the data in 1992), but is now commonly stored on a Compact Flash card, or simply sent over the Internet. These will be received by the original audio post facility.

The audio post facility then send the finished Printmaster onto the film lab, where 35mm prints are made.

### Part 2: At the film lab
Having received the Printmaster from the audio post facility, the film lab can now make film prints using it. In the traditional days of film, the lab would make a sound negative, which would be later on married to the picture negative to eventually create the positive release prints, however today most 35mm release prints are made on a Cinevator, which does the sound and picture in a single pass.

The Printmaster is loaded onto the computer connected to the [Dolby CA10](./Glossary-of-Terms#ca10). The CA10 is connected to the Cinevator (or in the traditional days, to a sound camera such as the Westrex 1231). The CA10 reads the EC9/EC11 encoded files from the Printmaster, and creates the [SR•D Blocks](./Glossary-of-Terms#srd-block) that the Cinevator then records onto the 35mm film.

In order to ensure that the sound camera/Cinevator keeps in sync with the audio, the CA10 will take a clocking signal which will ensure that it is outputting the data in sync with the film as it travels through the transport.

If the Printmaster also contains the [SVA](./Glossary-of-Terms#SVA) files in addition to the SR•D files, the CA10 outputs analog Left Total and Right Total audio, to be recorded as the analog track on the film. If the Printmaster does not contain these files, the analog audio can be provided by another source such as a mag dubber/follower.

The film lab then develops the film, and hey presto! You have a 35mm film with a SR•D soundtrack!

### Part 3: At the cinema

The newly made 35mm film with SR•D soundtrack arrives at a cinema. The cinema has a SR•D soundhead such as a [Cat. 699/700/701/702](./Glossary-of-Terms#cat-699700701702), and a SR•D decoder processor such as the [DA10](./Glossary-of-Terms#da10). When the cinema play the film, they run it through the SR•D soundhead, as well as the traditional analog soundhead. The SR•D soundhead is connected to the SR•D decoder processor, and the analog soundhead is connected to the cinema audio processor.

As the film runs through the SR•D soundhead, the SR•D Blocks are scanned by the CCD in the SR•D soundhead, and converted into two analog video signals, which are passed to the SR•D decoder processor. This then digitises these signals to form a digital representation of the SR•D Blocks in memory, runs them through the [concatenated code](./Glossary-of-Terms#concatenated-code) error correction, and to the EC9/EC11 decoding, where it is outputted as PCM digital sound. This then goes to a DAC, to convert it to analog audio, before being sent to the cinema audio processor.

If the SR•D decoder processor cannot recover the audio data from `<some number, possible 3 or 4>` consecutive blocks, it will signal the automation system to change the audio format from SR•D to the analog backup track.