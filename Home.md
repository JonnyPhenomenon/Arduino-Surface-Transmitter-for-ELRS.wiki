**Welcome to the Arduino-Surface-Transmitter-for-ELRS wiki!**

The original title for this was "ExpressLRS 2.4ghz surface radio project" because the goal of the project was to simply bring ExpressLRS to the surface radio community.  
_(Surface radios are used for remote control cars, tanks, and boats.  In other words, things that do not fly)_  
It has since changed to more appropriately reflect the current state of the process.  

_How is this different from the official [ExpressLRS Handset repository](https://github.com/ExpressLRS/Handset)?_ 
Initially we will be working toward making an arduino send commands/inputs from a steering wheel and buttons over uart via crsf protocol to an off-the-shelf ExpressLRS module. This is a "get it done" solution. So anyone with an arduino should be able to make one. 

Inspired by kkbin505’s Arduino Transmitter for ELRS project https://github.com/kkbin505/Arduino-Transmitter-for-ELRS  
We will be expanding on some of the work already done by kkbin505, cruwallero, JamesK, r-u-t-r-A, Pawel, the ExpressLRS devs, and probably a lot of others.

Please note: Everything below is subject to change…  

**Overall Intention:**  
* Develop an **easy to implement** solution for RC Car (boats & tanks) enthusiasts to use ELRS for control.
* Why? Because ELRS control links are virtually unstopable, and ELRS rx’s are microscopic.
**Key features:**
* Inexpensive design
* Simple to implement, build, configure
* Arduino IDE compatible code
* With as few individual components as possible
* Without the **need** for any custom PCBs, or even access to a 3d printer

**Additional features:**
* Two distinct versions, Basic/Minimal and Advanced
* 3d printable enclosure(s) 

**Basic/minimal version should include**  
* Trim pots for steering and possibly throttle.  
* No LCD  
* Setup options possible through serial interface in Arduino IDE (without the need to recompile/upload changes)  
* Enclosure design should have JR bay for the off-the-shelf TX module, or space for the module inside.  

**Advanced version should include**  
* LCD to display menu, settings, trims, etc.  
* Jog wheel with button to configure settings on screen.  

**Other considerations:**
* **Must** provide good documentation with **detailed** Instructions for build, outline of theory, code, etc.  
* **Must** include instructions/guide for configuring RX for PWM output.
* Arduino IDE compatible code, keeps it simple for the layman. 
* Be mindful of GPIO limitations, (quantity, compatibility (analog, digital))
* Battery consumption for microcontroller, LCD and TX. How can we keep it low?
* Baby steps! 

**Milestone #1 - Getting started, minimum viable product**  
Start by RE-using parts of a cheap radio, IE the shell, wheel, throttle, and switches.  Take the wires from those and connect them to an arduino or equivalent MCU which is programmed to output commands (using crsf over uart) to an off-the-shelf ELRS TX module.  Use SimpleTX code as a foundation https://github.com/kkbin505/Arduino-Transmitter-for-ELRS  
_Remember, this milestone is just a proof of concept. We should be working on the foundation of the code before we work on the hardware. A simple gimbal and a push button would be enough to test the code.  We should also keep this as an option for people who don’t have access to a 3d printer._

**Milestone #2 - Make it easy and smart**  
Design the code so it is informative, intuitive, familiar*, and easy to re-configure. IE:  
* Setting up inputs
* What inputs you have
* what pins are they connected to
* What is their purpose, what they should do
* Setting limits, Expo? Modes? Links?
* Are they analog? Momentary? Digital? Hall? 
* Use of trim pots should be easy.  
* information and Instructions should be output to arduino serial monitor
* Should be able to send commands to MCU from serial monitor. (can we actually make changes from serial that will remain after reboots?)
* If so, we should be able to calibrate inputs following onscreen prompts in the serial monitor. 
* *If we make the input options configuration behave like it does in the betaflight configurator, then it will be more familiar for users who use that in quads*  

**Milestone #3 - Basic enclosure, knobs and switches, BOM**
* Determine best options for inputs and switches.  (size, shape, type, values)
* Consider pricing and availability for parts.  (can we buy just one, get it somewhat locally, avoid aliexpress, etc)
* Design 3d printable model for enclosure, keeping in mind component selection
* Must have room for MCU (variety of?), plus switches, wiring, battery, and TX module. 
* Must have easy access to USB port on MCU for flashing, configuring/setup, and re-flashing 

**Milestone #4 - Advanced version, LCD support**
* Add support for an LCD display. Touch screen? 
* Pick a good one in a good size and stick with it. (This will make it easier for designing the GUI only once, as well as the enclosure )
* Design 3d model for enclosure
* Design GUI interface, what shows, how to navigate it, how things are adjusted.
* Add a feature to the code that lets us navigate the options using a button, steering and throttle.  I think this is better than using a jog wheel, and doesn't require any additional parts.

**Side Quest #1 - Less parts? All in one**
* Replace the Arduino and Off-the-shelf TX module combo with some MCU which has LoRa Module 2.4 GHz Wireless Transceiver (E28-2g4m27s) onboard. 
* ? Will this allow us to wirelessly configure the TX? (upload elrs updates?)

**Side Quest #2 - External LCD option?**  
* Add a port to the Basic model which lets the user connect an LCD panel to it, outside of the enclosure, which has the same display/gui as the advanced? - that would be neat.
* Design 3d model to enclose just the LCD. 

**Side Quest #3 - Telemetry?**
* Can we get the rx battery voltage sent back to the display? Is that even possible? 
* Rssi or link quality might be nice. 

**GPIO considerations:**
All a surface radio actually needs is Steering and throttle, obviously. That’s just 2 analog inputs.<br>
Of course we would also want an AUX switch for things like lights on/off or Arm in select cases.  
The EP2 and EP1 RX modules can be easily configured for three PWM outputs directly from the output pads.  
https://www.youtube.com/watch?v=JlNLxnsRACE 
https://www.youtube.com/watch?v=c_thrdNynQ0  
Clever soldering can even add two additional outputs, but a few manufacturers are now making products that have PWM outputs. See Happymodel EPW5 5CH and Matek ELRS-R24-P (also five channel)

_Note: An Arduino Nano has 14 gpios. How many on an equivalent stm32 breakout of similar size? Which GPIO’s need to be analog vs digital, high/low?_  

**GPIO's required would be what?**  
1 throttle\*  
1 steering\*  
1 Aux switch on/off.\*  
  \* these are all transmitted to RX  

**More GPIO’s**  
Keep in mind that these inputs may be used to control an output channel on the RX directly, or to modify one of the signals sent to the controller.  It would be a good idea to create a table of possible uses for any type of input. Like the modes tab in betaflight, where you can say “when this aux input is here, do this, or that, etc. 
1 **Menu button**, (momentary switch, for opening the setup menu)  
Trim pots. Assorted. these modify (through software) the message sent to the RX  
_We won’t really need these if we calibrate the inputs appropriately, but they would be nice to have if something like steering alignment changes or whatever._  
1 Trim pot for steering center  
1 trim pot for throttle (center)  
1 trim pot for acceleration strength/ramp up  
1 Trim pot for braking strength?  

**Additional switches:** can we make them easily configurable for any task? IE  
1 switch for modes, on/off low speed/high speed.  _When off, throttle max is reduced by some factor. When on, full limits are available. MCU should warn, or not allow end stop calibration when switch is off._  
1 switch for any other option. _How do we make it easy to configure?_ 

**Probably not necessary:**  
1 A switch for reversing steering - _really not needed if radio is configured by firmware, menu, or serial commands._  
1 Switch for reversing throttle - _same as above_  
  


