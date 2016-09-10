# Purpose - Usefullness
The heritage of this design is that of an intrusion alarm and temperature monitor for a vacant second home in the North country.  The intent was to develop a relatively simple hardware platform which could be built by an advanced hobbyist, and would operate to fulfill all the security requirements without the use of a third party monitoring service.  From this came several core concepts important to ensure robust monitoring.

* Reliable hardware and firmware which ensure continuous fault-free operation.  

Both software and hardware watchdog timers have been incorporated into the design to perform a hard restart (reboot) in the event of a software operation failure, i.e. the software fails to service the watchdog in a timely fashion.


* periodic 'worry' notification

Any number of events, e.g. A power failure or hardware failure, can stop the alarm operation.  By configuring worry pages every x hours, the alarm user will know that monitoring has stopped.  This is especially important for house freeze protection, and allows ample time to get someone onsite before damage is done.

* status on demand

Request on demand of a broad range of alarm status information, such as general operation status at the press of a button on your iPhone, or detailed drill-down of internal operation, e.g. listing of all sensors showing status of each, or a listing of unacknowledged alarm events.

* remote management

Complete remote management of the alarm operation and event handling should be done remotely, without any need to go onsite.  This includes firmware updates.