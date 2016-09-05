# Revisions, Bug Fixes and Enhancements

September 4, 2016
Redesign the Generation, handling and acknowledgement of alarm events.

* Sensor Is Tripped

Event is added to std::map ``<event sequence, device index``>event_list, unless already in list.
A Pushover notification of the alarm condition is sent to user.  Alert contains device name and the event sequences.  
Any number of sensors can trip at the same time or in any sequence.  They are added to eventh_list as they trip.

* acknowledge Alarm Event

The user, upon receiving the Pushover alert, can acknowledge this single device event by performing the request "ACK event-sequence" from the iPhone app.  If the device alarm condition has cleared, this request, upon confirmation, will clear the alarm event and reset the device.
If the event_list is now empty the alarm will reset (from state notifying to state armed).  If there are additional alarm events in the list, i.e. the user has received additional other alarm events, he needs to acknowledge each event as described here.  

* Disable Device

In the event that the device's alarm condition does not clear, and may not clear for some time, such as a floor water detector or an too cold condition on a temperature sensor, that sensor can be disabled (temporarily).  This is done with the request "DIS device-index".  A listing of all devices can be obtained, in a Pushover message, with the request "LIS".

* Confirm Request

All requests initiated via the iPhone app (or by any other means available, such as curl or a web page), will result in a 'secret number' being sent to you as an alert.  To have your request actually performed, you must enter the secret number in the corresponding box in the iPhone app and press 'Confirm'.  The command requested will then be executed and appropriate responses sent via Pushover alerts.  Since no command which effects the function of the alarm or describes alarm detail can be performed without knowing this secret, your alarm system environment is very secure.