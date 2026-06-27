## Functionality
The System Services Card controls the boot sequence for the DA-20. The onboard ROM contains the software modules for itself and the other cards in the system. 

During playback, the card takes in alternating streams of 722 thresholded bytes from each of the DSP cards, one for each film block. It then performs de-interleaving and error correction before sending the data on to the AC3 decoder card.

Additionally, this card handles the serial port output, and the software update functionality over the same serial port.

## Components
* Motorola DSP56002 (Main Processor)
* AHA4011B (Reed-Solomon Error Correction)
* Atmel AT29C010A (Program ROM)

## DSP56002
On system boot, the Motorola DSP56002 executes the program stored in its internal bootstrap ROM. The bootstrap program loads a 512, 24-bit word user program starting at address $C000 in the byte-wide external program ROM. Each word is assembled from three bytes in the ROM, ordered little endian. On the System Services Card, some logic maps $C000 to $4000. 

This initial user [boot program](https://github.com/Cloosemore1/dolby-cat673A-program/blob/main/673a_boot.dis) performs a checksum on the contents of the entire program ROM, then loads the [Second Stage Loader program](https://github.com/Cloosemore1/dolby-cat673A-program/blob/main/673a_second_stage_loader.dis).

## AHA4011B
The AHA4011B performs error detection/correction. The DSP56002 drives the chip control lines, and the input data stream is loaded from the DSP external RAM.

A concatenated ECC is utilized, with both layers being Reed-Solomon. To accomplish this, the data is passed through the same chip twice. The chip requires initialization parameters to be clocked in twice for each film block, once for the first layer and once for the second.

The first layer of error correction is performed on 8 message blocks totaling 696 bytes, resulting in 536 corrected data bytes. The initialization parameters for the first layer are as follows:

* Erasure Multiplier - 0xD3
* Error Threshold - 20
* Check Bytes - 20
* Message Bytes - 67
* Block Length - 87
* Control Byte - 0x2C

The second layer of error correction is performed on 3 message blocks totaling 531 bytes, resulting in 471 corrected data bytes. The initialization parameters for the second layer are as follows:

* Erasure Multiplier - 0xD9
* Error Threshold - 20
* Check Bytes - 20
* Message Bytes - 157
* Block Length - 177
* Control Byte - 0x2C