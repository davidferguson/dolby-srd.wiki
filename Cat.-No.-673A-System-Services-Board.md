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

The following is a snippet of the assembly ["FRED runtime program"](https://github.com/Cloosemore1/dolby-cat673A-program/blob/main/673a_fred_runtime.dis) that runs on the DSP56002 and controls the error correction process:
```
//Film Block Error Correction Subroutine @ $0200
$0200: CLR      A 
$0201: MOVE     A,X:(R3)
$0202: BCLR     #3,X:<<$FFE4        //Reset AHA4011B and begin initialization for first layer of ECC
$0203: MOVEP    #D30000,Y:<<$FFE0   //Set Erasure Multiplier
$0205: MOVEP    #940000,Y:<<$FFE0   //Set Error Threshold
$0207: MOVEP    #940000,Y:<<$FFE0   //Set Check Bytes - 20
$0209: MOVEP    #430000,Y:<<$FFE0   //Set Message Bytes - 67
$020B: MOVEP    #570000,Y:<<$FFE0   //Set Block Length - 87
$020D: MOVEP    #2C0000,Y:<<$FFE0   //Set Control Byte
$020F: BSET     #3,X:<<$FFE4        //End Reset/Initialization sequence
$0210: MOVE     #000057,N1
$0212: MOVE     #000C5C,R0
$0214: JSR      $132                //Clock first message block into AHA4011B
$0215: MOVE     R5,Y:$02            //Store number of erasures
$0216: MOVE     #000CB3,R0
$0218: JSR      $132                //Clock next message block into AHA4011B
$0219: MOVE     R5,Y:$03
...
```

```
//Error Correction Input Block Subroutine @ $0132
$0132: MOVE     #00,R5              //Erasure count starts at 0
$0133: MOVE     X:(R0)+,N3
$0134: DO       N1,$013C            //Loop executes N1 times, where N1 is the number of bytes in the ECC block
$0136: MOVE     X:(R3+N3),B
$0137: MOVE     X:(R0)+,N3
$0138: JCLR     #15,B1,$013B        //Erasure indicator for current byte of data. Active high
$013A: MOVE     (R5)+               //Increment erasure counter accordingly
$013B: MOVE     B1,Y:$FFE0          //Input B1 to AHA4011B
$013D: RTS
```
