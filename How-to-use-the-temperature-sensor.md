The DS3231 features a temperature sensor whose main purpose is to temperature-compensate the real time clock since it can deviate by changing temperature. This helps to keep the time precise even when the RTC is for example outside in nature where seasons change temperature dramatically.

Luckily the DS3231 also allows us to read data from the sensor and get the current temperature. The sensor updates its value every 64 seconds, so you get the same temperature reading for 64 seconds even when the temperature changed already. The values that the sensor ouputs has a resolution of 0.25°C. The library supports both Celsius and Fahrenheit output.

Reading the current temperature is very easy and self-explaining:

```c++
#include "DS3231.h"

DS3231 rtc;


void setup() {

    // Initialize the DS3231
    rtc.begin();

    // Read temperature in Celsius
    double temp = rtc.getTemperature();

   // Read temperature in Fahrenheit
   double tempF = rtc.getTemperatureFahrenheit();
}


void loop() {

}

```

It couldn't get easier!