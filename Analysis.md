## Electrical Analysis of Things

### Testing Resistor Values in the Parasitic Power Supply of the 1-wire Sensor

The two resistors of interest are R2 which steals from the 1-wire idle voltage to charge C1 through diode D1, and R3 which supplies the PIO pin from the parasitic voltage on C1.  There are two concerns about these two values.
First is the effect through loading on the 1-wire data line itself, and Second, the sufficiency of voltage at the PIO pin at the point it is sampled on a read.  

I have had versions of this sensor running for almost 20 years using R2 = 4.7K and R3 = 470K, and to my knowledge I have never detected a mis-read of the PIO, which in my case has been reed-switches on doors and windows.  During recent testing while developing the new circuit board I have received some false-reads of my test sensor.  The read cycle during testing is twice per second, or 7200 per hour, 172,800 times a day.  I have detected 4 mis-reads in about 30 days.  That is less than 1 in 7 million.  However, my 'production' deployment of this sensor over years has shown zero false reads to my knowledge.  The read is a 'tripped sensor', i.e. a read of logic zero at PIO-B.  The sensor reads as clear immediately on the next read, indicating a one-time misread.  

![](http://dontphoto.zenfolio.com/img/s2/v1/p858881893-2.jpg)

![](http://dontphoto.zenfolio.com/img/s2/v1/p858881893.jpg)