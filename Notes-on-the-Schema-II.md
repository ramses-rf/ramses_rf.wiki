I'm not sure if the following is clear, so I thought I'd add my 2c here...

Obviously, there is a difference between a device temperature, and a zone temperature. 

A device's location in the schema is tenuous, and the schema is what the controller believes to be true. Of course, your own 'truth' (e.g. a TRV _is_ in a zone) is irrelevant to the controller (as many people see when they first start using **evohome_rf**).  The controller uses the schema to maintain state, and **evohome_rf** hopes to construct the same schema as the controller for reasons that will become obvious soon...

Many devices, including the controller have a built-in temperature sensor, and **evohome_rf** **eavesdrops** the reporting of these (which are cast for the controller's benefit), as it maintains the system state in a manner similar to the controller. Note the evohome controller doesn't _have_ to broadcast it's own temperature to itself and, sadly, doesn't do so.

Now a zone's temperature (as reported by the controller) is the temperature of the device tagged in the controllers schema as the sensor for that zone. There is no other plan, such as:
 - no alternative sensor device should the first stop reporting temps for whatever reason
 - no average of all the temps of all the sensors in that zone
 
 **evhome_rf** uses **discovery** (i.e. it simply asks the controller) to get the schema - and thus to get teh device ID of each zone's sensor. Unfortunately, the controller doesn't tell you what zone _it_ is the sensor for - that zone will simply be reported as having no sensor.
 
 There are other issues too, but the main point is this - **evohome_rf** cannot guarantee it knows what zone the controller is a sensor for (from discovery), although it _could_ in many circumstances be very confident of which (from eavesdropping - this feature is not enabled, presently).
 
TL;DR: The controller uses device data (e.g. sensor temperatures, actuator heat demands), resolved against an internal schema, to determine the system state (e.g. zone temperature).
 
Some of this data (e.g. the controller's sensor temperature, each zone's heat demand) is not able to be determined by **evohome_rf** without behaving as the controller does, by resolving these packets against the schema.
