# Drivers & Scheduling

Drivers and the scheduler sit between panel geometry and physical actuator movement.

They solve two different problems.

**A driver turns a position target into actuator motion.**

**The scheduler decides what daily tracking stage the panel should be in.**

# Drivers

`HelioDriver` is a sub-object that owns:

* Target setpoint
* Track range
* Travel rate
* Driving state
* Enabled state
* A list of actuator attachments

Drivers expose a driving-state signal and can report their maximum target offset.

## Absolute Driver

`HelioAbsoluteDriver` is intended for hardware where the command itself represents position.

The source describes it as suitable for normal positional servos.

The target offset is converted into an actuator intensity or calibrated position command.

A travel rate of `FLT_UNDEF` represents instantaneous positioning from the driver's point of view.

That does not mean the real servo moves instantly. It means the driver does not need to integrate a commanded travel rate to work out the next position.

## Incremental Driver

`HelioIncrementalDriver` is intended for continuous motors and actuators that must move until feedback reaches the target.

It uses:

* Nearby range
* Aligned range
* Maximum allowed difference between actuators
* Travel rate

The driver can move coarsely while far from the target, then switch to finer control near the target.

It considers the axis aligned once the error is within the aligned range.

The incremental path also accounts for actuator coast. A motor can keep moving briefly after power is removed, so the driver can hold position when the predicted coast would carry the mechanism through the target instead of immediately commanding the opposite direction.

### Synchronized Actuators

An incremental driver can coordinate several actuators on the same track.

All participating actuators need position data.

The driver attempts to prevent the leading and trailing actuators from exceeding the configured maximum difference.

This is important for a large panel driven by multiple linear actuators where racking the frame can create substantial mechanical stress.

The software check should still be backed by a mechanically tolerant design.

# Scheduler

`HelioScheduler` manages the daily panel process.

It creates one tracking process per relevant panel and handles day changes, twilight, environmental reporting, and driver setup.

## Tracking Stages

The current process is:

`Init → Warm → Uncover → Clean → Track → Cover`

### Init

The scheduler prepares the process and resolves what hardware is available.

### Warm

If the panel has heating or de-icing equipment and the configured condition requires it, pre-dawn warming can occur before normal movement.

The scheduler has a configurable pre-dawn heating duration.

### Uncover

A fitted panel cover can be retracted before tracking.

### Clean

Cleaning hardware such as sprayers or wipers can run on the configured schedule.

The scheduler stores:

* Cleaning interval in days
* Pre-dawn cleaning duration

### Track

Normal solar tracking occurs.

The panel calculates or measures the target alignment, drivers convert it into movement requests, and actuators perform the physical motion.

### Cover

At the end of the active sequence, the controller can return the panel and cover system to the configured night or protected state.

## Environmental Reporting

The scheduler stores an environmental report interval.

This is independent from the much faster update and movement-control loops.

## Daytime Mode

The scheduler tracks daily twilight and maintains a daytime-mode flag.

Panels receive this state so they can distinguish normal daytime tracking from night behavior without each panel separately owning the complete day-change logic.

## Storm Behavior

Tracking panels can provide a storm trigger.

When a storm condition is active, normal tracking policy can be interrupted in favor of protective behavior.

A safe storm response is installation-specific.

For some trackers a flat position reduces wind loading. For others a vertical or edge-on position is safer.

The mechanical design determines the correct target.

## Testing Drivers

Good host tests should change the simulated position and verify that the driver changes state and actuator direction correctly.

Useful cases include:

* Target above current position
* Target below current position
* Inside aligned range
* Entering nearby/fine range
* Multiple actuators drifting apart
* Maximum synchronization difference
* Disabled driver
* Target change while moving
* End-stop or travel-limit condition

For an incremental driver, the important question is not only "did update run?" It is "did the motion request move the mechanism toward the target without allowing the controlled actuators to get dangerously out of step?"
