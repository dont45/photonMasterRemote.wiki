YouTube of photonMasterRemote with First Alert Smoke Detector connected

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/a56F2D3nQV0/0.jpg)](https://www.youtube.com/watch?v=a56F2D3nQV0)

Each smoke detector in your house can be connected in an identical manner.  The name of each can be set to describe the detector's location.  The name of the detector triggered is included in the Pushover alert so you know exactly where the fire is located.  

In order to identify which detector triggered you must NOT have them interconnected as usual.  Each must be connected exactly as described in the video.  In order to have the one triggered set all the others (usually interconnected) off, we must use as special design with photonMasterRemote.  

This is a future development but is rather straight forward.  On the ds2406 used with each detector as described in the video, i.e. PIO-A connected to the interconnect line, use PIO-B to drive a transistor switch with pulls the interconnect line high, for the First Alert it would be driven to 9 vdc.  This triggers the detector in the interconnect slave mode.  When the photonMasterRemote receives a trigger from one smoke alarm, the PIO-B line of all of the others should be switched to pull their interconnect line high.  This should be maintained until the triggered detector returns to normal, or until the user resets the smoke detectors via the iPhone app.


