# CS 350 Emerging Systems Architectures and Technologies

**Author:** Scott Wirthlin

**Course:** CS 350, Southern New Hampshire University

**Hardware:** Raspberry Pi 4B running Ubuntu Server, breadboard circuit with LEDs, buttons, a 16x2 LCD, an AHT20 temperature 
sensor (I2C) and a USB-TTL serial cable (UART)

## Portfolio Artifacts

**Final Project: SysTec Smart Thermostat** shows a working thermostat prototype and a production hardware recommendation.
- `Thermostat_ScottWirthlin.py`: the thermostat program
- `Scott_Wirthlin_CS350_Final_Project_State_Diagram.pdf`: the state machine diagram
- `CS 350 7-1 Final Project Thermostat Lab - Scott Wirthlin.docx`: the architecture comparison report

**Milestone Three: Morse Code** shows a state machine that blinks SOS or OK in Morse code with live LCD feedback.
- `Milestone3-ScottWirthlin.py`: the Morse code program
- `Milestone3 State Machine - Scott Wirthlin.pdf`: the state machine diagram

## Reflection

### Summarize the project and what problem it was solving.
The final project asked me to build a low-level prototype of a smart thermostat for SysTec, a company that wanted to enter 
the smart thermostat market. The thermostat reads the room temperature from an AHT20 sensor over I2C, uses three interrupt-driven
buttons to cycle between off, heat and cool and to raise or lower the set point, fades or holds a red or blue LED with PWM to 
show whether it is heating or cooling, shows the time, temperature and set point on a 16x2 LCD and sends its status over UART 
every 30 seconds to simulate reporting to SysTec's servers. I also wrote a report comparing Raspberry Pi, Microchip and NXP Wi-Fi 
architectures and recommending one for the production version. My second artifact, Milestone Three, uses a state machine to blink 
SOS or OK in Morse code on two LEDs, with a button to switch messages and an LCD that shows each letter and symbol as it is sent.

### What did you do particularly well?
I was methodical when the hardware did not behave. When a button stopped registering, I ruled out the wiring by bypassing the button
with a jumper wire and testing the GPIO pin directly, which proved the button itself had failed. When the program could not find 
the sensor, I used `i2cdetect` to confirm the I2C connection before touching the code. I also designed each state machine as a 
draw.io diagram before writing the code, which made the code easier to write and the documentation more complete. On the thermostat
I went past the basic requirements by adding button debouncing, error handling for failed sensor reads and a clean shutdown that 
waits for the display thread and closes the serial port.

### Where could you improve?
I could plan my breadboard layout up front. As components were added each module, the board got crowded, and I had to move both 
LEDs to fit the final buttons. I also spent too long editing code in nano on the Pi before switching to writing it on my laptop 
and copying it over with `scp`; next time I would set up a remote editor from the start. On the code side, my thermostat restarts
the LED fade every 10 seconds when it re-checks the temperature, and it uses a state machine property the library has deprecated. 
Both are small fixes I would make in the next version. Finally, I would test the full demonstration before recording; knowing the 
room temperature first would have saved a lot of video retakes.

### What tools and/or resources are you adding to your support network?
The gpiozero, python-statemachine and Adafruit CircuitPython library documentation, which I relied on for buttons, LEDs, state 
machines, the LCD and the sensor. Linux command line tools for embedded work like `ssh`, `scp`, `i2cdetect` and 
`raspi-config`. draw.io for state diagrams. Manufacturer product pages and data sheets from Raspberry Pi, Microchip and NXP 
for comparing hardware. Also my instructor and classmates, whose discussion posts often pointed me toward a fix.

### What skills from this project will be particularly transferable to other projects and/or course work?
Designing with state machines, because breaking a system into states, events and actions works for almost any event-driven 
program. Working with concurrency, since both projects ran the display in its own thread while the main program handled button 
interrupts. Systematic debugging by isolating one variable at a time, which applies to software and hardware alike. And comparing
technologies against business requirements, which is the same kind of trade-off analysis I use in my engineering consulting work.

### How did you make this project maintainable, readable, and adaptable?
Each file starts with a header and a change history so the next person can see what changed and why. I commented every block I wrote
to explain the purpose, not just the code. The LCD logic is wrapped in its own `ManagedDisplay` class, a `DEBUG` flag turns console 
output on or off without touching the logic, and pin numbers and the default set point are defined in one place. The Morse code 
program uses a dictionary for the alphabet, so any message can be sent by changing one string. The thermostat's serial output is 
a simple comma-delimited line that a server could easily parse, and its sensor error handling and debouncing make it more reliable
outside a lab setting.
