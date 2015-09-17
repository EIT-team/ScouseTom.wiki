# Arduino Shield

Components needing hand soldering are:
* 3 **MALE** DSUB 9 Plugs for Current Source/Triggers/Switchboard - Farnell part number: 1084697
* Mini Din 8 Socket for Phase Marker connection - Farnell 243-1942
* All the Headers - 0.1'' or 2.54 Molex Vertical Breakaway - I bought loads of long strips and cut them to size - Farnell 165-4535
* DC-DC converter - IK0512SA Farnell 1859047
* Stimulator Out - Right angled 2way molex kk type farnell 1756797

### Kludges
Position of CS Dsub is above DC Socket on the Arduino Due, but there isnt enough room depending upon which Arduino Due you are using (different manufacturers use different parts). So I have had to trim the wires from the dsub after I soldered them, and file down the DC plug, to make the board sit flush


### Trigger Cable for Biosemi
Output from board is 9 pin suitable for actichamp, but Biosemi is 37 pin. I made an adaptor cable by cutting a serial cable off at one end, and soldering the wires to a solder back 37 pin connector (like Farnell No 1084675) and putting into a housing. The page [here](http://pinouts.ru/SerialPortsCables/Nullmodem9to9_pinout.shtml#) was useful in checking the colours of the wires inside the cable. Pins 1 - 8 Connect to 1-8 of the 37 Dsub, but pin 9 (GND) connects to pin 37.

# SwitchBoard

