Welcome to the RePhone_Create_Kit_Source_Code wiki!
This code is derived work from **Wayen Weng**'s one. His was written as an example for MT2520 GSM+BLE board. 
My intention is to use it as a starting lane and push its features forward accomplishing the following 2 goals:
* activate and understand any piece of hardware on the chip, also the ones that I can connect to (using SPI, I2C);
* create one usable phone OS

My head is tickeled by another thought: I could also create one sort of personal passpartout to manage IoT devices at home or on my bike or in my car and at the same time carry on personal profile information to be applied in different environments. Sort of digital ID.

Both goals imply I need to add features both in software and hardware. This is the complete TODO list in casual order (though they mostly are related to the mobile phone project):
1. Display switch off: not on arbitrary scheduled time, instead on interval renewed by use. Also add proximity sensor and light sensor to automatically set backlight power.
2. Vibration device (for silent warnings)
3. Improved Text Message management: join text msgs longer than 144 chars, CRUD, batch operation on group of text msgs.
4. Add MMS (incomining)
5. Add Storage
6. Activate Data connection
7. Bluetooth (already activated): authentication, security layer, use cases (ie: not sure what to make of it just now)
8. Improve Music player: add recording, pause, backward and forward actions
9. Improve contact list: json storage of multimedia data on each contact
10. Add sliding and double touch to uGUI
