# Extra Goodies Supplied

The Helioduino repository contains complete example systems, host tests, data-writing tools, and support files in addition to the core source.

## Examples

The current `develop` branch includes:

### `examples/SimpleLDR`

The simplest introduction to a light-balanced tracker.

It is a good starting point for understanding panel objects and opposing LDR sensors without first dealing with full calculated solar tracking.

### `examples/DATracking`

The dual-axis calculated-tracking example.

This is the best reference for a normal tracking installation that uses time, location, axis movement, and the broader scheduler.

### `examples/FullSystem`

A larger build intended for MCUs with enough Flash to include a wider set of controller and UI features.

### `examples/DataWriter`

Exports library data and support information to external storage for builds that use externalized data.

## Host Tests

Core software tests can run on a development machine:

```sh
cmake -S tests -B build-host
cmake --build build-host
ctest --test-dir build-host --output-on-failure
python3 tests/validate_source.py
```

These tests are useful for driver logic, scheduler state changes, source validation, serialization, and other hardware-independent behavior.

## Real Tracker Tests

A host test cannot prove:

* Motor polarity
* Limit-switch wiring
* Mechanical backlash
* Structural stiffness
* Wind response
* Axis-sensor calibration
* Driver-current capability
* Relay or H-bridge behavior
* Water resistance
* Cable strain relief

Before allowing unattended operation, test each axis at low risk and confirm that every software direction agrees with the real mechanism.

## Optional UI

tcMenu-based GUI support can be enabled when a local or remote interface is wanted.

Display and input support depends on the configured libraries and target board.

Constrained devices can disable the GUI or use a smaller build.

## Optional Networking

WiFi, ESP-AT WiFi, Ethernet, MQTT, and remote UI access are optional.

The calculated solar path does not require an online ephemeris service.

## Storage

EEPROM and SD can be used for configuration and data.

Keeping a known-good configuration backup is especially helpful when changing axis calibration, panel offsets, or scheduler behavior.

## `extra`

The `extra` directory contains selected device documentation and project support material.

Always verify the exact part fitted to the tracker against the manufacturer's current documentation.

Solar tracker hardware is often sold in many mechanically similar but electrically different variants.
