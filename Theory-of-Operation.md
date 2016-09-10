# Purpose - Usefullness
The heritage of this design is that of an intrusion alarm and temperature monitor for a vacant second home in the North country.  The intent was to develop a relatively simple hardware platform which could be built by an advanced hobbyist, and would operate to fulfill all the security requirements without the use of a third party monitoring service.  From this came several core concepts important to ensure robust monitoring.

* Reliable hardware and firmware which ensure continuous fault-free operation.  

Both software and hardware watchdog timers have been incorporated into the design to perform a hard restart (reboot) in the event of a software operation failure, i.e. the software fails to service the watchdog in a timely fashion.


* periodic 'worry' notification

Any number of events, e.g. power failure, hardware failure, can stop the alarm operation.  By configuring worry pages every x hours, the alarm user will know that monitoring has stopped.  This is especially important for house freeze protection.

* status on demand

Request on demand a broad range of alarm status information, such as General operation status at the press of a button on your iPhone, or detailed drill-down of internal operation, e.g. listing of all sensors showing status of each, or a listing of unacknowledged alarm events.