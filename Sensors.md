## Basics

A `Sensor` is a controller object that used for measuring objects in the physical world. Sensors are typically analog and/or digital in nature, and most come already calibrated and ready for use. Digital sensors typically use the OneWire communication protocol to digitally transmit its Measurements. Analog devices have a variable voltage signal that can be read, refined, and then turned into usable Measurements. Both systems, at their core, utilize an ADC (analog-to-digital-conversion), some with the ability to have their analog resolution increased from 8-bits to up to 12-bits, giving more accurate measurements. Sensors are primary concerned with making measurements, on interval, and then broadcasting those measurements out for various Objects to utilize, as well as the Publisher to forward to data monitoring and logging systems.

Sensors come in a variety of types: binary sensors (e.g. ice indicators, with ISR capability), analog sensors (e.g. ultrasonic distance), and digital DHT* air temperature/humidity sensors.

### Supported Sensors

- **Ice indicator** (binary)
- **Light intensity** (analog LDR/photoresistor)
- **Temperature/humidity** (analog/digital DHT*)
- **Power usage/generation meter** (analog)
- **Tilt-angle sensor** (analog)
- **Position sensor** (binary/analog, includes endstops & linear actuators /w feedback)
- **Wind speed sensor** (analog)
