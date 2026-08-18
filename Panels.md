# Panels

Panels are the central domain objects in Helioduino.

A panel describes how a physical solar collector or reflector should orient itself, what sensors belong to it, what drivers move its axes, and what state it is currently in.

## Panel Base

`HelioPanel` stores:

* Panel type and index
* Alignment tolerance
* Home position
* Axis offsets
* Daytime mode
* Coordinate style
* Axis count
* Axis-driver attachments
* Optional cover driver
* Power-production sensor
* Panel state

A panel may use horizontal coordinates or equatorial-style coordinates depending on the configured panel type.

## Home Position

The home position is where the panel should return when normal tracking is not active.

The exact safe home position is a mechanical design decision.

For one tracker it may mean flat. For another it may mean vertical or another low-wind position.

## Axis Offset

Axis offsets compensate the panel's installed or calibrated facing position.

They are geometry corrections, not sensor-calibration corrections.

A tracking panel can update its alignment offset when the actual facing position is supplied through `notifyAlignmentChanged()`.

## LDR Balancing Panel

`HelioBalancingPanel` aligns itself by comparing opposing LDR sensors.

For every driven axis, two light sensors observe opposite sides of the alignment error.

When both sides are sufficiently balanced and the available light is above the configured minimum, the panel is considered aligned.

### Advantages

* Simple hardware
* No absolute site location required for orientation
* Naturally reacts to the brightest source in the sky

### Limitations

* Cloud reflections can confuse the direction
* Sensor mismatch causes bias
* Dirt or shade on one LDR causes bias
* Mechanical geometry around the sensors matters
* Very low light does not provide a useful error signal

LDR tracking should be tested across real sunrise, midday, overcast, and sunset conditions.

## Calculated Tracking Panel

`HelioTrackingPanel` calculates the sun's position from time and location.

It tracks:

* Location offset
* Calculated sun position
* Desired facing position
* Axis-angle sensors
* Temperature
* Wind speed
* Power usage
* Heating trigger
* Storm trigger
* Last alignment-maintenance date
* Last cleaning date

This mode does not require a light sensor to know where the sun should be.

It does require accurate time, location, installation geometry, and axis feedback or well-characterized motion.

## Reflecting Panel

`HelioReflectingPanel` builds on calculated tracking.

Instead of facing the panel directly toward the sun, it calculates the orientation needed to reflect sunlight toward a configured target direction.

This is useful for mirror or heliostat-style systems.

The target direction is stored as the reflect position.

## Solar Position and Facing Position

A calculated panel keeps the sun position and desired facing position as separate values.

For a normal photovoltaic tracking panel, those are closely related.

For a reflecting panel, the mirror normal must bisect the incoming and outgoing light directions, so the required facing position is different from simply pointing at the sun.

## Panel State

Panels expose a panel-state signal so changes can be observed by the rest of the system or UI.

The scheduler also tells panels whether the controller is currently in daytime mode.

## Storm and Heating Inputs

Tracking panels can attach:

* A heating trigger for cold or icing conditions
* A storm trigger for wind or storm conditions

The scheduler can use those conditions when deciding whether normal tracking is appropriate.

A storm-safe position should be chosen from the actual structural and aerodynamic design, not from a generic software default.

## Covers

The base panel can have a cover driver.

This allows the scheduler to coordinate cover deployment and retraction with the daily tracking process.

## Tracking Accuracy

The final pointing accuracy depends on the whole chain:

* RTC accuracy
* Location accuracy
* Solar calculation
* Mechanical backlash
* Structural flex
* Axis sensor accuracy
* Sensor calibration
* Axis offset
* Driver deadband
* Actuator synchronization

Software can calculate a precise target, but the physical tracker still has to reach it repeatably.
