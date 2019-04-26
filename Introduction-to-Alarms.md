The DS3231 features two seperate alarms that can be used for timing events, like waking up your device once an hour to read a sensor value, send it via wifi or bluetooth and go back to sleep for example.

However, the two alarms don't have identical features. While Alarm 1 has a resolution of one second, the Alarm 2 only has a resolution of one minute. So, if you need to wake up every second or every time when it is 30 seconds after midnight you better go with Alarm 1. However, if you don't need this resolution, Alarm 2 is enough for most cases.

Also note that both alarms only support limited possibilities to tell them when they should "ring". It is perfectly possible to tell them for example "ring at Mondays 12pm" or "ring every hour", but you cannot set them to "ring every 15 minutes". However, you could work around this by setting the alarm to "ring" every minute and read the minutes to check if you are in minute 15.

**Continue with reading on how to [Set & check Alarms](https://github.com/Jackjan4/SimpleDS3231/wiki/Setting-&-checking-Alarms)**