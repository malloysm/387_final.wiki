# Current Progress

### Main Goal

**Complete** - Project successfully uses IR beams to show the usage of 3 gym machines on an LED matrix. LED color varies based on the stored and tracked 'usage time' statistic.

### Basic Goal

**Complete** - Project successfully determines if a IR beam is broken, and turns on the correct corresponding LED. The Project incorporates short delays and counters to minimize errors in tracking machine usage.

### Additional Features

**1. Complete** - Multiple sensors were incorporated to show usage of multiple machines. Limited by the number of pins on the Arduino.

**2. Complete** - Statistics were collected. Average usage time and average number of uses per day were tracked.

**3. Complete** - The statistics from step 2 were saved to the EEPROM and updated at the end of each day.

**4. Complete** - LED colors successfully vary based on the current usage vs. the average usage time. Red for less than 75% of the average usage time, yellow for in between 75-125%, and blue for more than 125%.

**5. In Progress** - Wireless has not been implemented yet. Bootloading an ATMEGA328 chip was successfully achieved to reduce cost by avoiding having to purchase multiple Arduinos to connect the NRF24L01 chips to. The NRF24L01 chips themselves have not been implemented yet. Incorporating them should allow the usage tracking of many more machines, as it will no longer be limited by the number of pins on the main Arduino.

### Even More Additional Features

**1. Not Attempted** Other sensors have been researched but not tested. A light sensor or IR range sensor may work better than an IR beam if the gym machine requires all users to sit in the same exact location.

**2. Not Attempted** No gym website/app has been implemented.