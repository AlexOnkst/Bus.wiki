Welcome to the Bus wiki!

This page will give some insight into the design of the bus for the LED dancefloor.

Here is a helpful link of a dancefloor done by some students at Washington University, and the wiring of the different LEDs:

https://ese.wustl.edu/ContentFiles/Research/UndergraduateResearch/CompletedProjects/WebPages/fl10/AndrewWiens/Wiens%20UGR%20Report.pdf

Page 7 in particular details the wiring and how the voltage changes throughout the dancefloor.


Other techniques that can be used include twisted pairs, where different data lines sending bits to the LEDs to decide what lights should be turned on can send data without the negative effects of cross-talk. This is done by sending an equal but opposite data stream through a data line wrapped around the original data line, preventing interference from cross-talk. This is called differential signaling. These data lines can be ethernet cables, since they can send data long distances very quickly, leading to a simple synchronization solution among all the LEDs that can solve any propagation delay issues. 

Shift registers can also be used to send data through the LEDs depending on how we want the LEDs to light up.  