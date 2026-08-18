# Measurements & Publishing

Helioduino uses measurement objects to move sensor data through the controller in a consistent form.

Each measurement includes context in addition to the raw number.

## Measurement Model

The measurement system supports binary, single-value, double-value, and triple-value records.

Measurements include:

* UTC timestamp
* Polling frame
* Value or values
* Units for numeric rows

This lets panels, drivers, triggers, rails, logging, and publishing all consume the same measurement representation.

## Multi-Row Sensors

Some sensors report several values at once.

A DHT device is a common example.

Attachments and triggers select a row so one physical device can supply several independent pieces of system data.

## Position Data

For tracking, position measurements deserve special attention.

A driver needs the position units and calibration to match the axis or actuator model.

A smooth but incorrectly scaled position signal will still drive the tracker to the wrong place.

## Power Data

Panel production and tracker consumption can both be measured.

Recording both allows later evaluation of:

* Tracking gain
* Motion energy cost
* Heater energy
* Cleaning overhead
* Idle consumption

For small systems the tracker can consume a meaningful fraction of the additional energy it gains by tracking. Measurement is the best way to know.

## Logger

The logger records system events and state changes.

This is useful for answering questions such as:

* When did the storm condition begin?
* When did the panel cover?
* When was the panel last cleaned?
* Did an actuator hit a limit?
* When did a configuration or process change?

## Publisher

The publisher records measured values at intervals.

Supported output can include CSV files on external storage.

MQTT publishing is available when networking and MQTT are enabled.

## Networking Is Not Required

A tracker can log locally and operate normally without WiFi or Ethernet.

MQTT is an optional route for sending the same class of data to another system.

The motion-control loop should not depend on broker availability.

## Sampling Versus Publishing

Sensor polling and data publishing do not need the same interval.

A position sensor may need frequent updates for motion control while a CSV record every few seconds or minutes is more than enough for historical analysis.

Choose the publishing interval based on what will be learned from the data, not simply the fastest rate the MCU can write.
