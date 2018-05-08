
Dear supporters!

Thanks a lot for testing the freeAtHome binding. To get a proper overview which devices are not properly supported (yet) please enter your testing results in the table below. 
If you are not listed please add your name.

Possible values:
* OK: Working as expected (no feedback from freeAtHome supported right now)
* NOK: Please add an issue and provide the name of the thing that is not working. The deviceID is encoded within the thing name.
* na: not applicable as can not be tested
* test: can be tested once implemented 

Thanks a lot for your support.
Best

DeviceId     | Description         | thing type       |channel           |            |  ruebox |lucurus |lassem |? | xlrx |The Spirit|Salve87|
------------ | -------------       | ---              |---               | ---        | ---     | -| -| -| -| -|
B001 | Jalousieaktor 4-fach, REG   | raffstore        | Shutter stepwise |            | OK      |NOK Up:Down works, but STOP doesn't, maybe because I have a roller shutter, not window blind|  |  | na |  |
|    |                             |                  | Shutter complete |            | OK      |OK|  |  | na |  |
1013 | [Jalousieaktor 1-fach, REG](http://www.busch-jaeger-catalogue.com/artikel.php?bereich=1013622&programm=1013638&gruppe=1013639&produkt=1013640)   | raffstore        | Shutter stepwise |            | na      |na|  |  | does not work, will investigate |  stop button does not work|     
|    |                             |                  | Shutter complete |            | OK      |OK|  |  | stopped working with alpha-3, will investigate |  OK (stop button stops movement; if not moving, stop button starts movement down|
1015 | [Jalousieaktor 2/1-fach, REG](http://www.busch-jaeger-catalogue.com/artikel.php?bereich=1013622&programm=1013638&gruppe=1013657&produkt=1013658)   | raffstore        | Shutter stepwise |            |       ||  |  |  |  |     
|    |                             |                  | Shutter complete |            |  |  |  |  | see issue #37 |  |
9013 | Jalousieaktor 1-fach, REG   | raffstore        | Shutter stepwise |            |         |  |  |  |  |  |
|    |                             |                  | Shutter complete |            | OK      |OK|OK|  |  |  |     
9015 | Jalousieaktor 2-fach, REG   | raffstore        | Shutter stepwise |            |         |  |How is it supposed to work? Seems to behave as `complete`  |  |  |   |    
|    |                             |                  | Shutter complete |            | na      |na|OK|  |  | | 
4001 | Jalousiegruppe              | raffstore        | Shutter stepwise |            | OK      |NOK Up:Down works, but STOP doesn't, maybe because I have a roller shutter, not window blind|  |  | OK |  |  
|    |                             |                  | Shutter complete |            | OK      |OK|  |  |  | |
1014 | Hue Schaltaktor             | switch           | Switch           |            | na      |na|  |  |  | |     
B002 | Schaltaktor 4-fach,16A, REG | switch           | Switch           |            | na      |na|OK|  |  | |      
B008 | Schaltaktor 8-fach,16A, REG | switch           | Switch           |            |      |OK|  |  |  |  |         
900C | Schaltaktor 1-fach          | switch           | Switch           |            | na      |na|OK |  |  |  |     
9010 | Schaltaktor 2-fach          | switch           | Switch           |            | na      |na|OK|  |  |    |    
900A | Motion with switch 1-fach   | switch           | Switch           |            | na      | | |  |  |  |     
4000 | Schaltgruppe                | switch           | Switch           |            | na      |OK|  |  | OK |  |      
1004 | Raumtemperaturregler        | thermostat       | Target temp      |            | na      |OK, but when you type in 19,5 it is correctly transmitted but OpenHAB shows 20 instead of 19,5|  |  |  |   | 
|    |                             |                  | Switch on/off    |            | na      |OK|  |  |  |  |  
|    |                             |                  | Switch eco       |            | na      |OK|  |  |  |  | 
9004 | Raumtemperaturregler        | thermostat       | Target temp      |            | na      |na|OK|  |  |  |  
|    |                             |                  | Switch on/off    |            | na      |na|OK|  |  |  | 
|    |                             |                  | Switch eco       |            | na      |na|OK|  |  |  | 
4800 | Szene                       | scene            | Switch on/off    |            | OK      |OK|OK|  | OK |  |     
101C | Dimmer 4x                   | dimmer           | Activate         |            | na      |OK|  |  |  |  |  
|    |                             |                  | Fading           |            | na      |OK|  |  |  |  |  
|    |                             |                  | Dimmer value     |            | na      |OK|  |  |  |  |  
1021 | Dimmer 4x                   | dimmer           | Activate         |            | na      |na|  |  |  |  |  
|    |                             |                  | Fading           |            | na      |na|  |  |  |  |  
|    |                             |                  | Dimmer value     |            | na      |na|  |  |  |  |  
901C | Dimmer 4x                   | dimmer           | Activate         |            | na      |na|OK|  |  |  |  
|    |                             |                  | Fading           |            | na      |na|OK|  |  |  |  
|    |                             |                  | Dimmer value     |            | na      |na|OK|  |  |  |  
9017 | Dimmer 1x                   | dimmer           | Activate         |            | na      |na|  |  |  |  |  
|    |                             |                  | Fading           |            | na      |na|  |  |  |  |  
|    |                             |                  | Dimmer value     |            | na      |na|  |  |  |  |  
9019 | Dimmer 2/1                  | dimmer           | Activate         |            | na      |na|OK|  |  |  |  
|    |                             |                  | Fading           |            | na      |na|  |  |  |  |  
|    |                             |                  | Dimmer value     |            | na      |na|  |  |  |  |  
10C0 | Hue dimmer                  | dimmer           | Activate         |            | na      |na|  |  |  |  |  
|    |                             |                  | Fading           |            | na      |na|  |  |  |  |  
|    |                             |                  | Dimmer value     |            | na      |na|  |  |  |  |
4A00 | Zeitprogrammaktor           | _dummy item_     |                  |            |         |test|  |  |  |  |
1012 |SysAP Kommunikationsinterface| _dummy item_     |Just added for completeness |            |         |test|  |  | test ||
FFFF | SysAP.                      | _dummy item_     | Just added for completeness |            |         |test|  |  | test ||
4A01 | Benachrichtigungsaktor      | _dummy item_     |                  |            |         |test|  |  |  ||
100A | Bewegungsmelder/Schaltaktor 1-fach| switch (?) _dummy item_|                  |            |         |test|  |  | | |
1038 | free@homeTouch 7            | [Touchpad](https://www.busch-jaeger.de/produkte/systeme/busch-free-at-home/busch-freehomepanel/) _dummy item_ |                  |            |         |test|  |  | test ||
B004 | Fußboden_Heizungsaktor 12-fach, REG | underfloor-heating _dummy item_ |                  |            |         |test|  |  |  ||
100C | Sensor/ Schaltaktor 1/1-fach_Sensor/ Schaltaktor 1/1-fach | _dummy item_     |                  |            |         |test|  |  | test ||
1010 | Sensor/ Schaltaktor 2/2-fach_Sensor/ Schaltaktor 2/2-fach | _dummy item_     |                  |            |         |test|  |  |  ||
4A00 | Zeitprogrammaktor           | _dummy item_     |                  |            |         |test|  |  |  ||
9008 | Motion sensor           | ?     |                  |            |         | |test|Do we need it?  |  ||
900A | Motion sensor, Schaltaktor | ?     |                  |            |         | |test|Do we need it?  |  ||
101D | Wetterstation |_dummy item_   |                  |            |         | ||  |  ||Test|