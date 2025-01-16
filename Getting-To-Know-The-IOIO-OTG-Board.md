# Getting To Know The IOIO-OTG Board

> This page contains information regarding the IOIO-OTG board. For information on the original (V1) IOIO board, please visit [This page](Getting-To-Know-The-Board).

## Overview
The IOIO-OTG board contains the following components:

1.  **USB connector** (micro-AB, female): Used to connect to host computer, an Android device or a Bluetooth dongle.
2.  **Power jack** (2-pin JST, female): Used for power supply to the board. Voltage between 5V-15V should be supplied.
3.  **GND pins** (10 pins): Ground connection.
4.  **VIN pins** (3 pins): Used for outputting the supply voltage to your circuit, or as an alternative input to the power jack.
5.  **5V pins** (3 pins): 5V output from the on-board regulator, which can be used in your circuit.
6.  **3.3V pins** (3 pins): 3.3V from the on-board regulator, which can be used in your circuit.
7.  **I/O pins** (46 pins, numbered 1-46): General purpose I/O pins. Some have special functions, see below.
8.  **PWR LED** (red): Lights when the IOIO is getting power.
9.  **STAT LED** (yellow): General purpose on-board LED, under application control.
10.  **MCLR pin**: Not normally used. Its purpose is for programming new bootloader firmware on the IOIO board.
11.  **BOOT pin**: Special pin used for getting the IOIO into bootloader mode on power-up. Note that this pin is shared with the stat LED.
12. **Charge current trimmer (CHG)**: Adjusts the amount of current supplied on the VBUS line of the USB when acting as a USB host. Typically used in battery-powered application with Android to prevent the Android from draining the battery quickly. Turning in the (+) direction increases charge current.
13. **Host switch**: In "A" mode, the IOIO-OTG will detect whether it should act as host or as device automatically, according to whichever USB connector is plugged in (micro-A or micro-B). To support non-standard USB cables or adapters that use micro-B type, move the switch to the "H" position to force host mode.

![IOIO-OTG Board](https://lh4.googleusercontent.com/-9LOoln07nQA/UQHn5Ll7esI/AAAAAAAAnLk/UrZ8ZakNXyA/s672/ioio-otg-guide.jpg)

## I/O Pins
The I/O pins are the essence of the IOIO. They are used to connect to external circuits using different interfaces.
The common denominator to all pins is that they can all serve as 3.3V [digital inputs](Digital-IO) or 3.3V [digital outputs](Digital-IO). In addition, many of the pins are capable of other functions as detailed in the table at the bottom of this page.

For convenience, the common pin functions are presented graphically on the bottom of the board, with a legend:

- Pins surrounded by a square can be used as analog inputs (3.3V). For more details, see [Analog Input](Analog-Input).
- Pins surrounded by a circle are 5V-tolerant, i.e. can be used as 5V logic inputs or product 5V logic output when used in open-drain mode with the help of a pull-up resistor. For more details, see [Digital I/O](Digital-IO).
- Pins marked with "P" can be used as peripheral inputs and outputs. Mainly, this includes [PWM](PWM-Output), [Pulse Input](Pulse-Input), [UART](UART), and [SPI](SPI). These are also indicated in the PPSo column of the table below.
- The pin marked with "Pi" can be used as peripheral input (but not output). 
- Pins marked with DAx and CLx are used for [TWI](TWI).


## Detailed Pin Function Table

This table applies to IOIO-OTG (V2.0) boards.<br>
Specific design files in EAGLE format can be downloaded [[here|https://github.com/ytai/ioio/tree/master/hardware]].

####Legend:
- A/D: pin can be used as analog input
- I2C: pin can be used as I²C: DAx - data pin if I²C module number x, CLx - clock pin if I²C module number x
- PPSi: pin can be used as input for remappable peripherals (input capture, UART, SPI)
- PPSo: pin can be used as output for remappable peripherals (UART, SPI, comparator output)
- 5V: pin is 5V tolerant: can be used as 5V input or 5V output in open-drain mode
- Comp: pin can be used as comparator input number as specified
- Prog: pin can be used for ICSP: use Vpp and either C1/D1, C2/D2 or C3/D3 which are clock and data, respectively

####Note:
All pins can be used as digital input / output (GPIO)

<table><tbody>
<tr><th><sub>IOIO pin</th><th><sub>A/D</th><th><sub>I²C</th><th><sub>PP<br>Si</th><th><sub>PP<br>So</th><th><sub>5V</th><th><sub>Co<br>mp.</th><th><sub>Pr<br>og.</th><th><sub>PIC pin</th><th><sub>PIC function</th></tr>
<tr><td><sub>1</td><td><sub></td><td><sub>DA1</td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>31</td><td><sub>SDA2/RP10/GD4/CN17/RF4</td></tr>
<tr><td><sub>2</td><td><sub></td><td><sub>CL1</td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>32</td><td><sub>SCL2/RP17/GD5/CN18/RF5</td></tr>
<tr><td><sub>3</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>42</td><td><sub>RTCC/DMLN/RP2/CN53/RD8</td></tr>
<tr><td><sub>4</td><td><sub></td><td><sub>DA0</td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>43</td><td><sub>DPLN/SDA1/RP4/GD8/CN54/RD9</td></tr>
<tr><td><sub>5</td><td><sub></td><td><sub>CL0</td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>44</td><td><sub>SCL1/RP3/GD6/CN55/RD10</td></tr>
<tr><td><sub>6</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>45</td><td><sub>RP12/GD7/CN56/RD11</td></tr>
<tr><td><sub>7</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>46</td><td><sub>DMH/RP11/INT0/CN49/RD0</td></tr>
<tr><td><sub>8</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>3D</td><td><sub></td><td><sub>47</td><td><sub>SOSCI/C3IND/CN1/RC13</td></tr>
<tr><td><sub>9</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>3C</td><td><sub></td><td><sub>48</td><td><sub>SOSCO/SCLKI/T1CK/C3INC/RPI37/CN0/RC14</td></tr>
<tr><td><sub>10</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>49</td><td><sub>VCPCON/RP24/GD9/VBUSCHG/CN50/RD1</td></tr>
<tr><td><sub>11</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>50</td><td><sub>DPH/RP23/CN51/RD2</td></tr>
<tr><td><sub>12</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>51</td><td><sub>RP22/GEN/CN52/RD3</td></tr>
<tr><td><sub>13</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>52</td><td><sub>RP25/GCLK/CN13/RD4</td></tr>
<tr><td><sub>14</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>53</td><td><sub>RP20/GPWR/CN14/RD5</td></tr>
<tr><td><sub>15</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>3B</td><td><sub></td><td><sub>54</td><td><sub>C3INB/CN15/RD6</td></tr>
<tr><td><sub>16</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>3A</td><td><sub></td><td><sub>55</td><td><sub>C3INA/SESSEND/CN16/RD7</td></tr>
<tr><td><sub>17</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>58</td><td><sub>GD10/VBUSST/VCMPST1/VBUSVLD/CN68/RF0</td></tr>
<tr><td><sub>18</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>59</td><td><sub>GD11/VCMPST2/SESSVLD/CN69/RF1</td></tr>
<tr><td><sub>19</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>60</td><td><sub>GD0/CN58/RE0</td></tr>
<tr><td><sub>20</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>61</td><td><sub>GD1/CN59/RE1</td></tr>
<tr><td><sub>21</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>62</td><td><sub>GD2/CN60/RE2</td></tr>
<tr><td><sub>22</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>63</td><td><sub>GD3/CN61/RE3</td></tr>
<tr><td><sub>23</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>64</td><td><sub>HSYNC/CN62/RE4</td></tr>
<tr><td><sub>24</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>1</td><td><sub>VSYNC/CN63/RE5</td></tr>
<tr><td><sub>25</td><td><sub></td><td><sub>CL2</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>2</td><td><sub>GD12/SCL3/CN64/RE6</td></tr>
<tr><td><sub>26</td><td><sub></td><td><sub>DA2</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>3</td><td><sub>GD13/SDA3/CN65/RE7</td></tr>
<tr><td><sub>27</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub>1D</td><td><sub></td><td><sub>4</td><td><sub>C1IND/RP21/CN8/RG6</td></tr>
<tr><td><sub>28</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub>1C</td><td><sub></td><td><sub>5</td><td><sub>C1INC/RP26/CN9/RG7</td></tr>
<tr><td><sub>29</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub>2D</td><td><sub></td><td><sub>6</td><td><sub>C2IND/RP19/GD14/CN10/RG8</td></tr>
<tr><td><sub>30</td><td><sub></td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub>2C</td><td><sub></td><td><sub>8</td><td><sub>C2INC/RP27/GD15/CN11/RG9</td></tr>
<tr><td><sub>31</td><td><sub>Y</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub>1A</td><td><sub>C3</td><td><sub>11</td><td><sub>PGEC3/AN5/C1INA/VBUSON/RP18/CN7/RB5</td></tr>
<tr><td><sub>32</td><td><sub>Y</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub>1B</td><td><sub>D3</td><td><sub>12</td><td><sub>PGED3/AN4/C1INB/USBOEN/RP28/CN6/RB4</td></tr>
<tr><td><sub>33</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>2A</td><td><sub></td><td><sub>13</td><td><sub>AN3/C2INA/VPIO/CN5/RB3</td></tr>
<tr><td><sub>34</td><td><sub>Y</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub>2B</td><td><sub></td><td><sub>14</td><td><sub>AN2/C2INB/VMIO/RP13/CN4/RB2</td></tr>
<tr><td><sub>35</td><td><sub>Y (ref +)</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>C1</td><td><sub>15</td><td><sub>PGEC1/AN1/VREF-/RP1/CN3/RB1</td></tr>
<tr><td><sub>36</td><td><sub>Y (ref -)</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>D1</td><td><sub>16</td><td><sub>PGED1/AN0/VREF+/RP0/CN2/RB0</td></tr>
<tr><td><sub>37</td><td><sub>Y</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>C2</td><td><sub>17</td><td><sub>PGEC2/AN6/RP6/CN24/RB6</td></tr>
<tr><td><sub>38</td><td><sub>Y</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub>D2</td><td><sub>18</td><td><sub>PGED2/AN7/RP7/RCV/CN25/RB7</td></tr>
<tr><td><sub>39</td><td><sub>Y</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub></td><td><sub>21</td><td><sub>AN8/RP8/CN26/RB8</td></tr>
<tr><td><sub>40</td><td><sub>Y</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub></td><td><sub>22</td><td><sub>AN9/RP9/CN27/RB9</td></tr>
<tr><td><sub>41</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>23</td><td><sub>TMS/CVREF/AN10/CN28/RB10</td></tr>
<tr><td><sub>42</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>24</td><td><sub>TDO/AN11/CN29/RB11</td></tr>
<tr><td><sub>43</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>27</td><td><sub>TCK/AN12/CTEDG2/CN30/RB12</td></tr>
<tr><td><sub>44</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>28</td><td><sub>TDI/AN13/CTEDG1/CN31/RB13</td></tr>
<tr><td><sub>45</td><td><sub>Y</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub></td><td><sub>29</td><td><sub>AN14/CTPLS/RP14/CN32/RB14</td></tr>
<tr><td><sub>46</td><td><sub>Y</td><td><sub></td><td><sub>Y</td><td><sub>Y</td><td><sub></td><td><sub></td><td><sub></td><td><sub>30</td><td><sub>AN15/RP29/REFO/CN12/RB15</td></tr>
<tr><td><sub>stat LED / boot</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>39</td><td><sub>OSCI/CLKI/CN23/RC12</td></tr>
<tr><td><sub>mclr</td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub></td><td><sub>Vpp</td><td><sub>7</td><td><sub>MCLR</td></tr>
</tbody></table>