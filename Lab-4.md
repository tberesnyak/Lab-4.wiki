# Lab 4 - The Brain: Microcontrollers
* By: Tom Beresnyak and Pat Faust
* Date: February 17, 2026
# Introduction
The goal of this lab is to get familiar with using microcontrollers. Utilizing the Arduino as the microcontroller and the Arduino IDE software to program it, students will manipulate a LED by turning it on and off as well as controlling its intensity. Students accomplished these goals with the use of a potentiometer, photoresistor, and pulse width modulation.
# Methods
## Instruments
* 330Ω resistor
* Oscilloscope
* Computer running Arduino IDE
* RedBoard
* Photoresistor
* LED
* 10 kΩ potentiometers
* 10 kΩ Resistor
## Test Procedures
### Part 1: Blinking an LED
<img width="750" height="600" alt="image" src="https://github.com/user-attachments/assets/4ef88ea9-7b6e-4aae-8492-eadc475bd1a9" />

Figure 1: Initial circuit with a 330Ω and an LED in series to pin 13 in your RedBoard

Use the blink program to blink the LED. Increase or decrease the delay to change the time between blinks until the LED appears constantly lit.

### Part 2: Controlling an LED with a potentiometer

Next circuit is building upon the circuit in part one by connecting the potentiometer to power (5V and Ground)
with the variable resistance pin connected to A0. Then we use the analog read serial program and the serial monitor tool to view the effects of turning the potentiometer different directions.

### Part 3: Controlling an LED with a photoresistor

This circuit replaces the potentiometer with a photoresistor. Using an if statement and the code from the last part's program, we can make a nightlight with the photoresistor.

### Part 4: 
<img width="750" height="600" alt="image" src="https://github.com/user-attachments/assets/18d296ac-1ade-480d-9f2a-70d03bac58ad" />

Figure 2: Circuit with LED set up to a PWM capable pin

Read the voltage from the potentiometer and map the voltage value,from 0 to 1023, to a value from 0 to
255 using the function map(value, fromLow, fromHigh, toLow, toHigh). Write the mapped
value to the LED pin using the function analogWrite(pin, mappedvalue).
# Results

The original code for the lab was the following.
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}

<img width="280" height="240" alt="Lab 4" src="https://github.com/user-attachments/assets/3ace38d1-3269-4a5d-a506-9ec1fcfabf28" />
These were values given out by the light sensor.
<img width="1284" height="955" alt="Screenshot 2026-02-17 130213" src="https://github.com/user-attachments/assets/f29e9e86-9bb2-4278-a70e-0ab381ae6868" />

This was edited code for part 2.

<img width="982" height="535" alt="Screenshot 2026-02-17 135249" src="https://github.com/user-attachments/assets/57f5a21c-f2e1-4f90-a1b8-9b9de0fa8eb2" />
This was edited code for part 3.

## Discussion:
1. a. The value we found for it to stay consistent was 12 milliseconds.
   b.c. This plays a greater role in videos and movies where a flashing light is used to simulate motion on a screen or projector. Being able to flash at a high enough rate to trick the mind into stable light helps with simulated stable motion.
2. a. An analog signal is a fluid signal that has no smallest unit. It can be any number along its path. A digital signal has a finite digit to every part of it. It can only have so many integers.
   b. Analog signals are something like a sound wave or light. A digital signal is something like a signal to a sprayer head which sets it to on or off. A digital signal can only be in the state of on or off.
   c. The serial monitor refresh rate goes from 0 to 1023.
3. a. It quicking turns off while taking a second to turn off. This is because of how the code is set. The value given by the sensor controls the refresh rate. So when it is block is is a lower number leading to a delay while the code runs.
4. a. A digital wave is shown on the oscilloscope. The peak seen on the oscilloscope is from parasitic capacitance.

## Conclusion:
 This lab highlights the critical relationship between analog inputs and digital control systems. By transitioning from basic binary switching to PWM, we demonstrated how microcontrollers simulate variable output levels, such as LED brightness, through high-speed digital oscillations. Furthermore, identifying the 12ms threshold for the Persistence of Vision confirms that smooth, "analog-like" behavior in modern electronics is often a digital illusion created by timing and frequency. This experiment successfully provided a foundational understanding of how embedded systems bridge the gap between continuous real-world signals and discrete computational logic.

