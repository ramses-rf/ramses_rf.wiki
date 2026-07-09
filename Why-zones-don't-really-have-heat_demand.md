> **NOTE**: Upon reflection, I have implemented the workaround mentioned below.  

**Question**: Why can't zones have a `heat_demand` like the real devices have? I see it in the controller UI (System Summary page), so...

Another way of asking the same question is: Can you tell when a zone is calling for heat? 

**TL;DR**: They can't. You can't. Specifically: not with complete certainty.

You _can_ see the `relay_demand` of the device that receives the call for heat from the controller.  This is equivalent to the heat demand for the entire system.

**Long Answer**: It depends upon how keen you are on the truth...

_A zone's heat demand is known only to the controller_ - it does not reveal this information, although it does inform the boiler relay of the net `heat_demand` of the system (when it calls for heat).

The controller 'determines' each zone's `heat_demand` of a zone, from the heat demand of the devices in that zone; it also takes into account the measured temperature of that zone (from the zone sensor)... what then happens if a thermostat (say a round thermostat) says the room is above setpoint, but some of the TRVs in that room have a heat demand?

In addition, it 'modulates' that figure according to the *three* distinct levels of optimization (optimal start/stop & the relatively new weather compensation/advanced load scaling features). 

Thus, it 'knows' the `heat_demand` for each zone and a corresponding figure in shown in the Controller UI (NB: the figure shown in the Controller's System Summary page is a non-linear function of the zone's 'actual' `heat_demand`).

However, the evohome Controller keeps quiet about it, specifically:
 - it doesn't announce this information via RF, so there's nothing to eavesdrop, and 
 - it wont respond to an appropriately-constructed `RQ` for this information

I _am_ thinking about extrapolating a Zone's `heat_demand` from the information that _is_ available (see below), but - and this is the bit about 'truth' - it would be an educated guess at best; previous efforts to do something similar with the RESTful API (i.e. the evohome integration in Home Assistant) have failed to produce reliable results.

**Workaround**: If you're desperate, then you can reasonably calculate the zone's `heat_demand` as the highest of all its actuators - there is some evidence that this is a reasonable thing to do. Or the average value?

Specifically, _if_ there is only one actuator in a Zone _and if_ all of the system's optimizations are Off, _then_ that Zone's `heat_demand` must be the same as that of its actuator (as long as the TRV's measured temperature is quite close to that of the Zone Sensor).
 However, do note that the demand shown in the Controller's System Summary page is a non-linear function of this value so it may differ.

