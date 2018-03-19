# Part A. Writing to the Serial Monitor

#### A.1 (a) Based on the readings from the serial monitor, what is the range of the analog values being read?
We saw values in the range of `28` to `1023` in the serial monitor.




#### A.1 (b) How many bits of resolution does the analog to digital converter (ADC) on the Arduino have(hint: where might you look to find this sort of thing)? How many are you using with the range of values you're seeing?


# Part B. Voltage Varying Sensors

## Problem 1. IR Distance Sensor

#### B.1 (a) Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?

![Distance Sensor](https://raw.githubusercontent.com/shetharp/idd-lab5/master/distance%20sensor.jpeg)
#### [VIEW Distance Sensor Video](https://drive.google.com/open?id=1xGjse_YFz6HCKlNxoRLk7Q85peniSrSu)


**We used the VL53L0X Distance Sensor** for this lab instead because that is what we had available to us during class. The sensor values goes down to about `35mm` when we are touching it and its accuracy drops off when we move our hand far enough to get values past `400mm`. It is unable to read values beyond about `450mm`.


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

# Part C. Count/Time-Based Sensors


## Problem 1. Rotary Encoder

After uploading the test code provided in the lab instructions and changing the pin numbers to 2 and 3, we observed the following:
* The range of the encoder is from `0` to `16383`
* Spinning the encoder clockwise increments the values
* Spinning the encoder counter-clockwise decrements the values



# Part D. Logging values to the EEPROM and reading them back

## Problem 1. Design your logger

#### D.1 (a) Turn in a copy of your final state diagram.
![Finite State Diagram](https://raw.githubusercontent.com/shetharp/idd-lab5/master/finite-state-diagram.jpeg)

## Problem 2. Reading and writing values to the Arduino EEPROM

#### D.2 (a) How many byte-sized data samples can you store on the Atmega328? 

#### D.2 (b) How would you get your analog data from the ADC to be byte-sized?


## Problem 3. Reading and writing values to the Raspberry Pi

## Problem 4. Create your data logger!

#### D.4 (a) Use the lab camera or your own camera/cell phone to record and upload a short demo video of your logger in action.
