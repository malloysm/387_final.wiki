# Display Gym Equipment Usage
### Main Goal
Show multiple gym machines' usage on an LED matrix, with different colors representing the current usage time vs. the average usage time. Machine usage will be determined using IR beam sensors that will transmit data to an Arduino.

### Basic Goal
Determine if a gym machine is in use and update it to a display at the front of the gym. This will be done by using an IR sensor to detect if a beam is broken (person sitting at machine). If the beam is broken an LED corresponding to the equipment in an LED matrix will be turned on. After the beam is restored for a set amount of time the LED will be turned off, indicating the equipment is no longer in use.

### Additional Features
These are the features I will implement in the project, and the order I plan on doing them.

**1.** Add multiple sensors to show usage of multiple different machines.

**2.** Collect data. Keep track of statistics such as: average usage time, peak usage times during the day, average number of uses per day, etc. (Assuming the Arduino is on 24/7, or is turned on when the gym opens and turned off when the gym closes)

**3.** Store statistic averages using the Arduino's EEPROM.

**4.** LED color varies based on the current usage vs. the average usage time.

**5.** Send usage updates to Arduino wirelessly, perhaps by using the NRF24L01 chip. Not necessary to the main goal, but I hope to implement it.

### Even More Additional Features
These features will be the last to be implemented if time allows, but are not high on my priority list.

**1.** Use different sensors for equipment where an IR beam is not feasible. 

**2.** Update the usage info and statistics to the gym's website/app.