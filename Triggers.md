# Triggers

Triggers convert sensor measurements into conditions the tracker can act on.

Typical Helioduino uses include:

* Minimum travel reached
* Maximum travel reached
* Wind speed too high
* Panel too cold
* Ice detected
* Power outside a limit
* Another measured value crossing a threshold

## Value Trigger

A measurement value trigger compares one sensor row with one threshold.

It can trigger above or below the configured value.

Examples:

* Wind speed above the storm threshold
* Temperature below the heater threshold
* Position below the minimum allowed travel

## Range Trigger

A measurement range trigger uses low and high boundaries.

It can report a triggered state inside or outside the range.

## De-Trigger Tolerance

A trigger can require the measurement to move beyond the original threshold by an additional tolerance before clearing.

This gives the condition hysteresis and prevents rapid toggling near a boundary.

For mechanical and weather control, that is important.

A wind speed that sits on the storm threshold should not repeatedly deploy and release the same safety sequence every few seconds.

## De-Trigger Delay

A trigger can also wait for the clear condition to remain valid for a configured delay.

This is useful for gusting wind, switch bounce, and other transient conditions.

## Measurement Rows and Units

A trigger selects the measurement row it watches.

It also has measurement units, allowing thresholds to be interpreted in the intended engineering scale.

## Limit Triggers

Relay motor actuators can attach minimum and maximum triggers.

These should normally be tied to trustworthy physical or measured travel limits.

A physical limit switch is preferable when driving beyond the boundary could damage the actuator or structure.

## Storm and Heating Triggers

Tracking panels can attach storm and heating triggers.

The panel and scheduler then consume those generic trigger states without needing the scheduler to know the exact sensor hardware.

That is a good example of the design goal:

**sensor hardware → measurement → trigger condition → panel/scheduler policy**
