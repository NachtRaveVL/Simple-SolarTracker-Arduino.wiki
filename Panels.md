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

Axis offsets compensate for the panel's installed or calibrated facing position.

They are geometry corrections, not sensor-calibration or solar-position corrections.

A tracking panel can update its alignment offset when the actual facing position is supplied through `notifyAlignmentChanged()`.

The user axis offset remains separate from any correction applied to calculated solar position. This is important because a tracker may be physically installed a few degrees away from its ideal reference even when the solar calculation itself is correct.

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
* Calculated native sun position
* Optional daily network correction
* Desired facing position
* Axis-angle sensors
* Temperature
* Wind speed
* Power usage
* Heating trigger
* Storm trigger
* Last alignment-maintenance date
* Last cleaning date

This mode does not require a light sensor or network connection to know where the sun should be.

Accurate time and location are enough for the native solar calculation. Axis feedback or well-characterized actuator motion is still needed for the physical mechanism to reach the calculated position.

## Native Solar Position

The native solar position is calculated locally using the configured time and location.

This is the baseline tracking source and does not depend on WiFi, Ethernet, an Internet service, or any other remote system.

Optional networking can improve or refine this value, but it is not required for normal solar tracking.

If no network solar-position data is available, the locally calculated position is used unchanged.

## Optional Daily Network Correction

A tracking panel can accept solar-position samples from an optional network source.

Rather than replacing the local solar calculation, Helioduino compares the network position with the native calculated position and learns the difference between them.

The correction is accumulated as a running average for the current day.

This avoids storing an entire remote tracking curve or repeatedly switching between two independent target sources.

Once enough samples have been collected, the learned correction is applied to the native solar position.

The tracking target therefore follows this order:

1. Native calculated solar position
2. Optional learned daily network correction
3. User or mechanical axis offset
4. Axis driver target

Keeping these stages separate prevents network correction from overwriting the panel's physical calibration.

### Network Loss

If a useful correction has already been learned for the current day and the network connection disappears, the panel continues using that learned correction.

It does not immediately jump back to the uncorrected native curve.

This prevents connection loss or repeated network reconnects from causing the tracker to move back and forth between slightly different target positions.

If no correction was learned that day, the panel simply continues using the native calculation.

### Daily Reset

The learned network correction belongs to the current solar day.

When the date changes, the correction and its sample count are cleared.

A new correction can then be learned from fresh network samples for the new day.

This prevents an old correction from being carried indefinitely into changing seasonal solar geometry.

## Reflecting Panel

`HelioReflectingPanel` builds on calculated tracking.

Instead of facing the panel directly toward the sun, it calculates the orientation needed to reflect sunlight toward a configured target direction.

This is useful for mirror or heliostat-style systems.

The target direction is stored as the reflect position.

When an optional daily network correction is available, the corrected solar position is used before the reflection geometry is calculated.

## Solar Position and Facing Position

A calculated panel keeps the solar position and desired facing position as separate values.

The solar position represents where the sun is calculated to be.

The facing position represents where the physical panel should point after any solar correction, reflection geometry, home-position logic, and mechanical axis offset have been applied.

For a normal photovoltaic tracking panel, those values are closely related.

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
* Native solar calculation
* Optional network correction
* Mechanical backlash
* Structural flex
* Axis sensor accuracy
* Sensor calibration
* Axis offset
* Driver deadband
* Motor coast
* Actuator synchronization

Software can calculate a precise target, but the physical tracker still has to reach it repeatably.

Helioduino intentionally allows a small amount of mechanical tolerance rather than forcing free-running motors to constantly hunt for a mathematically perfect position.

See [[Actuators]] and [[Drivers & Scheduling]] for the motion-control side of the tracking system.