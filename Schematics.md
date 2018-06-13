# Schematics

We should put the schematics here.

|             	|           	|     	|    	|          	|          	|
|-------------	|-----------	|-----	|----	|----------	|----------	|
| PD+         	| VCC       	| 1   	| 2  	| V_BATT   	| PD Volt+ 	|
| PI USB_3    	| USB_3     	| 3   	| 4  	| GND      	| PD Volt- 	|
| PI USB_2    	| USB_2     	| 5   	| 6  	| D1       	| Solenoid 	|
| PD-         	| GND       	| 7   	| 8  	| D2       	| Solenoid 	|
| ESC F       	| Teensy 3  	| 9   	| 10 	| D3       	| Solenoid 	|
| ESC B       	| Teensy 4  	| 11  	| 12 	| D4       	| Solenoid 	|
| ESC L       	| Teensy 5  	| `13 	| 14 	| D5       	| Solenoid 	|
| ESC R       	| Teensy 6  	| 15  	| 16 	| GND      	| ESC F    	|
|             	| Step B2   	| 17  	| 18 	| R28      	|          	|
|             	| Step B1   	| 19  	| 20 	| R18      	|          	|
|             	| Step A1   	| 21  	| 22 	| R4       	|          	|
|             	| Step A2   	| 23  	| 24 	| GND      	| ESC B    	|
| 12V In      	| 12V       	| 25  	| 26 	| GND      	| ESC L    	|
| HP1         	| 12V       	| 27  	| 28 	| GND      	| ESC R    	|
| NC           	| 12V       	| 29  	| 30 	| Teensy 0 	| KSW      	|
| HP1         	| Teensy 15 	| 31  	| 32 	| NC       	|          	|
| HP2 	        | Teensy 16 	| 33  	| 34 	| NC       	|          	|
| HP3           | Teensy 17 	| 35  	| 36 	| NC       	|          	|
|             	| Teensy 2  	| 37  	| 38 	| NC       	|          	|
| KSW         	| Teensy 1  	| 39  	| 40 	| NC       	|          	|