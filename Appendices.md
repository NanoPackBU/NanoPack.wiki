# Appendix A -  Specifications
| Metric                                  | Value | Unit                       |
| --------------------------------------- | ----- | -------------------------- |
| Time to pack full traveler              | TBD   | minutes                    |
| Number of Chips Placed in 8 hrs         | TBD   | chips                      |
| X-axis max machine speed                | 12240 | mm/min                     |
| Y-axis max machine speed                | 12240 | mm/min                     |
| Z-axis max machine speed                | 800   | mm/min                     |
| Power draw (motors off)                 | 1.807 | Watts                      |
| Power draw (motors on, max)             | 65.633| Watts                      |
| Accuracy of Number Based Error Checking | 96    | Percent Correct Prediction |

*Note some of these metrics have been left TBD as we have yet to achieve that functionality at this point in the design process.  This will be updated for the final version of this document*

### Power Calculations:
* Power Supply Efficiency at 12V: 85%
* Current draw (motors off) : 0.128A
* Max current draw (motors on) : 4.649A


# Appendix B – Team Information
__Devin Bidstrup (Computer and Electrical Engineer)__: Worked primarily on the configuration and communication with the motor controller board, the wiring of the machine, and the python-based control loop.

__George Kent-Scheller (Computer Engineer)__:  Worked primarily on the computer vision algorithms to find the containers, the python control loop, the chip isolation contouring, and the final enclosure.

__Justin Melville (Computer Engineer)__:  Worked on the computer vision algorithms to isolate a chip image and then recognize the individual numbers using a Convolutional Neural Net. Additionally designed the GUI and the communication pipe between the GUI and python control loop.

__Joseph Walsh (Mechanical Engineer)__:  Worked on the mechanical aspects of the design, namely, the actuator, traveler and clamshell constraints, and the enclosure.

__Paul Stephen Hutchinson Maltaghati (Electrical Engineer)__:  Worked on the wiring and the computer vision algorithm to isolate individual numbers on the chip images.

# Appendix C – Photographs
[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/full_1.jpg]]

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/full_2.jpg]]

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/full_3.jpg]]

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/enclosure.jpg]]