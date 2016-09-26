### Purpose - Usefullness
The heritage of this design is that of an intrusion alarm and temperature monitor for a vacant second home in the North country.  The intent was to develop a relatively simple hardware platform which could be built by an advanced hobbyist, and would operate to fulfill all the security requirements without the use of a third party monitoring service.  From this came several core concepts important to ensure robust monitoring.

This system should prove itself to be very useful for many large and small alarm installations.  A home, a small business, and especially unusual sites are ideal candidates.  Unusual sites include your cabin in the woods, your travel trailer, and even your car, to monitor intrusion and internal temperature to protect your dog left briefly in the car.  These unusual examples are ideal candidates for the cellular powered Electron.

* Reliable hardware and firmware which ensure continuous fault-free operation.  

Both software and hardware watchdog timers have been incorporated into the design to perform a hard restart (reboot) in the event of a software operation failure, i.e. the software fails to service the watchdog in a timely fashion.


* periodic 'worry' notification

Any number of events, e.g. A power failure or hardware failure, can stop the alarm operation.  By configuring worry pages every x hours, the alarm user will know that monitoring has stopped.  This is especially important for house freeze protection, and allows ample time to get someone onsite before damage is done.

* status on demand

Request on demand of a broad range of alarm status information, such as general operation status at the press of a button on your iPhone, or detailed drill-down of internal operation, e.g. listing of all sensors showing status of each, or a listing of unacknowledged alarm events.

* remote management

Complete remote management of the alarm operation and event handling should be done remotely, without any need to go onsite.  This includes firmware updates.

### System Design and Operation 

The core of the alarm system is a Particle Photon or Electron.  The alarm software is built upon the Particle firmware which provides the underlying functionality to support the network, the Particle Cloud, and much of the hardware access methods, as well as a kind of real time operating system which includes a startup section and a continuous running loop section.

The alarm software begins its life in the setup area.  A class System, operating as a state machine, moves from an undefined state to either a fail state or a running state if all goes well.  Basically the configuration is read from eeprom.  This configuration specifies the list of devices (1-wire or I2C) which is the set of sensors the alarm will monitor or control.  During setup the presence of each device, as well as the required controllers, are verified.  If any controllers are missing the system is halted with a configure failure.  If devices are not found they are marked as missing but operation continues, and the state is set to running.  The continuous loop begins running.

