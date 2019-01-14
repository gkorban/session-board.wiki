These instructions are for building a display board that shows a 1-digit session number and a 2-digit match number and is readable at a good distance.  

## Background
I designed and built these session boards for use at the Judo Winter Nationals where 800+ competitors need to be able track the progress of the matches. 

## Assumptions

### Sizing
Digits in this design are 9.5 inches high and 5 inches wide (13 pixels x 6 pixels), which is easily readable at 150 ft, using the red color.  This sizing wasn't based on any science or calculation - just a guess at what would be most appropriate for our use.  If this seems like overkill for your purposes, you can easily tweak the design and code and to make them smaller which would save money on LED's, and allow you to use a smaller (and cheaper) power supply.

### Sizing Power Supply
Each LED uses a maximum of 20mA per color (Red, Green, Blue).  We decided to use only one color at a time, so our power calculations looked like this:
20mA per pixel X 44 pixels per digit X 3 digits per panel X 3 panels per station = 7.92 Amps.