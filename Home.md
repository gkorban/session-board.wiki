These instructions are for building a display board that shows a 1-digit session number and a 2-digit match number and is readable at a good distance.  

## Disclaimer
I am not an electronics engineer, and before this project didn't have any prior practical experience with addressable LED's or programmable micro-controllers.  So, this project is in no way a professionally designed solution.

I'm a judo student, judo parent, and a volunteer just trying to help out our judo club (and anyone else who can benefit).  I was able to cobble together the design by mining a lot of the great online content on using LEDs and Arduinos.  That said, there are probably important instructions, considerations, warnings, etc. that I missed and did not incorporate into the design.

This design has been used for one tournament so far.  We made 6 assemblies, each with 3 panels (3 sides), that were operating continuously for about 13 or 14 hours on a single day.  That's the extent of real-world testing so far, so it is very possible that there are undetected flaws in the design.  Buyer beware.

## Background
I designed and built these session boards for use at the Judo Winter Nationals where 800+ competitors need to be able track the progress of the matches. 

## Assumptions
### Operation
* The session number and match number both start at one and advance by one per button push (blue and green buttons respectively).
* The match number can be reduced by one per button push (red button).
* Holding a button will continuously advance or reduce the session or match number.
* The maximum value for the session number is 9 and for the match number is 99.  Both the session number and match number will cycle back to one if advanced past their maximum value.
* The session digit is currently configured to be blue, and the match number red.  Both are currently set to operate at about 75% brightness.  The color and brightness of the digits can be configured in the Arduino sketch code, but any changes will have to be re-uploaded to the Arduino.

### Sizing
Digits in this design are 9.5 inches high and 5 inches wide (13 pixels x 6 pixels), which is easily readable at 100 - 150 ft, using the red color.  This sizing wasn't based on any science or calculation - just a guess at what would be most appropriate for our use.  If this seems like overkill for your purposes, you can easily tweak the design and code and to make them smaller which would save money on LED's, and allow you to use a smaller (and cheaper) power supply.

### Sizing the Power Supply
Each LED pixel uses a maximum of 20mA per color (Red, Green, Blue).  So at maximum brightness, a white pixel (red + green + blue) will draw 60mA.  We decided to use only one color at a time, so our power calculations looked like this:

`20mA per pixel X 44 pixels per digit X 3 digits per panel X 3 panels per station = 7.92 Amps.`

We ended up configuring the displays to operate at about 75% power, so we probably could have gotten away with 6A power supply, but didn't make that adjustment until after we bought the power supplies.