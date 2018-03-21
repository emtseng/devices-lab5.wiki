### Reading and writing values to the Arduino EEPROM

**a. How many byte-sized data samples can you store on the Atmega328?**

The Atmega328 has 1024 bytes of internal EEPROM memory, so it can store 1024 byte-sized data samples.

**b. How would you get your analog data from the ADC to be byte-sized?**

The ADC provides 10-bit data, aka 0-1023 range of analog values. Since 1 byte ~ 8 bits, you could map the 10-bit data to 8 bits (the 0-1023 range to 0-255) by dividing by 4.

### Data logger

For this assignment I started out wanting to use the Heartbeat sensor to do pulse monitoring. The pulse sensor seemed to not pick up any values when I put my finger in it, however, so I switched gears to the DHT11 temperature and humidity sensor.

I faced a number of issues with getting this data logger to work. First, I attempted to run it through the Pi using the dataStorage framework and web server provided in the lab. Three days of debugging later, during which TAs provided ample support, I still could not get the Arduino to log values to the csv. Currently the issue seems to be twofold: 1) The DHT library needs to be included in a special way to be recognized by the sensorCode.ino; it's apparently not in the user-supplied libraries folder, or the same folder as the sensorCode. 2) The Arduino is inconsistent in when it is able to log to the dataBase and when it is not. No special sequence of unplugging and plugging it back in seems to work.

In the interest of turning something in, I again switched gears, this time to print values to the LCD. This is also suboptimal, because I think my setup is drawing power away from the LCD backlight, so it's not as user-friendly as I would like. But it does the job. 

The last 5 humidity values are stored in program memory, which on the Arduino is large enough for 5 sets of integers. The LCD plays them back in real time. A state diagram and photo are below.

![](https://dl.dropboxusercontent.com/s/vcdx50yn70frmkq/StateDiagram.jpg?dl=0)

![](https://dl.dropboxusercontent.com/s/jw4issj4td6cc88/TempHumSensor2.png?dl=0)

The video is [here on Vimeo](https://vimeo.com/261186582), and the code is below.

```c++
#include <dht.h>
#include <QueueArray.h>
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

dht DHT;
int humidities[5] {0, 0, 0, 0, 0};

#define DHT11_PIN 7

void setup(){
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  lcd.print("Hello!");
  Serial.begin(9600);
  pinMode(DHT11_PIN, INPUT);
}

void addToHumidities(int hum) {
  for (int i = 4; i > 0; i--) {
    humidities[i] = humidities[i-1];
  }
  humidities[0] = hum;
}

void loop()
{
  int chk = DHT.read11(DHT11_PIN);
  int hum = DHT.humidity;

  addToHumidities(hum);
  
  lcd.setCursor(0,0);
  lcd.print("Last5 humidities");
  
  for (int i = 0; i < 5; i++) {
    lcd.setCursor((i*3) + 1, 1);
    lcd.print(humidities[i]);
  }
  
  delay(2000);
}

```
