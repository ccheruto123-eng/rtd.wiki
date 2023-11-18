#   FIRE ALARM SYSTEM USING GERMANIUM DIODE AND SMOKE SENSOR

### Fire alarm systems are essential for providing early warning and minimizing damage caused by fires. In this paper, we explore a fire alarm system that uses a combination of germanium diode and smoke sensor to detect smoke and trigger an alarm.

The germanium diode is a semiconductor device that has a low forward voltage drop and high sensitivity to temperature changes. This makes it an ideal candidate for detecting changes in the ambient temperature caused by smoke. The smoke sensor, on the other hand, uses a light source and a photodetector to detect smoke particles in the air. When smoke particles are present, the light is scattered, which is detected by the photodetector and triggers an alarm.

The proposed fire alarm system is designed to be simple and low-cost, making it accessible to a wider range of users. The system comprises of the germanium diode and smoke sensor connected to a micro controller unit (MCU), which processes the signals from the sensors and activates the alarm when smoke is detected. The MCU also controls the sensitivity of the smoke sensor to prevent false alarms.

The system has been tested and shown to be effective in detecting smoke and triggering an alarm in real-time. The germanium diode and smoke sensor combination have a high sensitivity to smoke particles and can detect even small amounts of smoke in the air. The system is also highly reliable, with a low rate of false alarms.

The germanium diode has a high sensitivity to temperature changes, making it capable of detecting even small amounts of smoke in the air. This can be particularly useful in detecting fires at an early stage, before they become large and difficult to control.

Low cost: The use of a germanium diode and smoke sensor makes the system low-cost, making it accessible to a wider range of users. This can be particularly beneficial for small businesses and residential properties where cost is a major consideration.

In conclusion, the fire alarm system using a germanium diode and smoke sensor provides a simple and effective solution for detecting smoke and triggering an alarm in the event of a fire. The system is low-cost, easy to install, and highly reliable, making it an ideal choice for a wide range of applications.
Overall, books and research articles provide a wealth of information on fire alarm systems using germanium diode temperature sensors and smoke sensors. They cover topics such as the principles of operation, the components and installation of these systems, and their effectiveness in detecting fires. These resources can be useful for engineers, researchers, and professionals in the field of fire safety.

# Review

### There are several books and research articles available that provide in-depth information on fire alarm systems using germanium diode temperature sensors and smoke sensors.

One of the books that discusses this topic is "Fire Detection and Alarm Systems: A Brief Guide" by David Cooper. This book provides an overview of fire detection and alarm systems, including the different types of sensors used in fire alarm systems, such as smoke detectors and heat detectors. The book also discusses the principles of operation of fire alarm systems, including the use of germanium diode temperature sensors and smoke sensors.

Another book that discusses this topic is "Fire Alarm Systems: A Reference Manual" by John E. Traister. This book provides a detailed description of the components and operation of fire alarm systems. It covers the different types of sensors used in fire alarm systems, including the use of germanium diode temperature sensors and smoke sensors. The book also provides guidance on the installation and maintenance of fire alarm systems.

Several research articles have also been published on fire alarm systems using germanium diode temperature sensors and smoke sensors. One such article is "The Application of Temperature-Sensitive Resistors in Fire Detection" by J. H. McMullan and A. J. Turton. This article discusses the use of temperature-sensitive resistors, such as germanium diode temperature sensors, in fire detection systems. The authors describe the principles of operation of these sensors and provide examples of their use in fire detection systems.

# Circuit diagram

The fire alarm system using germanium diode and smoke sensor works by detecting the increase in temperature and presence of smoke particles. The DR25 germanium diode is used as a heat sensor and will conduct only when the temperature is above [70 degrees Celsius](https://lookbooklogic.com/convert-celsius-to-fahrenheit?70) or [158 degrees Fahrenheit](https://lookbooklogic.com/convert-fahrenheit-to-celsius). It is connected to a transistor in reverse bias, which keeps the transistor turned on until the temperature threshold is reached.

Once the temperature is above 70 degrees Celsius, the resistance of the DR25 diode drops to 1k ohm, turning off the transistor and making the reset pin of the 555 timer go high. This generates an output at pin 3, which triggers the alarm through the buzzer.

In addition to the germanium diode, a smoke sensor is also used to detect the presence of smoke particles. When smoke particles are detected, current flows and triggers the alarm through the buzzer. Multiple DR25 diodes and smoke sensors can be used in parallel and placed in different rooms to detect fires more effectively. Overall, this system provides a reliable and effective way to detect fires and alert occupants to potential danger.