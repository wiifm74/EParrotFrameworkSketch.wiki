# Pressure Sensors
## No Pressure Sensor - Default
The framework sketch provides default support for no pressure sensor.  In this case, pressure is set to 1013.25hPa.
``
const float defaultPressure = 1013.25;
``
## BMP180 Pressure Sensor
The framework sketch provides support for the BMP180 pressure sensor using either:
### Adafruit BMP180 Library
### Sparkfun BMP180 Library