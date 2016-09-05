YouTube of photonMasterRemote with First Alert Smoke Detector connected

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/a56F2D3nQV0/0.jpg)](https://www.youtube.com/watch?v=a56F2D3nQV0)

Each smoke detector in your house can be connected in an identical manner.  The name of each can be set to describe the detector's location.  The name of the detector triggered is included in the Pushover alert so you know exactly where the fire is located.  

In order to identify which detector triggered you must NOT have them interconnected as usual.  Each must be connected exactly as described in the video.  In order to have the one which triggered, trigger all of the others (usually done via the interconnect wire), we must use as special design with photonMasterRemote.  

This is a future development but is rather straight forward.  On the ds2406 used with each detector as described in the video, PIO-A is connected to the interconnect line on the smoke alarm to communicate device trip to photonMaster.  To implement a trigger of other smoke alarm devices, use the other port, PIO-B, to drive a transistor switch which pulls the interconnect line high.  For the First Alert it would be driven to 9 vdc.  This triggers the detector in the interconnect slave mode.  When the photonMasterRemote receives a trigger from one smoke alarm, the PIO-B line of all of the others should be switched to pull their interconnect line high.  This should be maintained until the triggered detector returns to normal, or until the user resets the smoke detectors via the iPhone app.
I will be implementing this feature soon as I plan to use this in my own home.  


