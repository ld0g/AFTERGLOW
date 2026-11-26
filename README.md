# AFTERGLOW
Open source Arduino based 4-zone automotive addressable LED underglow controller

AFTERGLOW takes inspiration from the underglow culture of the early 2000s and implements the same idea with modern hardware.
Originally developed for a Subaru Legacy BR9, AFTERGLOW replaces a conventional underglow controller (gross cheap remote) with the factory SI-DRIVE switch.  
Underglow is making a comeback. Don't deny it.  

Project status: 
AFTERGLOW v1.0 - operational   
successfully installed and commissioned on the original development vehicle, a jdm subaru BR9 affectionately known as Big Suze. 

AFTERGLOW 2.0 - in development  
2.0 will focus on vehicle integration, intelligent power management and slicker hardware.  

Ideas for 2.0:  
-indicator integration: amber sweep on the corners triggered by indicator signal  
-timed shutdown sequence  
-split hardware architecture - control system inside, power distribution under bonnet  
-proximity/welcome: tap into the welcome light function to trigger lights, revert to stealth when doors closed
-status indicator: an rgb in the cabin which changes colour based on mode  
-KIRAMEKI integration: TBC ;)  
-music reactivity?  

Hardware:
-Arduino Nano Every
-Waterproof enclosure
-12V to 5V buck converter  
-modular design with replaceable LED strips  

Features:  
-Separate 12 V and 5 V buses for LED power and Arduino power respectively  
-OEM Subaru SI-DRIVE switch controls  
-4 independent WS2815 LED strips  
-short/long press behaviour  
-configurable colours and brightness  
-temporary animation overrides  

Lighting Modes:  
STEALTH - All lights off. Default mode.  
HELLO - A short rainbow greeting. Temporarily overrides all other modes.  
NORMAL - Static colour  
KAWAII - Static colour with blue bands slowly travelling front to rear  
CHAOS - A sequence of animated effects including strobes, perimeter chase. use with caution.  
BLACKOUT - Software lockout that disables all lighting effects until purposely disengaged with a 5-second PUSH input  


Building and Uploading:  
-Open the .ino file in Arduino IDE and configure your LED counts, data pins and input method  
-Upload to your weapon of choice  
-IMPORTANT: The LED strips require their own suitable 12V supply. Do not attempt to power them directly from the Arduino. 


Safety and intended use:  
AFTERGLOW is an experimental project intended for stationary use only at shows and meets.   
Automotive electronics might not shock you, but the high current presents a significant fire risk (i know). ALWAYS use appropriate fuses and wire gauges.  


About the project:  
What began as 'it would be fun to put pink lights under my new Subaru' quickly snowballed.   
As the weeks went on, I had the idea to make use of the redundant OEM switch taking up unnecessary space in my centre console. Then came short and long press inputs to stretch the functionality of the switch.   
More inputs need more modes, which were filled with CHAOS, BLACKOUT and KAWAII.  
1.0 was developed on a printer paper box with lights and a breadboard stuck to it. Many fun evenings were had playing about seeing how the effects work in the real world. Timings were tuned and fadeouts implemented to reduce  jankiness.  
 
AFTERGLOW exists to celebrate individuality, car culture and open source engineering.  

It doesn't matter what you drive, what colour you choose or how you decide to implement it. Make it yours <3  

If you are installing AFTERGLOW, I would love to see the results. Please share your platforms, input choices, vehicles, builds and questionable engineering decisions. I will happily send you some AFTERGLOW stickers & decals ^^

Bill of Materials available here: https://docs.google.com/spreadsheets/d/e/2PACX-1vTIaVkaSId0hrcENt84Ni62hVzubEOdKIwOe27fYgGHZ9x7C3Fn4X1Z6HvcRz9bwQK1ABo7URfjNRKh/pubhtml?gid=0&single=true
