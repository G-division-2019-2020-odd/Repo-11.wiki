# Introduction.
### Do you know what is a carving machine??? Basically ,_**Carving**_ is the act of using tools to shape something from a material by a scrapping away portions of that material. The technique can be applied to any  material that is solid enough to hold a form even when pieces have been removed from it, and yet soft enough for portions to be scrapped away with available tools. They are many kinds of carving like Bone carving, Chip carving, Fruit carving, Wood carving, _WAX CARVING_. There is a need for manufacture of a wax carving machine because as we mentioned in abstract section , there are many problems associated to the productions, products manufactured by the machine, and also the battery backup. So, here  information of the manufacture of _wax carving machine_ is been described thoroughly with its designing models, products required for manufacture and the way to manufacture the product.
***


### _**Wax carving**_ is the shaping of wax using tools usually associated with machining: rotary tools, saws, files and burins or gravers. Actual knives can be used and most certainly are, but the hardness of the material is such that they are not the ideal tool, generally. ##
###  Rotary Tools: A rotary tool is a handled power tool with a rotary tip that accepts a variety of attachments for different tasks . Its compact size , versatility ,and speed makes it an appealing alternatively bulky power tools( actuated by an additional power source and mechanism). Sanding drums can be attached for sanding and carving bevels(edge of a structure that is not perpendicular to the faces of the piece). A carbide metal cutting may be used for carving on metal surface, which are used in high speed. But, for wax carving there is no need for tough quality tools, we can use needle files, hand files and rasps that would wear out quickly on metal retain their cutting edges perfectly when kept just for wax carving. A pipe cleaning or scrapping tool can be used for boring holes in wax , as can large reamers used for sheet metal work. Other sources for wax burs are old gears as those found in old alarm clocks .Even gears made of brass are suitable for wax burs .Fortunately clock gears are often mounted on rods ,which means they are ready made for use as in you flex-shaft handpiece. Cruder tools can be used for wax carving. Dremel tools can also used for the process.
![dremel tool](https://github.com/G-division-2019-2020-odd/Repo-11/blob/master/wc%20tool.png)  ![types of tools](https://github.com/G-division-2019-2020-odd/Repo-11/blob/master/wc%20tools.png)
### To carve wax, the proper size and shape of block or tube is chosen, in the preferred hardness, and cut to a rough size, as needed. Then the design is generally drawn or laid out on that, and saws, files or machine tools are used to work the wax into a finished product. The wax is easily taken to a fine finish in the end using a bit of nylon stocking or steel wool. After the wax product is finished, it may be molded or used in the lost wax casting process to create a final cast product.
 ![](https://github.com/G-division-2019-2020-odd/Repo-11/blob/master/eng.png)
# EXISTING SOLUTION TO THE PROBLEM.
### There are many products in the industries that use various wax carving machines with various features. But these machines are not well-conditioned and are not being serviced properly due to which machine loses its durability and finally the production moves into a decremental stage. Also, nowadays, the machines are running without a battery backup which again leads to low production of the materials(needs).

# DIY Projects on wax carving machine.
## wax carving by 4axis CNC router machine.
![](https://github.com/G-division-2019-2020-odd/Repo-11/blob/master/eng2.png)
### [waz carving by 4axis CNC router machine](https://www.youtube.com/watch?reload=9&v=-CpudjJcXkI)

## machinable wax
![](https://github.com/G-division-2019-2020-odd/Repo-11/blob/master/eng3.png)
### [machinable wax](https://www.youtube.com/watch?v=e1tU4tLypBU)

## 5AXISMAKER-SCULPTURE-Milling machinable wax
![](https://github.com/G-division-2019-2020-odd/Repo-11/blob/master/eng.png)
### [5axismaker-sculpture](https://www.youtube.com/watch?v=ZluDCMUvTkM&feature=youtu.be)
|SI No.|Components/Parts used|Mechanism/Working Principle Identified|Links|
|------|---------------------|------------------------------|-----------------------------------------------------------|
|1|Arduino Mega 2560+USB cable| ADK ATmega 2560 microcontroller|[2560](http://www.mantech.co.za/datasheets/products/A000047.pdf)|
|2|IR sensor module|
|3|60 or 30 RPM DC geared motor| electromagnetic induction| -| 
|4|2 Channel relay module| electromagnetic induction| -| 
|5|Potentiometer|
|6|Breadboard 440 pts|
|7|Wire stripper|
|8|Single stranded wire pocket|
|9|LED assorted color|
|10|Toy servo SG90|
|11|Stepper motor 28BYJ48 5 volts|
|12|Stepper motor driver module ULN2003|
|13|Jumper wire Male to Female and Female to Female|
|14|12 volt 2 Amp Adapter|
|15|7805 IC |
|16|Resistor box|

## Arduino Mega 2560+ USB cable
### The Arduino MEGA 2560 is designed for projects that require more I/O llines, more sketch memory and more RAM. With 54 digital I/O pins, 16 analog inputs and a larger space for your sketch it is the recommended board for 3D printers and robotics projects. This gives your projects plenty of room and opportunities maintaining the simplicity and effectiveness of the Arduino platform. This document explains how to connect your Mega2560 board to the computer and upload your first sketch.
### Connect your Mega2560 board with an A B USB cable; sometimes this cable is called a USB printer cable

![Mega 2560](https://github.com/G-division-2019-2020-odd/Repo-11/blob/master/A000067_iso_both.jpg)
### The USB connection with the PC is necessary to program the board and not just to power it up. The Mega2560 automatically draw power from either the USB or an external power supply. Connect the board to your computer using the USB cable. The green power LED (labelled PWR) should go on.

## IR sensor module.
### Features:
### * 5VDC Operating voltage

### * I/O pins are 5V and 3.3V compliant

### * Range: Up to 20cm

### * Adjustable Sensing range

### * Built-in Ambient Light Sensor

### * 20mA supply current

### * Mounting hole

### The IR sensor module consists mainly of the IR Transmitter and Receiver, Opamp, Variable Resistor (Trimmer pot), output LED in brief.

## IR LED Transmitter

### IR LED emits light, in the range of Infrared frequency. IR light is invisible to us as its wavelength (700nm – 1mm) is much higher than the visible light range. IR LEDs have light emitting angle of approx. 20-60 degree and range of approx. few centimeters to several feets, it depends upon the type of IR transmitter and the manufacturer. Some transmitters have the range in kilometers. IR LED white or transparent in colour, so it can give out amount of maximum light.

## Photodiode Receiver

### Photodiode acts as the IR receiver as its conducts when light falls on it. Photodiode is a semiconductor which has a P-N junction, operated in Reverse Bias, means it start conducting the current in reverse direction when Light falls on it, and the amount of current flow is proportional to the amount of Light. This property makes it useful for IR detection. Photodiode looks like a LED, with a black colour coating on its outer side, Black colour absorbs the highest amount of light.

## LM358 Opamp

### LM358 is an Operational Amplifier (Op-Amp) is used as voltage comparator in the IR sensor. the comparator will compare the threshold voltage set using the preset (pin2) and the photodiode’s series resistor  voltage (pin3).

### Photodiode’s series resistor voltage drop > Threshold voltage = Opamp output is High

### Photodiode’s series resistor voltage drop < Threshold voltage = Opamp output is Low

### When Opamp's output is high the LED at the Opamp output terminal turns ON (Indicating the detection of Object).

## Variable Resistor

### The variable resistor used here is a preset. It is used to calibrate the distance range  at which object should be detected.

## Applications.
### * obstacle detection
### * industrial safety devices
### * wheel encoder

## DC geared motor.
### A Direct Current (DC) motor is a rotating electrical device that converts direct current, of electrical energy, into mechanical energy. An Inductor (coil) inside the DC motor produces a magnetic field that creates rotary motion as DC voltage is applied to its terminal. Inside the motor is an iron shaft, wrapped in a coil of wire. This shaft contains two fixed, North and South, magnets on both sides which causes both a repulsive and attractive force, in turn, producing torque. ISL Products designs and manufactures both brushed DC motors and brushless DC motors.  We tailor our DC motors size and performance to meet your desired specs. 
![DC Motor](https://github.com/G-division-2019-2020-odd/Repo-11/blob/master/Fig-1-2-768x344.png)

## Potentiometer.
### A potentiometer is a three-terminal resistor with a sliding or rotating contact that forms an adjustable voltage divider.[1] If only two terminals are used, one end and the wiper, it acts as a variable resistor or rheostat.

### The measuring instrument called a potentiometer is essentially a voltage divider used for measuring electric potential (voltage); the component is an implementation of the same principle, hence its name.

### Potentiometers are commonly used to control electrical devices such as volume controls on audio equipment. Potentiometers operated by a mechanism can be used as position transducers, for example, in a joystick. Potentiometers are rarely used to directly control significant power (more than a watt), since the power dissipated in the potentiometer would be comparable to the power in the controlled load.
![pot](https://github.com/G-division-2019-2020-odd/Repo-11/blob/master/220px-Electronic-Component-Potentiometer.jpg)






 