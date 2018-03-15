## Part A. Writing to the Serial Monitor

**a. Based on the readings from the serial monitor, what is the range of the analog values being read?**

0 to 1023.

**b. How many bits of resolution does the analog to digital converter (ADC) on the Arduino have (hint: where might you look to find this sort of thing)? How many are you using with the range of values you're seeing?**

According to [the documentation](https://www.arduino.cc/en/Reference.AnalogReadResolution) for analogReadResolution(), AVR-based boards like our Arduino Metro Minis have 10-bit ADCs, which corresponds to the 0-1023 range of values we're reading. The Due, Zero and MKR Family boards are 12-bit, corresponding to a range from 0 to 4095.

## Part B. Voltage Varying Sensors

### 1. IR Distance Sensor

### 2. Accelerometer

