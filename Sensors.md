# Sensors

Sensors provide the feedback Helioduino uses to understand panel position, light, power, weather, and equipment state.

The sensor class architecture is intentionally general so the same measurement pipeline can be reused for several physical devices.

## Sensor Families

The code provides the same broad sensor-class pattern used by the companion Hydruino project:

* Binary sensors
* Analog sensors
* Generic digital sensors
* DHT temperature and humidity sensors
* Supported digital temperature sensors

The specific `Helio_SensorType` tells the rest of the controller what the measurement represents.

## Light Sensors

LDR balancing panels use opposing light-intensity sensors.

A single-axis panel normally needs one opposing pair.

A dual-axis balancing panel can use four LDR inputs, two for each axis.

The panel compares the sensors rather than trying to turn one raw LDR value into a solar angle.

Sensor matching, physical shielding, divider geometry, and installation symmetry matter greatly for this approach.

## Position Sensors

Incremental drivers require position information from their controlled actuators.

Position feedback might come from a potentiometer, encoder interface, inclinometer, or another sensor arrangement supported by the build.

The important requirement is that the value be calibrated into the same physical coordinate or travel units the driver expects.

## Power Sensors

Panels can attach to a power-production sensor.

Tracking panels can also attach to a power-usage sensor.

These measurements allow the controller to record how much power is being produced and how much the tracking hardware itself consumes.

This can be useful when evaluating whether extra tracker motion is actually worth the energy and mechanical wear.

## Environmental Sensors

Tracking panels can attach to environmental measurements including:

* Temperature
* Wind speed

These values can feed triggers for de-icing, storm protection, reporting, and other scheduler decisions.

## Binary Inputs

Binary sensors are useful for discrete hardware states such as:

* Limit switches
* Ice indicators
* Cover position contacts
* Hardware fault signals

Where supported by the MCU, a binary sensor can use an interrupt.

A stable-time setting helps debounce contacts and reject short glitches.

## Analog Inputs and Calibration

Analog sensors read a normalized electrical level and convert it into a measurement.

Calibration should be performed before the value is used for tracking.

For an axis sensor, poor calibration becomes angular error.

For a wind sensor, poor calibration can become a safety problem.

## Multi-Row Measurements

A digital sensor such as a DHT can provide several rows from one physical reading.

Attachments store the measurement row they need so temperature and humidity can be used independently.

## Polling

Sensors cache measurements and track the polling frame.

The controller can reuse sufficiently recent data instead of hammering a slow peripheral on every call.

A caller can still force a fresh measurement when required.

## Sensor Role

A sensor should answer "what is happening?"

A [[Triggers|trigger]] answers "has this crossed a condition?"

A [[Drivers & Scheduling|driver]] answers "how should the mechanism move?"

Keeping those layers separate makes hardware substitutions much easier.
