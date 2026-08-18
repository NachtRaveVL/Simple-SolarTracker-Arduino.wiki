# Controller Overview

Helioduino coordinates solar panels, sensors, actuators, motion drivers, scheduling, storage, logging, and optional user interfaces.

The current `develop` design separates the system into objects with specific responsibilities.

## Core Tracking Flow

For a calculated tracking panel, the control path is roughly:

1. The controller maintains current time and location.
2. The panel calculates the sun position.
3. The panel resolves the desired facing position.
4. The scheduler assigns and maintains axis drivers.
5. Each driver compares the target position with the available actuator position data or output model.
6. The driver requests motion from one or more actuators.
7. Sensors and triggers enforce position, travel, environmental, and safety conditions.
8. The panel state is updated as alignment changes.

For an LDR-balanced panel:

1. Opposing LDR sensors measure light intensity.
2. The panel compares the sensors on each active axis.
3. The panel determines which direction reduces the imbalance.
4. The appropriate axis driver requests motion.
5. The process stops once the configured alignment tolerance is reached or usable light is too low.

## Controller Responsibilities

The main `Helioduino` object provides system-wide services including:

* Object registration and lookup
* Update processing
* RTC and system time
* Location
* Solar and twilight calculations
* EEPROM and SD support
* Optional WiFi-backed storage
* Configuration loading and saving
* Autosave
* Sensor polling
* Scheduler
* Logger and publisher
* Optional networking
* Optional local and remote UI
* Measurement-mode configuration

## Tracking and Balancing Modes

Helioduino can be initialized around calculated tracking or LDR balancing.

This system mode affects the normal panel-control strategy, but the underlying object model remains reusable.

A calculated panel still uses sensors for axis feedback, wind, temperature, and power when those are installed.

An LDR-balanced panel still uses the same actuator, rail, logging, and storage infrastructure.

## Time and Location

Calculated tracking depends on good time and location data.

A normal offline setup can use:

* RTC
* Static latitude and longitude
* Optional static altitude

GPS can be added to provide position and time.

The controller uses SolarCalculator for local solar position and daily twilight calculations. This avoids making panel orientation dependent on an Internet service.

## Configuration Storage

Helioduino can save system and object configuration as JSON or binary data.

Typical backing stores include EEPROM and SD card. WiFi-backed storage is optional.

System data contains settings such as:

* System and measurement modes
* Time-zone offset
* Polling interval
* Autosave mode
* Location
* Scheduler settings
* Logger and publisher settings
* Optional network configuration

See [[Objects & Data]] for the runtime-object and serialized-data relationship.

## Daily Scheduler

The scheduler owns the larger daily tracking process rather than individual motors.

The current sequence is:

`Init → Warm → Uncover → Clean → Track → Cover`

This gives the controller places to coordinate de-icing, covers, cleaning, normal tracking, night return, and storm-related behavior.

See [[Drivers & Scheduling]].

## Networking Is Optional

A tracker does not require WiFi, Ethernet, MQTT, or a cloud service.

Networking can add:

* MQTT publishing
* Remote UI
* Network storage
* Other integrations

The basic tracking calculation and motion control remain local.

## UI Footprints

As with Hydruino, the GUI can be disabled or built in smaller and larger configurations depending on the target MCU.

tcMenu provides the main UI framework when GUI support is enabled.

## Host Tests

The `develop` branch can run core logic tests without a physical tracker:

```sh
cmake -S tests -B build-host
cmake --build build-host
ctest --test-dir build-host --output-on-failure
python3 tests/validate_source.py
```

Host tests are particularly useful for driver behavior, scheduler state changes, calculations, source validation, and serialization.

Real hardware testing is still required for motor direction, limit switches, feedback sensors, actuator travel, structural behavior, and electrical interfaces.

## Source Map

Useful starting files include:

* `src/Helioduino.*` - controller
* `src/HelioObject.*` - object model
* `src/HelioPanels.*` - panel classes and solar-facing logic
* `src/HelioDrivers.*` - motion control
* `src/HelioActuators.*` - relays, motors, and variable outputs
* `src/HelioSensors.*` - sensor classes
* `src/HelioTriggers.*` - thresholds and ranges
* `src/HelioScheduler.*` - daily tracking process
* `src/HelioRails.*` - power limits
* `src/HelioMeasurements.*` - measurement data

The `examples` directory shows these pieces assembled into actual tracker configurations.
