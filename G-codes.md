# Vector 3 Sprinter Firmware Guide V1.01


## G-codes

### G0	Same as G1
### G1	Coordinated Movement XYZE
### G2	Controlled Clockwise Arc Move - Not implemented
### G3	Controlled Anticlockwise Arc Move - Not implemented
### G4	Dwell (wait for), P micro seconds, S seconds
### G28	Home All Axis (X=0 Y=0 Z=0)
### G29	Same as G30.
### G30	Detailed Z probe.  Code there but inoperative.
### G90	Use Absolute Coordinates
### G91	Use Relative Coordinates
### G92	Set current position to coordinates given
## M-codes
### M4	Query status. 								(Unique to the V3)
### M5	Reset Status and clears error flag. 					(Unique to the V3)
### M20	List SD Card.
### M21	Initialise SD card.
### M22	Release SD card.
### M23	Select file.
### M24	Start SD print.
### M25	Pause SD print.
### M26	Set SD index.
### M27	Get SD status.
### M28	Start SD write.
### M29	Stop SD write. Code there but commented out.				(Disabled)
### M80	ATX PSU power on.
### M81	ATX PSU power off.
### M82	Set extruder to absolute mode.
### M83	Set extruder to relative mode
### M84	Stop idle hold.
### M85	Set inactivity shutdown timer.
### M92	Set axis steps per units.
### M104	Set Extruder Temperature
### M105	Query Extruder and Bed temperature.
### M106	Fan on.
### M107	Fan off.
### M109	Wait for Extruder to reach temperature.
### M114	Get Current Position
### M115	Get Firmware Version and Capabilities
### M119	Get End stop Status
### M140	Set heated bed temperature.
### M190	Wait for heated bed to reach temperature.
### M201	Set max printing acceleration
### M202	Set max travel acceleration
### M203	Save Z axis adjustment in EEPROM					(Unique to the V3)
### M205	Query advance settings - Code there but commented out.		
### M211	sends 211 to V3_I2C device, extruder Red LED on			        (Unique to the V3)
### M212	sends 212 to V3_I2C device, extruder Red LED flashing			(Unique to the V3)
### M213	sends 213 to V3_I2C device, extruder Green LED on			(Unique to the V3)
### M214	sends 214 to V3_I2C device, extruder Green LED flashing		        (Unique to the V3)
### M215	sends 215 to V3_I2C device, extruder Blue LED on			(Unique to the V3)
### M216	sends 216 to V3_I2C device, extruder Blue LED flashing			(Unique to the V3)
### M217	sends 217 to V3_I2C device, extruder White LED on			(Unique to the V3)
### M218	 sends 218 to V3_I2C device, extruder White LED flashing		(Unique to the V3)
### M219	 sends 219 to V3_I2C device, extruder Orange LED on			(Unique to the V3)
### M220	 sends 220 to V3_I2C device, extruder Orange LED flashing		(Unique to the V3)
### M221	 sends 221 to V3_I2C device, extruder Head LED OFF			(Unique to the V3)
### M222	 sends 222 to V3_I2C device, front button LED Red			(Unique to the V3)
### M223	 sends 223 to V3_I2C device, front button LED Red Flashing		(Unique to the V3)
### M224	 sends 224 to V3_I2C device, front button LED Green			(Unique to the V3)
### M225	 sends 225 to V3_I2C device, front button LED Green flashing		(Unique to the V3)
### M226	 sends 226 to V3_I2C device, front button LED Blue			(Unique to the V3)
### M227	 sends 227 to V3_I2C device, front button LED Green flashing		(Unique to the V3)
### M228	 sends 228 to V3_I2C device, front button LED White			(Unique to the V3)
### M229	 sends 229 to V3_I2C device, front button LED White flashing		(Unique to the V3)
### M230	 sends 230 to V3_I2C device, front button front LED Orange		(Unique to the V3)
### M231	 sends 231 to V3_I2C device, front button front LED Orange flashing	(Unique to the V3)
### M232	 sends 232 to V3_I2C device, front button front LED OFF			(Unique to the V3)
### M233	 sends 233 to V3_I2C device, Short Beep x 3				(Unique to the V3)
### M234	 sends 234 to V3_I2C device, Long Beep x 1 (3 sec) 			(Unique to the V3)
### M235	 sends 235 to V3_I2C device, Beep every sec, 3 min. 			(Unique to the V3)
### M236	 sends 236 to V3_I2C device, Beep Off					(Unique to the V3)
### M237	 Hood Switch Enable							(Unique to the V3)
### M238	 Hood Switch Disable							(Unique to the V3)
### M239	 sends 239 to V3_I2C device, Short Beep					(Unique to the V3)
### M240	 set Z_MAX_LENGTH_M240						        (Unique to the V3)
### M301	 Set PID parameters
