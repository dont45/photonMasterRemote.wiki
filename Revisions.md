# Revisions, Bug Fixes and Enhancements

September 4, 2016
Redesign the Generation, handling and acknowledgement of alarm events.

* Sensor Is Tripped
Event is added to std::map<event sequence, device index>event_list, unless already in list.
A Pushover notification of the alarm condition is sent to user.  Alert contains device name and the event sequences.  
Any number of sensors can trip at the same time or in any sequence.  They are added to eventh_list as they trip.

* acknowledge Alarm Event
The user, upon receiving the Pushover alert, can acknowledge this single device event by performing the request "ACK event-sequence" from the iPhone app.  If the device alarm condition has cleared, this request, upon confirmation, will clear the alarm event and reset the device.
If the event_list is now empty the alarm will reset (from state notifying to state armed).  If there are additional alarm events in the list 