# Light Control System using LM324 Comparator

An automated light-sensing circuit that triggers an output based on ambient light levels. This project uses the **LM324 Low Power Quad Operational Amplifier** configured as a voltage comparator.

##  Project Overview
The system monitors light intensity using an **LDR**. It compares the analog voltage from the sensor against a reference voltage set by a potentiometer. When the light drops below the threshold, the LM324 switches its output to drive an LED.

##  Hardware Components
* **Operational Amplifier:** LM324 (used as a comparator).
* **Sensor:** LDR (Light Dependent Resistor).
* **Resistors:** * $10k\Omega$ fixed resistor (forming a voltage divider with the LDR to provide $V_{in} \approx 2.5V$).
    * Current limiting resistor for the LED.
* **Potentiometer:** To manually adjust the **Reference Voltage ($V_{ref}$)**.
* **Output:** Red/Green LED for visual status.
* **Power Supply:** 5V - 12V DC.

##  Circuit Logic
1.  **Input Signal :** The LDR and $10k\Omega$ resistor create a voltage divider. The voltage at the non-inverting (+) or inverting (-) input changes depending on the light falling on the LDR.
2.  **Threshold Control :** The potentiometer allows precise calibration of the switching point, making the system adaptable to different environment lighting.
3.  **Comparator Action (LM324):** * The LM324 compares $V_{in}$ and $V_{ref}$.
    * If the condition for "Darkness" is met, the output pin goes **HIGH**, lighting up the LED.
    * If the condition for "Light" is met, the output pin goes **LOW**, turning off the LED.

## Connection Diagram
The LM324 is a 14-pin IC. In this project, we utilize one of its four internal operational amplifiers:
* **Pin 7:** Output (connected to LED).
* **Pin 6:** Inverting Input (-).
* **Pin 5:** Non-inverting Input (+).
* **Pin 4:**  (Positive Supply).
* **Pin 11:** Ground.

