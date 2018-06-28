## Improving Departure Time Estimation in On-Board Survey (OBS) data

**BART and Caltrain Lines**

For BART and Caltrain, we have the survey start time in hour-minute format, and we also know the station where the survey was conducted. So:

* For trips with walk/drive access modes and the current transit mode being the first taken (transfer_from = 'None'), we may assume an average access time and then trace time back and find the estimated departure time.
* A similar process can be done to find estimated arrival time for trips with walk/drive egress mode and the current transit mode being the last taken (transfer_to = 'None').
* For BART passengers who had transferred from another line of BART (transfer_from = ‘BART’ or intercept_location_code = 'TRANSFERRED_HERE'), we also know the first station entered BART. Using BART schedule and travel time between stations, we will be able to find the time first boarded BART. Then, if the first case mentioned above holds, we will be able to find the estimated departure time.
* For other cases, we might be able to use the travel model to find the travel time between origin TAZ and the surveyed station, and again trace back time to find the estimated departure time.

**NapaVINE and TriDelta Lines**

For NapaVINE and TriDelta, the extra information we could find is the boarding hour, which itself will not be very helpful. But the combination of boarding hour, departure hour, and access mode might give us some information to come up with a better estimation of departure time. There will be several cases in this respect, such as:

* _Access mode is walk and departure hour and boarding hour are different._ If the current transit mode is the first taken (transfer_from = 'None'), the departure should have happened late in the hour stated for departure. E.g. If departure hour is 6 and boarding hour is 7, and if we assume an average walk access time of 5 min and an average wait time of 5 min, departure time would be sometime between 6:50-7:00.
* _The current transit mode is not the first taken (transfer_from != 'None'), and departure hour and boarding hour are the same._ Given the required time to access, wait for and ride the first transit mode, in this case the departure should have probably happened early in the stated hour.
* We can come up with similar cases for access mode being drive as well. And for all the other cases, we might be able to use the travel model to find the travel time between origin TAZ and the surveyed station, and then trace time back to find the estimated departure time.

**Other Operators**

No more additional information is available for the other operators. So in order to find a better estimation of departure hour, we might be able to use the travel model to find the travel time between origin TAZ and the surveyed station, and again trace back time.