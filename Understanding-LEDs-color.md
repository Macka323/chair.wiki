| Color | Status | Number | Codes for esp32 |
| ------ | ------ | ----- | ------ |
| |On the dashboard ||
| gray | disabled | 0|
|blue | not sitting|1|
|green - orange - red | sitting quality|2|
||On the status led||
|blue | not sitting and ready to go|1|
|green | sitting properly|3|
|yellow | not sitting properly|4|
|red | forbidden sitting|5|
||LEDs on the chair||
|rainbow|idle|1|1051|
|green | sitting properly|3|1053|
|yellow |not sitting properly|4|1054|
|red | forbidden sitting|5|1055|
|none | clearing the LEDs |7|1057|

# Sending commands to the ESP32 to control the LEDS
|value | what it does |
| --- | ---- |
| 0-255 | r value|
| 256-511 | g value|
| 512-767 | b value |
| 768-1023 | brightness | 
| 1050-1060 | LEDs animation|

### the default brightness is 60
