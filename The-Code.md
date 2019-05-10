The following are descriptions of each function in the 'Final.ino' code. What they're for and how they work.

**Important variables:**

Every gym machine to track will need 5 variables initialized. One to track the beam's state, one size 6 array to track various values, one size 3 array to implement timers, and two storage variables (avg number of uses, and avg use time per day). How to initialize and use these variables is described in detailed comments within the code. 

`uint8_t 'Variable'[5] = {row,column,state,total usage amount, color count}` - One of these arrays is needed for each gym machine to track (ex: 3 machines, 3 arrays). The array should be initialized with the machine's associated LED's row and column location, and the remaining 4 slots should be set to 0. The program will update these values.

`unsigned long 'tVariable'[2] = {turn off delay, turn on time, total use time}` - Initialized with 0's. Program uses this array to keep track of the total usage time of a gym machine during the day.


**Functions:**

`uint16_t XY(uint8_t row, uint8_t column)` - returns the correct LED index number given its X/Y coordinates in the LED matrix. This is called by the 'Change1LED' function and does not need to be called by the user.

`void Change1LED(uint8_t Equip[6], uint8_t *color)` - changes the LED associated with the referenced equipment array to the color specified. This is called by another function and does not need to be called by the user.

`void UpdateState(boolean beambroke, uint8_t Input[6], unsigned long t[3], float *AvgUseTimerPerDayStore)` - this function updates an LED's state based on the IR beam. It incorporates delays and counts to verify the accuracy of the beam's state before calling the 'Change1LED' function to change an LED's color or turn it on/off. This function also updates a machine's usage time and the number of uses. The function is called in the main loop by the user, in order to allow them control of the number of gym machines to be tracked.

`void DoSave(uint8_t Input[6], unsigned long t[3], float *AvgUsesPerDayStore, float *AvgUseTimerPerDayStore)` - updates, saves, and prints a variable's data to the specified storage variable.

`void ShowRcvr(boolean BeamBroke, const byte LED)` - changes the state of an indicator LED directly based on the beam's state. Useful for making sure the IR Receivers and IR LEDs are lined up properly.