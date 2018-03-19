# Part B. Voltage Varying Sensors

## Problem 1. IR Distance Sensor

#### B.1 (a) Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?

![Distance Sensor](https://raw.githubusercontent.com/shetharp/idd-lab5/master/distance%20sensor.jpeg)
#### [VIEW Distance Sensor Video](https://drive.google.com/open?id=1xGjse_YFz6HCKlNxoRLk7Q85peniSrSu)


**We used the VL53L0X Distance Sensor** for this lab instead because that is what we had available to us during class. The sensor values goes down to about `35mm` when we are touching it and its accuracy drops off when we move our hand far enough to get values past `400mm`. It is unable to read values beyond about `450mm`.

The IR Distance sensor produces an analog voltage and it interfaces with the Arduino through an analog pin. Its values would range from 0 to 5 volts. On the other hand, our VL53L0X Distance Sensor inferfaces with the Arduino through an I2C bus.

## Problem 2. Accelerometer

#### B.2 (a) Include your accelerometer read-out code in your write-up.

![Accelerometer](https://raw.githubusercontent.com/shetharp/idd-lab5/master/accelerometer.jpeg)

#### [VIEW accelerometer video](https://drive.google.com/open?id=10tg_oJxTv73TCKQUEfO2WeLKgFJM6Als)

```C
// these constants describe the pins. They won't change:
const int groundpin = 18;             // analog input pin 4 -- ground
const int powerpin = 19;              // analog input pin 5 -- voltage
const int xpin = A3;                  // x-axis of the accelerometer
const int ypin = A2;                  // y-axis
const int zpin = A1;                  // z-axis (only on 3-axis models)

// Include LCD library
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

void setup() {
  // initialize the serial communications:
  Serial.begin(9600);

  // Provide ground and power by using the analog inputs as normal digital pins.
  // This makes it possible to directly connect the breakout board to the
  // Arduino. If you use the normal 5V and GND pins on the Arduino,
  // you can remove these lines.
  pinMode(groundpin, OUTPUT);
  pinMode(powerpin, OUTPUT);
  digitalWrite(groundpin, LOW);
  digitalWrite(powerpin, HIGH);

  // Initialize LCD screen
  lcd.begin(16,2);
  lcd.print(" X   Y   Z");
}

void loop() {
  // print the sensor values:
  Serial.print(analogRead(xpin));
  // print a tab between values:
  Serial.print("\t");
  Serial.print(analogRead(ypin));
  // print a tab between values:
  Serial.print("\t");
  Serial.print(analogRead(zpin));
  Serial.println();
  // Print to the LCD screen
  lcd.setCursor(0,1);
  lcd.print("           ");
  lcd.setCursor(0,1);
  lcd.print(String(analogRead(xpin))+" "+String(analogRead(ypin))+" "+String(analogRead(zpin)));
  // delay before next reading:
  delay(100);
}
```

## Continue to [Part C](https://github.com/shetharp/idd-lab5/wiki/Part-C)