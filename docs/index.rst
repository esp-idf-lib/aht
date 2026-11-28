aht: AHT10, AHT15 and AHT20 humidity and temperature sensors
============================================================

ESP-IDF driver for the AHT10, AHT15 and AHT20 humidity and temperature sensors.
The driver talks to the sensor over I2C through `i2cdev`, triggers a single
measurement on request and returns calibrated values in degrees Celsius and
relative humidity in percents. AHT10 and AHT15 share one command set, AHT20 has
its own calibration command and appends a CRC-8 to the measurement frame, which
the driver checks.

Features
--------

- Temperature in degrees Celsius and relative humidity in percents.
- AHT10, AHT15 and AHT20 support; the type is a field of the device descriptor.
- Calibration check: the sensor reports whether the factory calibration is valid.
- Soft reset that re-initialises the sensor.
- CRC-8 check of the AHT20 measurement frame: a corrupted frame is rejected
  instead of converted into a plausible number.
- Polling for the end of the measurement with a timeout instead of a blind delay.
- Several sensors on one bus, one descriptor per device.
- Thread safety through the i2cdev device mutex.

Hardware
--------

============================  =========================================
Module pin                    Connect to
============================  =========================================
VDD                           3.3 V (see the datasheet of your part)
GND                           GND
SDA                           any GPIO, I2C data, needs a pull-up
SCL                           any GPIO, I2C clock, needs a pull-up
ADDR                          GND or VDD, selects the I2C address
============================  =========================================

The address is fixed by the ADDR pin:

- ADDR tied to GND: ``0x38`` (``AHT_I2C_ADDRESS_GND``)
- ADDR tied to VDD: ``0x39`` (``AHT_I2C_ADDRESS_VCC``)

The driver rejects any other address in ``aht_init_desc()``. The bus runs at
400 kHz. The modules have no pull-ups of their own; use 4.7 kΩ from SDA and SCL
to 3.3 V unless the breakout board already has them.

Usage
-----

Initialize ``i2cdev`` once per application, then initialize a descriptor per
sensor and call ``aht_init()`` once. ``aht_get_data()`` triggers the
measurement, waits for the sensor to finish it and reads the result; the output
values are written only when the call returns ``ESP_OK``. An example is in
``examples/default``.

Timing
------

==================================  ===========  =======
Operation                           AHT10/AHT15  AHT20
==================================  ===========  =======
Power-on before the first command   20 ms        40 ms
Calibration after the command       350 ms       10 ms
Measurement                         80 ms        80 ms
Reset                               20 ms        20 ms
==================================  ===========  =======

A measurement blocks the calling task for about 80 ms. If that is too long, run
the reads in a separate task; the device mutex keeps the bus safe.

Limitations
-----------

- The driver performs single measurements; the continuous mode
  (``AHT_MODE_CYCLE``) is not implemented and the field exists only for source
  compatibility.
- Only the two addresses above are accepted.
- The sensor has no unique ID, so nothing identifies it on the bus except the
  address.

 .. doxygenfile:: aht.h
