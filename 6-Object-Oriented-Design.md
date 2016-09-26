The photonMasterRemote firmware is being developed using the Particle-dev development environment.  The code is written in c++ and is of an Object Oriented Design.  The system operates as two pseudo state machines, one being the system state and the other the alarm state.

The firmware code is implemented with eleven c++ classes.  Each of these classes, when instantiated, creates an object which represents, and thereby performs, the actions required of the real-world component represented by the software object.  The object contains various properties which maintain the status of the various elements of the device or concept which the software object represents.  The object also contains methods which perform the required actions.
For example, the Alarm class contains a property named curState which represents the current state of the overall alarm condition.  The state is one of [Disarmed, Armed, Tripped, Notifying, Clearing].  A method setState() sets a new current state as a pseudo state machine moving from one state to the next logical state depending upon current conditions.  For example, if current state is Armed, a tripped sensor moves the current state to Tripped.

**The system is implemented by the following c++ classes:**

* State - The Current System State, one of [undefined, starting, configure, fail, running].  These represent the system startup phases, resulting in state 'running' if all goes well, or 'fail' if something goes wrong.

* Sensor - Represents the set of all connected sensor devices.  The properties store detail of various sensor conditions and parameters.  The methods include reading, setting and other functions which represent the operation of the actual sensor.
  
* Alarm - This classes properties represents the current alarm state and the methods implement the various actions required of the alarm.

* Notifier - This class handles notifications to the user.

* Tank - This is a special node class which represents a home heating-oil fuel tank.  The properties contains specific tank information such as its style and dimensions. 

**Helper Classes:**
* Parse - A general-purpose command line parser.  Used to parse the data string from a remote alarm node.

**Classes with represent specific hardware devices:**
* HWD - Implements the ST Microelectronics STWD100 hardware watchdog timer
* OW - Implements a set of specific MAXIM (Dallas Semiconductor) devices such as the DS2406

**Classes developed by others**
* DS2482 - Implements the I2C to 1-Wire bus interface chip by this name
* Adafruit_MCP9808 - Implements the I2C Precision Thermometer

**C++ Standard Library Classes**
* Std::List - Used to store list of devices and list of tripped devices
* Std::Queue - Used to handle messages waiting to be sent to Pushover  
* Std::Map - Used to pair command request with secret and event id to device index.                                