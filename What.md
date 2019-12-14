# What is Sigmon?

It is often difficult to pinpoint exactly what Sigmon is and what features are considered important.

First, sigmon is an anomaly. Sigmon is a broadly defined and overly ambitious way of looking at radio communication. But it is simultaneously a unique and effective approach to problems in the space that are only beginning to surface.

The priorities considered during this development phase are changing as further investigation is done into current methods and systems. The main priority is to produce a workable concept that introduces some of the concepts used to a broader audience.

To that degree, the second version which used mongodb and flask in python introduced presence detection and visualization functionality which was previously unavailable in non commercial systems.

Additionally, after toiling with the many intricacies of multi-platform, multi-band data capture and storage, it is becoming clear that using other tools that do these things well would allow for greater focus on the overall objective conceived so long ago - sensible and insightful access to this incredible store of information - with a sensitive ear to the homeowner, small business operator, and radio tinkerer.

So, what IS Sigmon?

# What was wrong with Sigmon v2?

* _Performance_
* * The _database design_ was the largest drawback
* * * Session calculation and statistical analysis were inefficient
* * * In a city of 500k+ can I effectively track lots of devices?
* * * (Daily/Weekly/Monthly offline storage?)
* Mapping, visualization, and some statistics were lacking
* _Administration_ & configuration was non-standard and had no UI
* Sensors were _independently managed_
* Documentation and coding plain sucked

# Sigmon Requires...

* _Distributed Sensor Data_
* * Multi-band, multi-platform radio decoding
* * * 2.4Ghz 802.11N Wireless
* * * 5.8GHz 802.11A Wireless
* * * 315-419MHz RTL/IoT
* * * 2.4GHz Bluetooth
* * * 2.4GHz
* _Persistent & Performant Storage & Access_
* * Wifi Device de-anonymization
* _Meaningful & Functional Interpretation_
* * Long & short term statistical analysis
* * Device Independent Interfaces
* * Multi platform UI's and API access
* _Sensible Administration_
* * Relevant Documentation
* * Consistent Configuration
* * Sensor Management
* * Device Groups
