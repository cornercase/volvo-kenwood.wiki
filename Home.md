Welcome to the volvo-kenwood wiki!



Temporary links
Purchased integration systems - http://forums.swedespeed.com/showthread.php?55892
CanBus Extender - http://www.vivaperformance.com/canbus-function-extender-kit-cfe/
Canbus hacking - http://hackingvolvo.blogspot.com/2012/11/our-mysterious-friend-can-bus.html
Another CANBUS thing - http://www.ampire.de/Multimedia-Solutions/CAS-SHOP/CX-Series/CAN-bus-interface-box-for-numerious-functions.htm?shop=ampire_en&SessionId=&a=article&ProdNr=CX-401&t=2897&c=4091&p=4091



Keeping protocol open from canbus hacking link above

More googling. Facing the reality: There are a lot of people accessing their cars via Bluetooth OBD dongle and cell phone app (such as Torque), but the amount of serious hackers involved in snooping around proprietary Volvo protocols is incredibly low. However, there are few guys out there who are doing something similar.  I managed to find this conversation, containing advises to send a certain "keep-alive" message every 5 seconds to K-line (pin 7 on OBD-connector) to keep CAN bus interface open. Content is "84 40 13 b2 f0 03 7c", serial settings: 10800 baud, 8N1 and voltage range 0-12V (0V=0b, 12V=1b).

More obstacles.. This wasn't going to work with normal ELM327. However, another member advised to use RTI or AEM connectors, of which the latter at least is accessible in the trunk, rear right corner. According to the electronic diagram, AEM connector pinout is: 1=GND (BLACK), 2=12V (RED), 3=CAN lo-signal (GREEN), 4=CAN hi-signal (WHITE).

Connected the oscilloscope...

and success! 29bit communication @ 125kbit/second. Remind you, this is the low-speed network, but for now, I don't need to access the high-speed can bus connected to engine room modules. Hooked up ELM again to laptop and voila! CAN bus interface is open and messages are firing away at 200-300/sec. 

Kenwood codes from http://custombaggerforum.com/forum/showthread.php?551-Road-Glide-Hacks&p=7085&viewfull=1#post7085
`
> //////////////////////////////////////////////////////////////////////////////
> //
> //  Harley Davidson Handlebar Control Interface
> // 
> //  Written by: Len Shelton
> //  License: Attribution-ShareAlike 2.0
> //  http://creativecommons.org/licenses/by-sa/2.0/legalcode
> //
> //////////////////////////////////////////////////////////////////////////////

> #define outputPin 13
> #define in1 2 // left common
> #define in2 3 // +
> #define in3 4 // audio
> #define in4 5 // -
> #define in5 6 // dn
> #define in6 7 // sel
> #define in7 8 // right common



> unsigned int VOL_UP[49]  = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,0,0,1,0,0,1,0,0,0,0,1,0,1,0,0,1,0,0,1,0,1,0,1,0};
> unsigned int VOL_DN[49]  = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,1,0,0,1,0,0,1,0,0,0,0,0,1,0,0,1,0,0,1,0,1,0,1,0};
> unsigned int MUTE[49]    = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,0,1,0,1,0,0,1,0,0,0,0,1,0,0,0,1,0,0,1,0,1,0,1,0};
> unsigned int SOURCE[49]  = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,1,0,1,0,0,0,1,0,0,0,0,0,0,1,0,1,0,0,1,0,1,0,1,0};
> unsigned int SEEK_UP[49] = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,0,1,0,1,0,1,0,0,0,0,0,1,0,0,0,0,1,0,1,0,1,0,1,0};
> unsigned int TRK_UP[49]  = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,1,0,1,0,0,1,0,0,0,0,0,0,0,1,0,0,1,0,1,0,1,0,1,0};
> unsigned int TRK_DN[49]  = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,0,1,0,0,1,0,0,0,0,0,1,0,0,1,0,0,1,0,1,0,1,0,1,0};
> unsigned int DISC_UP[49] = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,1,0,0,1,0,1,0,0,0,0,0,0,1,0,0,0,1,0,1,0,1,0,1,0};
> unsigned int DISC_DN[49] = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,0,0,1,0,1,0,0,0,0,0,1,0,1,0,0,0,1,0,1,0,1,0,1,0};
> unsigned int ANSWER[49]  = {0,1,0,0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,0,0,0,0,1,0,0,0,1,0,0,0,1,0,0,0,1,0,1,0,0,1,0,1,0,0,1,0,1,0,0};
`