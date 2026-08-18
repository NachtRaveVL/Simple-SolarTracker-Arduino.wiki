# Actuators

Actuators are the hardware-control layer of Helioduino.

They switch loads, command motors, and produce variable outputs. They do not decide where the sun is or what angle the panel should face.

That higher-level job belongs to panels, drivers, and the scheduler.

## Actuator Classes

The current model includes:

* `HelioRelayActuator`
* `HelioRelayMotorActuator`
* `HelioVariableActuator`
* A reserved variable-motor class slot

The concrete variable/throttled motor implementation remains a TODO in the current `develop` branch.

## Base Actuator

`HelioActuator` stores:

* Actuator identity and type
* Parent panel
* Parent power rail
* Continuous power usage
* Calibration
* Enablement mode
* Active activation handles

An actuator can check whether it is allowed to enable before driving the output.

## Activation Handles

Like Hydruino, Helioduino uses activation handles to represent requests for actuator operation.

A request includes direction, intensity, and optional duration.

The handle must stay alive for the request to remain active.

This is useful when several parts of the system may need the same hardware, or when a process needs to keep an actuator enabled across several scheduler updates.

## Relay Actuator

`HelioRelayActuator` is the binary output class.

It can be used for equipment such as:

* Panel heaters
* Covers
* Brakes
* Sprayers
* Wipers
* Other switched loads

For directional use, the actuator model can express forward, reverse, or stopped state.

## Relay Motor Actuator

`HelioRelayMotorActuator` controls a motor with two digital outputs.

This is suited to forward/stop/reverse hardware such as an H-bridge or paired relay arrangement.

It adds:

* Travel range
* Distance units
* Continuous speed
* Position-sensor attachment
* Speed-sensor attachment
* Minimum trigger
* Maximum trigger
* Travel by distance
* Travel by time

The class accumulates motion information while active.

## Travel Limits

A motor can have minimum and maximum triggers.

These are important for linear actuators and mechanisms that must not be driven beyond physical travel.

Software limits are useful but should be backed by real limit switches or other independent protection where over-travel could damage the mechanism.

## Position Feedback

Incremental motion control works best when the actuator has position data.

The driver uses that feedback to determine how far the axis is from the target and whether multiple actuators are remaining synchronized.

See [[Drivers & Scheduling]].

## Variable Actuator

`HelioVariableActuator` produces a normalized analog output.

It is suitable for hardware that accepts a proportional control value.

Calibration can map the normalized output to meaningful units where the attached device has a known physical response.

## Variable Motor Status

`HelioVariableMotorActuator` is not a finished concrete class in the current branch.

Do not document variable-speed motor control as a completed library feature.

An incremental driver does have a travel-rate concept and can work with appropriate actuator behavior, but that is not the same as a finished variable-motor object.

## Power Rails

Actuators can belong to [[Rails|power rails]].

The rail can reject an activation if the shared power source lacks capacity.

This is particularly useful when several large linear actuators, heaters, or auxiliary loads share one supply.

## Mechanical Safety

Solar tracker actuators can generate enough force to injure people or damage the structure.

Use hardware limits, proper motor protection, emergency isolation, weather-rated wiring, and mechanical stops appropriate to the tracker.

The software should be one layer of the safety design, not the only layer.
