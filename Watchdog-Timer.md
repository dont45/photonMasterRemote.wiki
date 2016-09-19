## STWD100 Watchdog Timer

This device, version STWD100NYWY3F, provides a watchdog time value of approximately 1.6 seconds to timeout, 
which will result in a reset (pin WDO goes low), if a checkin is not performed (pin WDI toggled before timeout).

Here is a screenshot of the Saleae Logic Analyzer with checkin being performed each 1 second, therefore no reset.
* Channel 00 is on pin EN (STWD100 enabled when low)
* Channel 01 is on pin WDI (checkin pulse every 1000 ms)
* Channel 02 is on pin WDO (reset when low).  This pin remains high, therefore no reset.

![](http://dontphoto.zenfolio.com/img/s7/v153/p180854862-3.jpg)
Here is a screenshot with checkin being performed every 2 seconds, therefore reset.  The checkin pulse on Channel 01 is late, thus a timeout and therefore the reset.
* Channel 02 shows WDO reset pulse going low.

http://dontphoto.zenfolio.com/img/s2/v4/p75439853-3.jpg

![](http://dontphoto.zenfolio.com/img/s2/v4/p75439853-3.jpg)

The photonAlarm performs the reset at the end of each loop pass.  The loop pass timing sets the period to scan the sensors, and due to the constraint of the STWD100 timeout value, this should be set to 1000ms or less.  Nothing within the loop processing should inject a delay long enough to result in a loop time longer than the timeout value.

### On the Breadboard

![](http://dontphoto.zenfolio.com/img/s12/v170/p1016795513-3.jpg)

### Source Code for SDWD100

This device is supported by class hwd.  The c++ files are in the repository for photonMasterRemote as
hwd.h and had.cpp.

The board design is shown in this wiki, hardware.  The STWD100 device, package sot123, can be seen on the 
board at the far left, between LED1 and the reset switch.

## Problem with Photon Reset

Breadboard testing shows that the STWD100 connected to Photon RST results in a constant loop of resets.
This problem has been resolved!  Here's how.

The EN Line enables the watchdog operation quickly after power-up of STWD unless the EN line is held HIGH.
During the Photon Startup process, until it completes and setup() runs, the D5 port floats at zero (LOW).  Since this time exceeds the watchdog timeout time, the STWD issues a reset before the Photon has completely started.

Solution:  Add a 10K pullup resistor to the STWD EN line (D5).  This keeps EN High which results in STWD disabled, until the line is specifically set on, hwd.enable(), in setup().  The loop() immediately starts,
and each loop pass performs hwd.checkin() to reset the STWD timer before it runs down and results in a reset.

Channel 00 is the EN line, and as you can see here, it is held HIGH until about 3 sec. then goes LOW to enable
the STWD device.  Nice!!!

![](http://dontphoto.zenfolio.com/img/s7/v161/p9002630-3.jpg)

Here's the new pullup resistor added to the board, R8, circled in red.

![](http://dontphoto.zenfolio.com/img/s9/v17/p75813727-3.jpg)