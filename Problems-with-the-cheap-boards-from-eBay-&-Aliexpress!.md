The cheap DS3231  that are available on eBay or Aliexpress for around $5 (the board in the picture below) are indeed very cheap and good modules, but they have some flaws that we should address before using them extensively.

<img src="https://www.makerlab-electronics.com/my_uploads/2016/07/ds3231-rtc-at24c32-eeprom-1.jpg" width="400" height="380">


***

**The battery charging circuit**




First, there is the battery charging circuit. Many people don't know that, but this module includes a charging circuit for lithium coin cell batteries. Some people reported that their DS3231-module came shipped with one of these, but most of them don't include these batteries. Normally, people would just insert an alkaline coin cell battery (a CR2032), which **cannot** be recharged. Thus, the charging circuit will decrease the battery life because the batteries are not made for recharging and recharging can damage them!
So, if you plan to insert ordinary coin cell batteries into the module you have to remove the charging circuit:

**To do this, the resistor, that is is shown in the picture below, has to be removed.** If you have a soldering iron with a fine tip you can just desolder it. Otherwise it can also be removed by using a sharp plier. However, when using a plier, removing should be done gently because to much pressure can damage the board or the circuitry. By removing the resistor, the charging circuit is interrupted, since the resistor is directly connected to VCC of the module and the battery plus. (Removing the charging circuit may also reduce power consumption of the board but this must be confirmed in the future (TODO))

<img src="https://i.ibb.co/0KNK4GP/ds3231-high-precision-real-time-clock-module-bottom.jpg" width="600" height="300">


***

**The Pullup Resistor pack**

**(This modification must only be done if you want to run the module just from battery and want to keep the alarm interrupt working)**

The module contains a resistor pack that will pull-up the SCL, SDA, SQW and 32K pins to VCC. Thus, you can for example just check the pin states by using digitalRead(SQW) and it would return 1 if SQW pin is active and 0 if not. However, in the situation where you want to power the module from battery and don't have the VCC connected, these pins aren't working anymore. To fix this we have to remove the resistor pack that is shown in the picture below. This can also be done with a fine soldering tip or by gently using a sharp plier.

<img src="https://raw.githubusercontent.com/Jackjan4/SimpleDS3231/master/res/ds3231-high-precision-real-time-clock-module-bottom.webp.jpg" width="600" height="300">

After removing the resistor pack we have to take care of pulling these pins again up to some VCC. The library (because its using the Arduino Wire library) already takes care of the SCL and SDA pins, by using the internal pullups of the Arduino. However, you have to take care of the SQW pin for yourself, but that is actually quite easy.

Normally, to read the SQW pin state you would do something the following:

```c++
...
pinMode(SQW_PIN, INPUT);
// Now we can read its state
```


But now wee need to use the internal pullup:

```c++
...
pinMode(SQW_PIN, INPUT_PULLUP);
// Now we can read its state
```

**Note, that this measurement is NOT optional, you need to do this to get the SQW pin to work, but lets be honest, this little change shouldn't normally be a problem.**

(Of course, if you are more advanced, you can also pullup these pins with a resistor to a VCC line, but if you already know how to do this, I probably don't need to explain... ;) )