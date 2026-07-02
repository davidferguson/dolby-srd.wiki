The physical encoding of [SR•D](./Glossary-of-Terms#srd) onto 35mm film is in the form of [SR•D Blocks](./Glossary-of-Terms#srd-block). These are digital optical codes that are placed between the sprocket holes of the film on the side that is also used for analog audio. Each block is made of up 76x76 [fixels](./Glossary-of-Terms#fixel), and have the Dolby "double D" logo in the middle.

| 35mm Film Showing Dolby SR•D Blocks  | Close Up View of SR•D Block |
| ------------- | ------------- |
| <img src="https://github.com/davidferguson/dolby-srd/assets/13520342/6335c057-5c8d-4d50-a5d0-10e97a5577e5" alt="35mm Film Showing Dolby Digital Blocks" width="400">  |  <img src="https://user-images.githubusercontent.com/13520342/183057547-7b14d03d-1df9-4594-815c-f0847f428832.jpg" alt="35mm Film Showing Dolby Digital Blocks" width="400">  |

## Orientation
When reading SR•D Blocks, you want to hold the film so that the image is the correct way up, but flipped horizontally. The soundtrack should be on the right hand side. See the Dolby Digital trailer image above for an example - the image is horizontally flipped and soundtrack is on the right hand side.

## Encoding

### Bit encoding
A black fixel is a 0 (false), and a white fixel is a 1 (true).

### Byte encoding
To form a byte, fixels are arranged into 2x4 groups (2 fixels wide, 4 fixels high). The bits are ordered top to bottom, left to right, so the top leftmost fixel is bit 0, the one below that is 1, and so on with the top rightmost being 5, and the bottom rightmost being 7 - with bit 0 being the least significant bit, and bit 7 being the most significant bit.

The image below shows a section of a SR•D block, showing the bit-ordering of 10 bytes. Each byte is a different color (after the first 6 the color repeats), and the bit-ordering of each byte is annotated.

| Fixel bit ordering |
| ------------- |
| <img src="https://github.com/davidferguson/dolby-srd/assets/13520342/ff7b85f8-c0a8-4b1c-b7f4-269a0daab50a" alt="35mm Film Showing Dolby Digital Blocks" width="400"> |

Bytes are also interleaved, so each pair of bytes is swapped horizontally. This can be seen in the above image - the bytes should be read from left to right in the following order: ![](https://placehold.co/1x1/f00/f00) red, ![](https://placehold.co/1x1/0f0/0f0) green, ![](https://placehold.co/1x1/33f/33f) blue, ![](https://placehold.co/1x1/ff0/ff0) yellow, ![](https://placehold.co/1x1/0ff/0ff) cyan, ![](https://placehold.co/1x1/f0f/f0f) magenta (and then red, green, blue, yellow again).


## Error correction

The error correction used in SR•D blocks is a [concatenated code](./Glossary-of-Terms#concatenated-code), where both the inner and outer codes are Reed Solomon.
<br>

The properties of the Reed-Solomon code used are as follows:

* Defined over the finite field GF(2^8)
* Primitive polynomial: x^8 + x^7 + x^2 + x + 1
* First consecutive root: 120
* Generator root gap: 1
<br>
During decoding, the outer code is decoded first. The four 8x8 alignment patterns in the corners of the block are not protected by either code. This leaves 690 bytes protected by the first code. (In hardware, 8 message blocks of 87 bytes are run through the ECC IC for a total of 696 bytes, however 6 of the bytes are always zero and do not come from the film block). The image below shows the outer ECC encoding on the film block. Red bytes are ones which are not protected by the outer code, blue bytes are check bytes, and the remainder of the bytes are the actual protected "message".
<br>
<br>
<img width="608" height="608" alt="outer_code" src="https://github.com/user-attachments/assets/a8c6a53e-a5d5-47e4-ae78-2e5376c235b2" />
<br>
<br>
<br>
The inner code protects the resulting 530 message bytes from the outer code. Similarly to the first code, 3 message blocks of 177 bytes are passed in to the hardware, for a total of 531 bytes, but one of these bytes is always zero. The image below shows the inner ECC encoding on the film. The color coding is the same as above.
<br>
<br>
<img width="608" height="608" alt="inner_code" src="https://github.com/user-attachments/assets/ebbd00da-6d0a-48c5-a5a0-bda8bbb78c22" />
<br>
<br>
<br>
After both layers of error correction have been processed, the decoder deinterleaves the data from the film block back into the frame format used in the Printmaster .SRD file.

## Unused fixels

Each SR•D block is 76x76 fixels, leading to 5776 bits, and 722 bytes of data per block.

The markers in the corners of each SR•D block are cross-multiplied barker codes, and are used for the decoder to easily find the corners of each block from the analogue video stream. They do not contain any data, so can be discarded. Each block is 8x8 fixels (so 8 bytes), and therefore 32 bytes can be ignored.

The Dolby logo in the middle can also be ignored. When Dolby were doing their initial tests for Dolby Digital, they gave select theatres a strip of blank film, to be added between trailers and the main feature. They then collected this back, and analysed it to determine where the least print wear was, to find the best location for digital data. They found that between the sprockets was the best place, however there was a bit of wear exactly in the middle of each area, so that shouldn't be used for storing data. Presumably someone then thought that if that area wasn't for actual data, it could be used for the Dolby logo instead. The Dolby logo is 12x12 fixels (18 bytes) and can also be ignored.

This results in 672 (722 - 32 - 18) bytes containing usable data.

## Data streams

The Dolby Digital patent mentions that the system contains three data streams, so all of these must be contained in the blocks:

1. The 6 channels of audio (x5 20kHz, and x1 125hz subwoofer)
2. A 2400 bps data channel
3. A 9600 bps data channel

#### 6 channel audio data

TODO. It is not yet known how or where this data is stored.

#### 2400 bps data channel

The 2400 bps data channel is likely (but not confirmed to be) the timing/synchronisation information used by Dolby ScreenTalk. 

The Dolby technical paper [Synchronization of External Equipment to the DA10/DA20/CP500](/davidferguson/dolby-srd/files/9694317/Interface_Del.pdf) describes that on the output of the RS232 serial, there is a 24 bit word containing the SR•D block number, and the reel number.

If the 2400 bps number from the patent is accurate to the final system, then the bits per block would be 2400/(24*4)=25, which is enough for this 24 bit word, plus a parity bit.

Data placement and encoding information about this channel is described below in the [Reel and block number](#reel-and-block-number) data placement section.

#### 9600 bps data channel

The 9600 bps data channel is likely the contents of the [bogus blocks](./Glossary-of-Terms#bogus-blocks) that form the Splice Cache and Dynamic Loader.

We know that 3 of every 128 blocks are bogus blocks. With 96 blocks per second, this means there are 2.25 bogus blocks a second. With 672 bytes = 5376 bits per block, this means there is an absolute maximum of 12096 bits per second from the bogus blocks, however some of that will be for the two layers of the Reed Solomon concatenated code. Without knowing the level of error correction we cannot know for sure how much usable data from the bogus blocks there is, but 9600 bits from 12096 sounds plausible.

As described below, you can identify bogus blocks from regular blocks by checking for the presence of the `DOLBY SR*D` ASCII text in the block.

## Data placement

### ASCII text

Non-bogus blocks contain the ASCII string `DOLBY SR*D` in their block. This is contained at block positions (28,11) to (37,11), and can be seen in the image below:

| SR•D Block with the ASCII positions highlighted and decoded  | Close up of decoded ASCII data |
| ------------- | ------------- |
| <img src="https://github.com/davidferguson/dolby-srd/assets/13520342/887a9226-800c-4751-8fe7-3458e27c2813" alt="Dolby Digital block, with bytes 28,11 to 37,11 highlighted and decoded" width="400">  |  <img src="https://github.com/davidferguson/dolby-srd/assets/13520342/9c4888d3-aa1b-4437-a274-7f1586aee3eb" alt="Close up of decoded ASCII data" width="400">  |

Decoding this ASCII, we get:
- Byte 0 = `0b01001111` = 79 = `O`
- Byte 1 = `0b01000100` = 68 = `D`
- Byte 2 = `0b01000010` = 66 = `B`
- Byte 3 = `0b01001100` = 76 = `L`
- Byte 4 = `0b00100000` = 32 = ` `
- Byte 5 = `0b01011001` = 89 = `Y`
- Byte 6 = `0b01010010` = 82 = `R`
- Byte 7 = `0b01010011` = 83 = `S`
- Byte 8 = `0b01000100` = 68 = `D`
- Byte 9 = `0b00101010` = 42 = `*`

And finally interleaving the bytes by swapping every pair, leaves us with the order: 1, 0, 3, 2, 5, 4, 7, 6, 9, 8: and the final ASCII text: `DOLBY SR*D`.

The [srd-recognize](/davidferguson/dolby-srd/tree/main/src/srd-recognize) python script included in this repo will decode the bytes at these locations, and display the text recognised. Note that no error correction is performed on them, so the output printed may not be correct.

### Reel and block number

Each block (including bogus blocks) contain a reel and block number. The Dolby technical paper [Synchronization of External Equipment to the DA10/DA20/CP500](/davidferguson/dolby-srd/files/9694317/Interface_Del.pdf) describes their encoding into three bytes (upper, middle, lower), 18 bits of which are for the block number, and 6 bits of which are for the reel number.

These bytes are contained at block positions (25,11) to (27,11), just before the ASCII text described above:
- (25,11): lower
- (26,11): upper
- (27,11): middle

By combining these bytes together into a 24 bit word, and the extracting the lower 18 bits, and the upper 6 bits, we can retrieve the block and reel numbers respectively.

The position in the block is highlighted below:

| SR•D Block with the reel and block number position highlighted  | Close up of decoded reel and block data |
| ------------- | ------------- |
| <img src="https://github.com/davidferguson/dolby-srd/assets/13520342/d4b73cb4-622c-4ce6-ab25-97a4f5c07935" alt="Dolby Digital block, with bytes 25,11 to 27,11 highlighted and decoded" width="400">  |  <img src="https://github.com/davidferguson/dolby-srd/assets/13520342/ea89f7a4-0b8a-4efc-a3dd-64f1d273a3a8" alt="Close up of decoded reel and block numbers" width="400">  |

Decoding this data, we get:
- lower:  `0b11110100`
- upper:  `0b00000100`
- middle: `0b00000000`

And therefore:
- the 24 bit word =  `0b000001000000000011110100`
- the reel number =  `0b000001` = 1
- the block number = `0b000000000011110100` = 244

The [srd-recognize](/davidferguson/dolby-srd/tree/main/src/srd-recognize) python script included in this repo will do this decoding, and print out the block and reel number of any input image. Note that no error correction is performed on them, so the output printed may not be correct.