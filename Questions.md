## Part A. Writing to the Serial Monitor

**a. Based on the readings from the serial monitor, what is the range of the analog values being read?**

0 to 1023.

**b. How many bits of resolution does the analog to digital converter (ADC) on the Arduino have (hint: where might you look to find this sort of thing)? How many are you using with the range of values you're seeing?**

According to [the documentation](https://www.arduino.cc/en/Reference.AnalogReadResolution) for analogReadResolution(), AVR-based boards like our Arduino Metro Minis have 10-bit ADCs, which corresponds to the 0-1023 range of values we're reading. The Due, Zero and MKR Family boards are 12-bit, corresponding to a range from 0 to 4095.

The range of values we can see spans the entire possible range, which indicates all 10 are being used.

## Part B. Voltage Varying Sensors

### 1. IR Distance Sensor

**a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?**

The Serial readout from the sensor's analog input starts fairly low, fluctuating around 20-60. When a piece of paper or a hand is placed directly in front of it, approx 1 inch from the surface, sensor values jump to ~350-450. Moving my hand about an inch higher jumps values to 600-700, where they remain until ~6 inches from the sensor, where values drop back down to the 250-400 range.

A rough sketch:

![](https://dl.dropboxusercontent.com/s/f3ekonvx0froxnr/IR%20graph.jpg?dl=0)

This is roughly in line with the example behavior on the sensor's datasheet, where voltage peaks at ~10 cm, or ~4 inches, before decreasing asymptotically to 0.5. 

![](https://acroname.com/sites/default/files/u9/sharp_13.jpg)

### 2. Accelerometer

![](https://dl.dropboxusercontent.com/s/t7rufpi1bm2tw7l/Accelerometer.jpg?dl=0)

Adapted code:

```c++

//include LCD library:
#include <LiquidCrystal.h>

//init LCD interface
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

// these constants describe the pins. They won't change:
const int xpin = A2;                  // x-axis of the accelerometer
const int ypin = A1;                  // y-axis
const int zpin = A0;                  // z-axis (only on 3-axis models)

void setup() {
  // initialize the serial communications:
  Serial.begin(9600);

  //initialize LCD
  lcd.begin(16,2);
  pinMode(xpin, INPUT);
  pinMode(ypin, INPUT);
  pinMode(zpin, INPUT);
}

void loop() {
  // print the sensor values:
  lcd.setCursor(2,0);
  lcd.print("x=");

  lcd.setCursor(2,1);
  lcd.print(analogRead(xpin));
  
  lcd.setCursor(7,0);
  lcd.print("y="); 

  lcd.setCursor(7,1);
  lcd.print(analogRead(ypin));

  lcd.setCursor(12,0);
  lcd.print("z=");

  lcd.setCursor(12,1);
  lcd.print(analogRead(zpin));
  
  // delay before next reading:
  delay(100);
}
```

## Part C. Rotary Encoder

![](https://dl.dropboxusercontent.com/s/3sa1zqsh6v2ebzh/Rotary-Encoder.jpg?dl=0)

## Part D. Logging values to the EEPROM and reading them back

### State diagram

### Reading and writing values to the Arduino EEPROM

**a. How many byte-sized data samples can you store on the Atmega328? **

The Atmega328 has 1024 bytes of internal EEPROM memory, so it can store 1024 byte-sized data samples.

**b. How would you get your analog data from the ADC to be byte-sized?**

The ADC provides 10-bit data, aka 0-1023 range of analog values. Since 1 byte ~ 8 bits, you could map the 10-bit data to 8 bits (the 0-1023 range to 0-255) by dividing by 4.
