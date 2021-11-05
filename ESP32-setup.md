USAGE| |SERIAL| |PINS ON ESP32
-------|-|------|-|--------------
Sensor 1	|	>	|	a.	|	>	| 36 
Sensor 2	|	>	|	b.	|	>	| 39 
Sensor 3	|	>	|	c.	|	>	| 34 
Sensor 4	|	>	|	d.	|	>	| 35 
Sensor 5	|	>	|	e.	|	>	| 32 
Sensor 6	|	>	|	f.	|	>	| 33 
Sensor 7	|	>	|	g.	|	>	| 25 
Sensor 8	|	>	|	h.	|	>	| 26 
Sensor 9	|	>	|	i.	|	>	| 27 
Battery	|	>	|	j.	|	>	| 14 

![](https://github.com/Macka323/chair/blob/main/images/chair_numbers.png?raw=true)

![](https://github.com/Macka323/chair/blob/3c6e366ef7a8af97cf643a411a2dc518c741f27e/images/ESP32%20Dev%20Kit%20Pinout.png?raw=true)

![](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/_images/esp32-devkitC-v4-pinout.png)

| 1    |      | 2    |      | 3    |      | 4    |      |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| 1    | 256  | 257  | 512  | 513  | 768  | 769  | 1024 |

1.257.513.769

256.512.768.1024

| 0    | green  |
| ---- | ------ |
| 1    | red    |
| 2    | yellow |





<figure class="wp-block-table rnt-responsive-table"><table><tbody><tr><td><strong>GPIO</strong></td><td><strong>Input</strong></td><td><strong>Output</strong></td><td><strong>Notes</strong></td></tr><tr><td><strong>0</strong></td><td><span class="rnthl rntcyellow">pulled up</span></td><td><span class="rnthl rntcyellow">OK</span></td><td>outputs PWM signal at boot</td></tr><tr><td><strong>1</strong></td><td><span class="rnthl rntcred">TX pin</span></td><td><span class="rnthl rntcyellow">OK</span></td><td>debug output at boot </td></tr><tr><td><strong>2</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td>connected to on-board LED</td></tr><tr><td><strong>3</strong></td><td><span class="rnthl rntcyellow">OK</span></td><td><span class="rnthl rntcred">RX pin</span></td><td> HIGH at boot </td></tr><tr><td><strong>4</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>5</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td>outputs PWM signal at boot </td></tr><tr><td><strong>6</strong></td><td><span class="rnthl rntcred">x</span></td><td><span class="rnthl rntcred">x</span></td><td>connected to the integrated SPI flash</td></tr><tr><td><strong>7</strong></td><td><span class="rnthl rntcred">x</span></td><td><span class="rnthl rntcred">x</span></td><td>connected to the integrated SPI flash</td></tr><tr><td><strong>8</strong></td><td><span class="rnthl rntcred">x</span></td><td><span class="rnthl rntcred">x</span></td><td>connected to the integrated SPI flash</td></tr><tr><td><strong>9</strong></td><td><span class="rnthl rntcred">x</span></td><td><span class="rnthl rntcred">x</span></td><td>connected to the integrated SPI flash</td></tr><tr><td><strong>10</strong></td><td><span class="rnthl rntcred">x</span></td><td><span class="rnthl rntcred">x</span></td><td>connected to the integrated SPI flash</td></tr><tr><td><strong>11</strong></td><td><span class="rnthl rntcred">x</span></td><td><span class="rnthl rntcred">x</span></td><td>connected to the integrated SPI flash</td></tr><tr><td><strong>12</strong></td><td><span class="rnthl rntcyellow">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td>boot fail if pulled high</td></tr><tr><td><strong>13</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>14</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td>outputs PWM signal at boot</td></tr><tr><td><strong>15</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td>outputs PWM signal at boot</td></tr><tr><td><strong>16</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>17</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>18</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>19</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>21</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>22</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>23</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>25</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>26</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>27</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>32</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>33</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td><span class="rnthl rntcgreen">OK</span></td><td></td></tr><tr><td><strong>34</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td></td><td><span class="rnthl rntcyellow">input only</span></td></tr><tr><td><strong>35</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td></td><td><span class="rnthl rntcyellow">input only</span></td></tr><tr><td><strong>36</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td></td><td><span class="rnthl rntcyellow">input only</span> </td></tr><tr><td><strong>39</strong></td><td><span class="rnthl rntcgreen">OK</span></td><td></td><td><span class="rnthl rntcyellow">input only</span></td></tr></tbody></table></figure>