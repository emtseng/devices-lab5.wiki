### State diagram

### Reading and writing values to the Arduino EEPROM

**a. How many byte-sized data samples can you store on the Atmega328?**

The Atmega328 has 1024 bytes of internal EEPROM memory, so it can store 1024 byte-sized data samples.

**b. How would you get your analog data from the ADC to be byte-sized?**

The ADC provides 10-bit data, aka 0-1023 range of analog values. Since 1 byte ~ 8 bits, you could map the 10-bit data to 8 bits (the 0-1023 range to 0-255) by dividing by 4.

### Data logger


