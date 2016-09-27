**Sensor Design, Configuration and Settings**

* Sensors connected directly to I2C bus
MCP9808 Precision Thermometer

* Sensors connected to 1-wire interface (ds2482-100)
Any device which generates a switch closure or a distinct voltage shift can be interfaced to the alarm master or remote by connecting it to a 1-wire gpio / switch device such as the ds2406 or ds2413.
A magnetic switch such as used to monitor a door opening is connected to either the PIO-A or PIO-B pin of the 1-wire device so as to short the pin to ground.  The pin is held high by a resistor connected to a Vcc source.  A device setting in the configuration specifies normally open or normally closed.  An alarm condition is generated when the switch changes to the oposite state.

Here's a panel of my sensor boards manufactured by PCBway.  This company has been a pleasure to work with.  Alice is my service rep and she is on top of everything, even noticed an error in my stencil order and corrected it before it was too late. I had 75 boards made for about $38 plus shipping.   Once I get these tested out I'll have some available it you'd like to play with a 1-wire parasitic sensor.

![](http://dontphoto.zenfolio.com/img/s11/v27/p506689114-4.jpg)

And the solder paste stencil.  It's high quality, made of metal, both front and back of board included.
These are a little pricey at $30 but for me it's just too difficult to put on the paste without this.

![](http://dontphoto.zenfolio.com/img/s6/v142/p353376834-3.jpg)

A special circuit is available which eliminates the need for the Vcc source.  Since the 1-wire data line is normally held high, at 3vdc or 5vdc, and only pulled low to transmit data bits, this becomes a power source for a parasitic power supply.  It consists of a .1 MFd capacitor charged through a diode to a resistor network.  It serves to hold the PIO pin high unless shorted out by the sensor switch.  Sufficient voltage is mantained during the short time period when the device's port is read.

The basement waterdog water sensor and an interconnected smoke detector are easily interfaced by attaching the PIO-A pin of a ds2406 or ds2407 to the trigger line on the sensor device.  In the case of the water detector, a circuit drives to 9vdc when water is detected.  This point is tapped on the internal circuit board of the water detctor and connected to the ds2406, installed inside the enclosure.  The data line is connected to a jack added to the case of the device, allowing easy connection to the alarm's 1-wire bus.  In the case of the smoke alarm, the interconnect line is driven to 9vdc upon an alarm condition.  This line is connected directly to PIO-A on the ds2406.  Note that it is important to use PIO-A because it has a 15vdc maximum rating, whereas the PIO-B port has a 6vdc maximum rating.