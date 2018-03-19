# Part A. Writing to the Serial Monitor

#### A.1 (a) Based on the readings from the serial monitor, what is the range of the analog values being read?
We saw values in the range of `28` to `1023` in the serial monitor.




#### A.1 (b) How many bits of resolution does the analog to digital converter (ADC) on the Arduino have(hint: where might you look to find this sort of thing)? How many are you using with the range of values you're seeing?
It has 10 bits of resolution because the range in values corresponds to `2^10 = 1024`. Although we mostly do not see numbers below 28, we still maintain close to 10 bits of resolution because `2^9 = 512` which is far too low of a resolution compared to the values we actually get.

### Continue to [Part B](https://github.com/shetharp/idd-lab5/wiki/Part-B)