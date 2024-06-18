The Sonoff S31 is a [smart switch for sale from Sonoff](https://sonoff.tech/product/smart-plugs/s31-s31lite/). This particular device (and Sonoff more generally) is very hackable. Flashing firmware only requires opening the device and using the generously labeled connection points. [ESPHome](https://esphome.io/) recognizes this as [a device known to work on their platform](https://devices.esphome.io/devices/Sonoff-S31).

## Operation
This is a single relay that operates on home-use-style single phase power. Without any external controls (except a button labeled with a power icon) the operation is a bit different than the flagship [wing-combo](https://github.com/Toolauth/wing-combo) board. 

*Based on the [Cardsystem firmware](https://github.com/makehaven/cardsystem) only:* When set to enable, turning the tool on starts the session and timeouts are the primary way to end the session. (Sure, you can use the lone button to end a session; but we don't want to assume that is the primary way people will turn the tool off. The Sonoff S31 could be hidden away on a power strip somewhere...)

## Initial Programming
There are many instructions online to describe how to flash [ESPHome](https://esphome.io/) onto the Sonoff S31, but we enjoyed [this one](https://youtu.be/6aeUWPLgaqY?si=usOZ1wsHmVrqEl1O). 

We had better luck using the Adafruit [FTDI Friend with Micro USB Port + extras - v3](https://www.adafruit.com/product/284) (but probably any version of the FTDI Friend will work) and Adafruit also hosts a [very helpful learning guide about this programmer](https://learn.adafruit.com/ftdi-friend/overview). Check to make sure that the VCC and logic levels are all set to 3.3 Volts before you try to recreate any of this. That may include messing with the solder-bridges on the FTDI friend.

Once you've made it through the initial programming, you can update the firmware through ESPHome wirelessly. At that point, we de-soldered the temporary pins used for programming, and closed the board back up into its original housing. 


