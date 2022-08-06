[EC9](./Glossary-of-Terms#ec9) and [EC11](./Glossary-of-Terms#ec11) are the internal names at Dolby for the digital package for [SR•D](./Glossary-of-Terms#srd). It is believed that EC9/EC11 refers to the entire digital package for SR•D, not just the raw, encoded digital audio stream (the codec) - so that includes the metadata, the data for the splice cache, the dynamic loader data, etc.

Little information is available about this format, however it is a pre-cursor to [AC-3](./Glossary-of-Terms#ac3) - however they are **not compatible**.

EC11 is the updated version of EC9 (but it is not known what the update brought in terms of fixes or new features). It is possible that EC11 more closely resembles AC-3, due to the AC-3 specification being published and adopted by the time EC11 was released. It is likely that EC11 was published to existing [DA10s](./Glossary-of-Terms#da10) using the [Dynamic Loader](./Glossary-of-Terms#dynamic-loader) ability of SR•D.

It is likely that EC9/EC11 are very similar to AC-3. The [DA20](./Glossary-of-Terms#da20) Dolby processor uses a Zoran ZR38500 DSP to perform the EC9/EC11 decoding, which is a chip that is described as a `Six-Channel Dolby Digital Surround Processor`, and was commonly found in DVD players which had to perform AC-3 decoding.

As described in the [Printmaster Format page](./Printmaster-Format), the Dolby [Printmaster](./Glossary-of-Terms#printmaster) contains a `.SRD` file, but it is not known if this is a container/wrapper of the EC9/EC11 format, or a raw file of it.