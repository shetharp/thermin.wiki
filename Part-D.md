# Part D. Logging values to the EEPROM and reading them back

## Thermin Data Logger
A Thermin is an electronic musical instrument that plays notes according to the distance the player's hand is away from the sensor. 

In this lab, we allow players to record up to 10 seconds of music by waving their hands in front of a sensor and varying the distance. In real time, we provide feedback visually through an LED `(short distances -> dim LED, long distances -> bright LED)` as well as audibly through a speaker. Once the distance data has been logged, we allow the player to push a button to hear the playback as well. 


## Problem 1. Design your logger

#### D.1 (a) Turn in a copy of your final state diagram.
![Finite State Diagram](https://raw.githubusercontent.com/shetharp/idd-lab5/master/finite-state-diagram.jpeg)

## Problem 2. Reading and writing values to the Arduino EEPROM

#### D.2 (a) How many byte-sized data samples can you store on the Atmega328? 
Because the EEPROM has 1024 bytes of memory storage, we can store up to 1,024 data samples that are 1 byte each.

#### D.2 (b) How would you get your analog data from the ADC to be byte-sized?
The ADC would return values in the range of `0` to `1024` which exceeds the capacity for one byte (`2^8`). In order for us to store the ADC value, we would need to use the `map()` function to map the values from `0 - 1024` to `0 - 255`,

## Problem 3. Reading and writing values to the Raspberry Pi
*We did not use the Raspberry Pi and instead used the EEPROM on the Arduino for storing our data.*

## Problem 4. Create your data logger!

#### D.4 (a) Use the lab camera or your own camera/cell phone to record and upload a short demo video of your logger in action.

### View an [initial test](https://drive.google.com/open?id=1Vc6hv9LlYI0hJIT0Fj6IF6PjCCSPZKxW) of our Data Logger without the speaker.

### [View our Data Logger play some music!!!](https://drive.google.com/open?id=1PMxKZGdmxjxOIYkK5i-5tOVhL51P0yat)

#### [View our Source Code](https://github.com/shetharp/idd-lab5/blob/master/data-logger.ino) 