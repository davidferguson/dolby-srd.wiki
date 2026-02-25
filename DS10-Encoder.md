## Functions

### Studio Interface

1. Takes 6 channels of analog audio from the studio console (cards 1, 2, 3), converts them to digital bitstreams (card 4), and transmits that to the Coder Unit (card 5).
2. Takes a 6 channel digital audio stream from the Coder Unit (card 7), converts that to analog audio (card 8), which is:
    1. Sent to the console (cards 9, 10, 11).
    2. Sent to the meter bridge (card 12).

### Coder Unit

1. Takes 6 channels of digital audio from the Studio Interface (card 19)
2. Encodes that using the DSP cards, and sends it to the IBM PC over the 37 way cable (card 12)
3. Decodes the encoded data using the DSP cards, and sends the digital audio to the Studio Interface (card 2)

Unfortunately it is not known the exact purposes of the DSP cards, or what steps they perform in the process. However from the page on the [[CA10]] we know that the [Concatenated Code](./Glossary-of-Terms#concatenated-code) and [SR•D 76x76 block](./Glossary-of-Terms#srd-block) formatting is done on that device, so it will not be done here.

We can therefore assume that the Coder Unit encodes the data into the AC-3 format, in the EC container/format, and then sends this to the connnected PC, where it writes it to the MO disc drive.

## Cards

### Studio Interface

1. **Input Protection Limiter (Cat. No. 623)**

   Two channel (L/R) analog audio limiter protection.

2. **Input Protection Limiter (Cat. No. 623)**

   Two channel (LS/RS) analog audio limiter protection.

3. **Input Protection Limiter (Cat. No. 623)**

   Two channel (C/SW) analog audio limiter protection.

4. **ADC (Cat. No. 612)**

   Six channel analog to digital converter.

5. **OPTO RX (Cat. No. 637)**

   6 channel digital audio opto-isolated receiver from Coder Unit.

6. _Empty_

7. **OPTO TX (Cat. No. 638)**

   6 channel digital audio opto-isolated transmitter to Coder Unit.

8. **DAC (Cat. No. 624)**

   6 channel digital to analog converter.

9. **Line Output Driver (Cat. No. 643)**

   2 channel line level output driver, to console.

10. **Line Output Driver (Cat. No. 643)**

    2 channel line level output driver, to console.

11. **Line Output Driver (Cat. No. 643)**

    2 channel line level output driver, to console.

12. **Meter Output Driver (Cat. No. 614)**

    6 channel output to meter bridge.

13. _Empty_
14. _Empty_
15. _Empty_
16. _Empty_
17. _Empty_
18. _Empty_
19. _Empty_
20. _Empty_
21. _Empty_

### Coder Unit

1. _Empty_
2. **OPTO TX (Cat. No. 638)**

   6 channel digital audio opto-isolated transmitter to Coder Unit.

3. _Empty_
4. **DSP Card (Cat. No. 621)**
5. **DSP Card (Cat. No. 621)**
6. **DSP Card (Cat. No. 621)**
7. **DSP Card (Cat. No. 621)**
8. **DSP Card (Cat. No. 621)**
9. **Bypass Card (Cat. No. 622)**
10. _Empty_
11. **Cat. 645**
12. **Crate/PC Interface (Cat. No. 615)**

    Interface card to IBM PC over 37 way ribbon cable.

13. **Bypass Card (Cat. No. 622)**
14. **Bypass Card (Cat. No. 622)**
15. **DSP Card (Cat. No. 621)**
16. **DSP Card (Cat. No. 621)**
17. **DSP Card (Cat. No. 613)**
18. **DSP Card (Cat. No. 621)**
19. **OPTO RX (Cat. No. 637)**

    6 channel digital audio opto-isolated receiver from Studio Interface.

20. _Empty_
21. _Empty_

### Other

0. **Remote Box (Cat. No. 648)**

   Connects to the Cat. No. ~~615~~ 616 (manual diagram lists 615, but it is 616) in the IBM PC