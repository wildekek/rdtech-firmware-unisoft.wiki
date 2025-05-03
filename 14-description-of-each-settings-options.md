# Description of Each Setting’s Options


18
14. Description of Each Setting’s Options
-∆V/∆t Lockout
➥Battery Charger
Settable Range:
01m - 60m.
Sets the delay before activating the function "CutOff -ΔV/Δt".
Note: This setting is only applicable using the (Green) Battery Charging Binding post.
0∆V/∆t Timeout
➥Battery Charger
OFF
NOT detecting 0ΔV/Δt.
Settable Range:
00m - 60m.
IF Set,
Timeout for 0ΔV/Δt (if there is no voltage growth during the specified time.) See the
function "CutOff -ΔV/Δt".
Note: This setting is only applicable using the (Green) Battery Charging Binding post.
7SegInact.Elem
➥Appearance
ON
Disables highlighting of inactive elements in 7-Seg font, when chosen.
OFF
No effect
Address
➥Communication
Settable Range:
001 - 255
Used to uniquely identify unit when multiple devices connected
AutoPowerOff
➥Power Settings
Settable Range:
Never / 00h01m - 59h59m
Automatically Power off after specified time IF RD60xx unit is in idle mode.
Idle mode = output off, no user interaction, no communication.
Any user input or external communication will reset the timer.



![Figure](images/14-018-01-eaa60715.png)



![Figure](images/14-018-02-f7c2902f.png)



![Figure](images/14-018-03-6448956d.png)


19
AutoPwrOffBeep
➥Buzzer
If AutoPowerOff Enabled:
ON
Buzzer will sound when AutoPowerOff is activated (timer reaches 0).
OFF
Buzzer will NOT sound when AutoPowerOff activated.
AutoSelectMEMn
➥Battery Charger
0 - 9
Automatically sets the specified memory cell when connecting the battery,
and restores the previous settings when the battery is disconnected
(if nothing was changed).
OFF
No effect.
AutoSetLayout
➥Battery Charger
0 - 4
Will automatically switch to the selected layout when a battery is detected.
When the battery is disconnected, it will return to the previous Layout
(unless you switched manually).
OFF
No effect.
Backlight
➥Display
Settable Range:
0 - 5
Screen Brightness Selection. Higher setting is brighter.
Boot Logo
➥Display
ON
Display Logo/Splash screen on Boot-up.
OFF
Enter the main page directly.
Instructions for How to Change the Boot Logo Image.
Boot Keylock
➥Power Settings
ON
Activates keypad LOCK at startup.
OFF
no keypad LOCK at startup.



![Figure](images/14-019-01-eaa60715.png)



![Figure](images/14-019-02-f7c2902f.png)



![Figure](images/14-019-03-6448956d.png)


20
Boot MemCell
➥Power Settings
Settable Range:
M0 - M9
Activates specified memory cell (Memory Location) at startup.
Note: Cell "M0" - holds the last entered values
Boot Output
➥Power Settings
Disable
Output will remain OFF until the “ON/OFF” button is pushed.
Enable
Turn on the output automatically upon Boot-up.
LastState
Return to the ON/OFF state from the last RD600x shut-off.
This option is for the RD60xx’s output when the “Power” button is pressed (Boot-up).
For behavior when the RD60xx unit first receives power from the Primary Power
Supply, use the ‘Power State’ setting.
CC Buzzer
➥Buzzer
ON
Buzzer sounds continuously (for 30 seconds) when in Constant Current (CC) mode.
OFF
Buzzer does NOT sound when in CC mode.
This option does NOT affect the operation of the ‘CV->CC Beep’ option.
CC Buzzer
{CS menu}
Same as ‘CC Buzzer’, above, except:
Operation returns to ‘CC Buzzer’ value on next Power-On.
CC Delay Off
➥Power Settings
On
disable delay of CC right after Output Enable.
Off
no change.



![Figure](images/14-020-01-f7c2902f.png)



![Figure](images/14-020-02-6448956d.png)


21
Charge Buzzer
➥Battery Charger
ON
Buzzer sounds once when a Battery Charging cycle completes.
OFF
Buzzer does NOT sound when a Battery Charging cycle completes.
Confirmation
➥Memory
When recalling settings from a Memory Location
ON
Pop-up confirmation window - before changing settings
OFF
Settings Modified Immediately - without confirmation.
Comm Buzzer
➥Communication
ON
Buzzer sounds once when the software writes new parameter(s) .
OFF
Buzzer does NOT sound when Parameter(s) changed.
Current
➥Units
This affects the display on the current in the main screens (not on the graph screen)
A
Current will always be displayed in A
mA
If the current is less than 1A, then it will be displayed in mA.
Note: If the current is less than 990mA (plus some delay), then the screen switches to
display in mA, if the current >= 1A, then it switches to display in A.
CutOff -∆V/∆t
➥Battery Charger
OFF
NOT monitoring for voltage drop during charging.
Value Set in mV steps.
IF Set,
●
If, [-∆V/∆t Lockout] (5 minutes by default) after the output is turned on, the voltage drops
by more than the specified value, the output will be disabled with the "-∆V/∆t" status.
●
If no voltage rise is detected within [0∆V/∆t Timeout] (15 minutes by default), the output
will be turned off with the "0∆V/∆t" status.
Notes:
-
This setting is only applicable using the (Green) Battery Charging Binding post.
-
To be used for Ni based chemistries (NiMh/NiCd).
-
Experimental use only, may not work correctly due to the low ADC resolution.



![Figure](images/14-021-01-eaa60715.png)



![Figure](images/14-021-02-f7c2902f.png)



![Figure](images/14-021-03-6448956d.png)


22
-
Algorithm taken from this project.
-
For an explanation of the process, see -∆V/∆t
CutOff cap.
➥Battery Charger
OFF
NOT monitoring for total capacity charged while battery charging.
Value Set in 0.001Ah steps.
IF Set,
Battery charging cycle will halt once the set value is achieved.
Note:
This setting is only applicable using the (Green) Battery Charging Binding post.
CutOff current
➥Battery Charger
Value Set in 10mA steps.
Charging current where the RD60xx unit will consider the battery ‘Full’. (Charging cycle will halt.)
Note:
This setting is only applicable using the (Green) Battery Charging Binding post.
CutOff Temp.
➥Battery Charger
OFF
NOT monitoring external probe for Over Temperature while battery charging.
Value Set in 1°steps
IF Set AND the temperature reaches, or exceeds, the set value:
●
The output will immediately turn OFF.
●
The “ON/OFF” button will turn off it’s illumination,
○
or react per the setting of ‘External LED’.
●
Charge Status, on the display, will be set to "CHARGE: T°-OFF", indicating that
the charging cycle was halted due to temperature.
Notes:
-
Disabled by setting to 0.
-
This setting is only applicable using the (Green) Battery Charging Binding post.
-
Should be set to a higher value than the ambient temperature for proper operation.
-
‘CutOff Temp’ setting is similar to the ‘OTP (EXT)’ setting, in that both serve the same
purpose of setting an upper temperature limit.



![Figure](images/14-022-01-eaa60715.png)


23
-
However, ‘OTP (EXT)’ is a global feature,not limited to battery charging. final
safety measure, not specifically for battery charging.
IF ‘CutOff Temp’ AND ‘OTP (EXT)’ are Enabled:
The value of ‘OTP (EXT)’ should be higher than the ‘CutOff Temp’ to
ensure proper operation.
CutOff time
➥Battery Charger
OFF
NOT monitoring total time of charge while battery charging.
Settable Range:
00h 01m - 99h 59m.
IF Set,
Battery charging cycle will halt once the set time is achieved.
Note: This setting is only applicable using the (Green) Battery Charging Binding post.
Custom Colors
➥Colors
`
ON
Custom Colors are used, where set in the ‘Colors Group’ menu options.
OFF
Default Colors are used.
For information on how to set up the Custom Colors see:
‘Colors Group’ Detailed Explanation.
CV—>CC Beep
➥Buzzer
ON
Buzzer sounds once when switching from CV to CC mode.
OFF
Buzzer does NOT sound when switching between modes.
Date
➥Date and Time
Rotate the ‘Encoder’ knob to the desired value.
Use “◄” or “►” to switch selected fields.
Date Format



![Figure](images/14-023-01-eaa60715.png)



![Figure](images/14-023-02-f7c2902f.png)



![Figure](images/14-023-03-6448956d.png)


24
➥Date and Time
Selectable Options: YYYY-MM-DD /
DD-MM-YYYY



![Figure](images/14-024-01-f7c2902f.png)


25
Digits Style
➥Appearance
Change the appearance of digits on screen.
Four options are available:
Digits Style: 32�60
1
Digits Style: 24�48
Digits Style: 7-Seg v1
Digits Style: 7-Seg v2
1 The 32x64 font has been replaced by 32x60 in the latest firmware, but is still shown in some pictures in this
document.



![Figure](images/14-025-01-6448956d.png)



![Figure](images/14-025-02-c66a8a47.png)



![Figure](images/14-025-03-638069c4.png)



![Figure](images/14-025-04-f74b0a4d.png)



![Figure](images/14-025-05-10513e1e.png)


26
External LED
➥Power Settings
IF External LED Modification is installed …
OFF
External LED not used.
OxP
Red in case of OxP (Protection).
CC
Red in CC mode.
CC + OxP
CV - Green, CC - Yellow, OxP (Protection) - Red.
CV-G/CC-R
CV - Green; CC - Red.
CV-R/CC-G
CV - Red; CC - Green.
VG/CR/OxP
CV - Green; CC - Red; OxP (Protection) - Blinking Red.
VR/CG/OxP
CV - Red; CC - Green; OxP (Protection) - Blinking Red.
VG/CY/OxP
CV - Green; CC - Yellow; OxP (Protection) - Blinking Red.
IF the External LED Modification has NOT been made…
This value has NO effect.
Good practice - Set to OFF
Hint
➥Memory
OFF
Memory Hint will not be displayed.
Value Time, in seconds, that the Memory Hint will be displayed.
When enabled,
Pressing a memory location number (“M1” - “M9”) will display the values stored at
that location for the time set.
Pressing the same button again (double press) will apply the settings.
I-Off Lockout
➥Battery Charger
OFF
NOT monitoring Cutoff Current.
Settable Range:
00m - 60m.
IF Set,
Sets the delay before activating the "Cutoff Current" function.
Note: This setting is only applicable using the (Green) Battery Charging Binding post.



![Figure](images/14-026-01-eaa60715.png)



![Figure](images/14-026-02-f7c2902f.png)



![Figure](images/14-026-03-6448956d.png)


27
Instant Out
➥Memory
When recalling settings from a Memory Location
ON
Output will turn ON automatically when memory Selected/Recalled.
OFF
Output Maintains existing ON/OFF status.
Graph Window
Accessed via Quick Setting Menu
(“SHIFT” + “▼”)
Settable Range:
00h 01m - 23h 59m
This is the time of the entire width of the graphing
window, as indicated in the image.
Note:
Values will be averaged as needed to fit the desired
time.
See ‘Graph Display - Detailed Explanation’ for a
detailed explanation of the Graphing Mode.
Green Output
Quick Setting Menu
(“SHIFT” + “▼”)
If ENABLED then the GREEN terminal will work as an output over relay.
NOTE! In this mode, the battery detection is disabled, so charger mode will not work.
Temperature/MEM/SHIFT are displayed in GREEN (no space for a separate icon).
I-SET
(Set Current, in Amps)
Can Only be Enabled by Panel button
“I-SET”
Value of the Current Setpoint, in Amps, for when the unit is in CC Mode.
Rotate “Encoder” knob to desired value.
Use “◄” or “►” to switch selected multiplier.
OR
Enter the desired value using the Keypad.



![Figure](images/14-027-01-6448956d.png)



![Figure](images/14-027-02-6681a127.png)


28
A long press on the button opens a menu that allows the settings of an upper and lower limit to the
value. These limits are not retained between reboots.
ISET > OCP+200
➥Power Settings
OFF
Prevent current from exceeding the OCP setting.
ON-CODE
Allow current to exceed OCP setting - See conditions, below.
With 'ISET > OCP+200' OFF,
The unit will NOT allow the output current to go above the protection value, as
described in the ‘OCP’ Setting details.
Except, The time from output current reaching the OCP value and the PS
turning OFF (Protection Mode) could be delayed by up to 600ms; rather
than immediately as a more advanced/expensive PS_s would do.
With 'ISET > OCP+200' ON,
The unit WILL allow the output Current to go to whatever value is selected (I-SET),
regardless of the ‘OCP’ value.
However, since the value is above the ‘OCP’ value, Protection Mode will still
be activated, after the delay, IF the output current has not fallen back below
the OCP value.
This setup is for load devices with high in-rush current that lasts less than the delay time:
Output current can go over the OCP value for short bursts, to a MAXIMUM of ‘I-SET’, and
for less than the response delay, up to 600ms.
The response delay is due to a lack of a hardware-implemented ‘over current’ protection.
This is unavoidable with the RD60xx and cannot be corrected in Firmware.
IF the output current reaches ‘I-SET’ the (Hardware Controlled) fast change to CC mode
would lower the Voltage to maintain the I-Set maximum, until after the response delay.
IF the inrush lasts less than the Delay time and then falls below the OCP value, the unit
will continue to operate like a normal CV Mode only Power Supply.
However, IF the current draw climbs back above the OCP value:
●
The RD60xx will NOT go into CC Mode.
●
The RD60xx WILL go into Protection Mode after the response delay
Special Notes:
-
This option is for ADVANCED USERS ONLY.
-
Improper use could result in Equipment or Personal Damage.



![Figure](images/14-028-01-f7c2902f.png)


29
-
Ensure you understand how this option works before use.
-
To enable this option, the ‘ON-CODE’ value MUST be set to 11235.
(Hint to remember the code: Fibonacci Sequence)
Any other value will result in the option being set to OFF.
-
On Testing, the Delay is typically around 250ms, but has been measured up to
600ms.
Key Beep
➥Buzzer
ON
Buzzer sounds once when any button(s) is pressed.
OFF
Buzzer does NOT sound when button(s) pressed.
LOCK
Can Only be Enabled by Panel buttons
“SHIFT” + “●”
When enabled, physical buttons and encoder knob have no effect.
Press Lock button combination again to disable.
Language
➥Interface
Selectable Options:
English
Chinese
Deutsch
Français
Pyсский
Layout
➥Interface
Sets Default screen on Power-up
LastState
Layout used last on previous session
0
Default Layout - from original, manufacturer Firmware.
1
Customisable Layout, as selected on the ‘Layout 1’ Group settings
2
“Layout 2”, which is like Battery Charging below, but:
if OVP, OCP, OPP is triggered, this parameter will be displayed instead of INPUT.
3
Battery Charging
4
Graph Display Layout



![Figure](images/14-029-01-6448956d.png)


30
A simplified graphical preview of the selected layout will be shown below the setting.
Leading Zeros
➥Appearance
Change the appearance & behavior of digits and decimal points on screen.
Three options are available:
Default:
Blank:
FloatPoint:
Max V-Set
➥Power Settings
Settable Range: OFF, 1.00V - 61.00V.



![Figure](images/14-030-01-f7c2902f.png)



![Figure](images/14-030-02-6448956d.png)



![Figure](images/14-030-03-ed42ac2f.png)



![Figure](images/14-030-04-5ecab86f.png)



![Figure](images/14-030-05-f155b12a.png)



![Figure](images/14-030-06-3cc4865b.png)



![Figure](images/14-030-07-58c932b8.png)



![Figure](images/14-030-08-2a9ee014.png)



![Figure](images/14-030-09-573b19a6.png)



![Figure](images/14-030-10-e6ff7a42.png)



![Figure](images/14-030-11-1b6ae94d.png)


31
Limits V-SET
Max Power
➥Power Settings
Settable Range: Up to Maximum Power Rating of the unit.
RD6006:
360W
RD6012:
720W
RD6018: 1080W
Limits output power to set value.
- Protects the primary power supply if not capable of providing full power of RD60xx.
Manufacturer recommended setting:
No higher than 95% of the rated power for the Primary Power Supply.
Example:
IF using a 800W primary supply on an RD6018,
Set the ‘Max Power’ value no higher than:
800W x 0.95
= 760W
Min Input
➥Power Settings
Settable Range: OFF, 6.00V - 72.00V. Below 6V = OFF
Sets the minimum accepted input voltage. This can be useful if you power the unit via
batteries, to avoid over-discharging them.
IF Set, and the input voltage falls below the specified value, then
●
the output will be disabled (and will be blocked)
●
at the bottom in the status icon "INPUT UVP" will be displayed
●
a corresponding message will be displayed on the screen:



![Figure](images/14-031-01-f7c2902f.png)



![Figure](images/14-031-02-1fb30f61.png)


32
Mute
➥Buzzer
ON
Buzzer does NOT sound, regardless of other settings.
OFF
Buzzer functions as set by the other Buzzer Group settings.



![Figure](images/14-032-01-6448956d.png)


33
OCP
(Over Current Protection)
Can only be enabled by Panel buttons
(“SHIFT” + “I-SET”)
IF the Output Current exceeds, the set value:
●
Unit will enter Protection Mode.
●
The output will immediately turn OFF, upon entering Protection Mode. (See Notes: **)
○
(versus the RD60xx unit adjusting output to maintain the ‘I-Set’ value.)
●
The “ON/OFF” Button will turn off its illumination,
○
or react per the setting of ‘External LED’.
●
The Current measurement value will be changed to the ‘OCP’ display color.
○
See ‘Colors Group’ Detailed Explanation
●
The Normal Operating Mode indicator is replaced by a red background white
‘OCP’ Icon.
Notes:
-
Disabled by setting to 0.
-
When Setting, “SHIFT” button will be illuminated to visually distinguish an ‘OCP’ input
from an ‘I-SET’ input.
-
** OCP is controlled via firmware, not hardware **.
-
As a result, there could be a delay of up to 600ms between the Current reaching
the set value and the RD60xx going into Protection Mode.
-
Should be set to a higher value than ‘I-Set’ for proper operation.
-
See ‘ISET > OCP+200’ for an Advanced Option that allows this situation.
-
Setting OCP lower than I-SET is typically not a good idea.
-
It was done for the example image, below, to deliberately trigger OCP.
Example Screen Image of OCP Protection activated



![Figure](images/14-033-01-80cbfff6.png)


34
OPP
(Over Power Protection)
Can Only be Enabled by Panel buttons
(“SHIFT” + “MEM”)
Sets the value for the maximum power allowable in the current session (volatile) or can be
stored in the memory location via the
menu.
Maximum power is calculated by multiplying the Voltage (V) and the Current (A) outputs.
IF the total Output Power exceeds, the set value:
●
Unit will enter Protection Mode.
●
The output will immediately turn OFF.
●
The “ON/OFF” button will turn off its illumination,
○
or react per the setting of ‘External LED’.
●
The Power measurement value will be changed to the ‘OPP’ display color.
○
See ‘Colors Group’ Detailed Explanation
●
The Normal Operating Mode indicator is replaced by a red background white
‘OPP’ icon.
Notes:
-
Disabled by setting to 0.
-
This setting (OPP) does NOT override the ‘MAX Power’ setting.
-
The PC Software and Smartphone App from Ruideng DO NOT recognize this error.
IF the RD60xx enters Protection mode due to OPP:
Connected (Riden) Software, using any interface (USB, UART), will report
an OCP Error.
ORP
(Over Resistance Protection)
➥Power Settings
or
Quick Setting Menu
(“SHIFT” + “▼”)
ON
Unit monitors for Over Resistance using ‘ORP delay’ and ‘ORP set’ settings.
OFF
Unit does NOT monitor Over Resistance events.
IF Set AND tripped:
●
Unit will enter Protection Mode.
●
The output will immediately turn OFF.
●
The “ON/OFF” Button will turn off it’s illumination,
○
or react per the setting of ‘External LED’.
●
The Normal Operating Mode indicator is replaced by a red background white
‘ORP’ Icon.
ORP is similar to Inrush Current Limiting (ICL) (on other Power supplies),
ORP trips out the RD60xx, while ICL would place an upper limit on the current it will
source.



![Figure](images/14-034-01-f7c2902f.png)



![Figure](images/14-034-02-e018d553.png)


35
Notes:
The PC Software and Smartphone App from Ruideng DO NOT recognize this Error.
IF the RD60xx enters Protection mode due to ORP:
Connected (Riden) Software, using any interface (USB, UART), will report
an OCP Error.
An example of ORP being tripped.
In this example:
ORP turned ON.
‘ORP set’ value: 6.00 Ω.
‘ORP delay’ Set to: Auto.
The RD60xx was connected to a 5 Ω, 20 W
resistor.
When the RD60xx calculated its effective load
resistance (output Voltage divided by output Current measurements) as 5 Ω, the ORP was triggered
(as this is less than the 6 Ω from ‘ORP set’).
Example Note:
It took 1.8 seconds to trip after the ON/OFF button enabled the output.
(With the resistor pre-connected)
It took 1.2 seconds to trip when the resistor was connected while the output was already
enabled.
ORP delay
➥Power Settings
or
Quick Setting Menu
(“SHIFT” + “▼”)
Auto
Waits until the Voltage has stopped rising for at least 500ms.
Value Set in 0.1s (seconds) steps, up to a maximum of 10 seconds.
IF ‘ORP’ ON:
Time the load at the resistance across the Battery (Green) Binding Post and
Negative (Black) binding post can be in a fault state, as defined by ‘ORP Set’,
before the ORP puts the RD60xx into Protection Mode.
To demonstrate the ‘ORP delay’ setting:
(Using a RD6018)
●
‘ORP delay’ was set to its maximum value of 10 seconds.
●
‘ORP’ was set to 1.12 Ω.
●
‘Graph Window’ was set to 1 minute (its minimum).



![Figure](images/14-035-01-f7c2902f.png)



![Figure](images/14-035-02-8482d8e2.png)


36
●
An attached electronic load was set to 1 Ω.
●
The electronic load was turned on before the RD6018 output was turned ON.
●
Graphing was started about 15 seconds before the RD6018 output was turned ON.
This graph shows:
●
RD6018 output was 9 Volts and 9 Amps, in
CV mode, for approximately 10 seconds.
●
After that time, the ORP tripped out.
This shows the ‘ORP delay’ setting waits
approximately 10 seconds (the set value) before
determining whether ‘ORP’ should trip.
(In this example it does trip because the effective
load resistance is 1 Ω, which is less than the ORP
set value of 1.12 Ω.)
Measured on an oscilloscope (not shown), with the ‘ORP delay’ at its minimum value of 0.1 seconds,
and the 5 Ω resistor setup used in the ‘ORP’ example:
ORP tripped at 0.14 seconds from the ON button being pressed.
(Measured from when the output voltage started to rise above zero.)
With the RD6018 already ON, it took about 0.7 seconds to trip after the 5 Ω resistor was
connected.
ORP set
➥Power Settings
or
Quick Setting Menu
(“SHIFT” + “▼”)
Value Set in 0.01Ω steps, starting from 0.01Ω
See ‘ORP’ Setting for details on use.
OTP (ext)
(Over Temperature Protection - External Sensor)
➥Power Settings
OFF
Unit does not monitor for Over Temperature events on the external probe.
Value Set in 1°steps
IF Set AND the temperature reaches, or exceeds, the set value:
●
Unit will enter Protection Mode.
●
The output will immediately turn OFF.



![Figure](images/14-036-01-f7c2902f.png)



![Figure](images/14-036-02-5350c306.png)


37
●
The “ON/OFF” Button will turn off its illumination,
○
or react per the setting of ‘External LED’.
●
The Normal Operating Mode Indicator is replaced by a red background white
‘OTP’ Icon.
Notes:
-
Disabled by setting to 0.
-
Should be set to a higher value than the ambient temperature for proper operation.
-
This setting does NOT affect the RD60xx cooling fan.
(Which will turn on automatically when the internal sensor reaches 40°C.)
-
There is a pre-set, 80°C, non-changeable OTP for the internal sensor.
-
The external temperature probe CAN be used in conjunction with this setting to monitor
the Primary Power Supply temperature for overheating, if the user wishes to mount the
sensor as such.
-
The ‘OTP (EXT)’ setting is semi-independent from the ‘CutOff Temp.’ setting used for
battery charging.
-
‘OTP (EXT)’ will trigger Protection Mode during all modes of operation.
-
‘CutOff Temp.’ only triggers Protection Mode during charging operations.
-
IF ‘CutOff Temp’ is enabled:
This value, ‘OTP (EXT)’, should be set to a higher value than the ‘CutOff
Temp’ to ensure proper operation during charging cycles.
OVP
(Over Voltage Protection)
Can only be enabled by Panel buttons
(“SHIFT” + “V-SET”)
IF the Voltage reaches, or exceeds, the set value:
●
Unit will enter Protection Mode.
●
The output will immediately turn OFF.
○
(versus the RD60xx unit adjusting its output to maintain the ‘V-Set’ value.)
●
The “ON/OFF” Button will turn off its illumination,
○
or react per the setting of ‘External LED’.
●
The Voltage measurement value will be changed to the ‘OVP’ display color.
○
See ‘Colors Group’ Detailed Explanation
●
The Normal Operating Mode Indicator is replaced by a red background white
‘OVP’ Icon.
Notes:
-
Disabled by setting to 0.
-
When Setting, “SHIFT” button will be illuminated to visually distinguish an ‘OVP’ input
from a ‘V-SET’ input..


38
OxP Beep
➥Buzzer
ON
Buzzer sounds once when the unit goes into Protection Mode.
OFF
Buzzer does NOT sound when going into Protection Mode.
Power State
➥Power Settings
This option is for the state of the RD60xx itself - NOT the RD60xx’s Output state
Power On
Turn ON RD60xx unit when the Primary Power Supply energizes.
Power Off
Do NOT Turn ON RD60xx unit when the Primary PS energizes.
LastState
Return to the ON/OFF state from the last Primary PS shut-off.
LastState Requires the button-cell battery to be installed in the RD60xx to operate.
If the battery is NOT installed, the unit will operate as per the Power Off option.
Power Switch
➥Power Settings
IF the Front Power Switch Modification is installed …
ON
Enables use of the Front Power Switch.
OFF
Disables the Front Power Switch.
IF the Front Power Switch Modification has NOT been made …
ON
Will add a few seconds start-up delay. (Otherwise, no effect.)
OFF
No effect.
Good Practice - Set to OFF if modification has not been made.
PwrOnBeep
➥Buzzer
ON
Buzzer will sound when powering on.
OFF
Buzzer will NOT sound when powered on.



![Figure](images/14-038-01-f7c2902f.png)



![Figure](images/14-038-02-6448956d.png)


39
Reset metrics
➥Battery Charger
ON
Resets Ah, Wh, and C.Time (Charge Time) when the battery is disconnected.
OFF
Continues adding to existing metrics.
Note:
When OFF, the RD60xx requires the user to manually (“MEM” + “●”) reset the
metrics as desired.
RTC Calibration
➥Date and Time
Allows calibration of the RTC,
0..127 See AN2604 from st.com
Save Mult.
➥V-SET/I-SET/OVP/OCP/OPP
ON
Save the multiplier position for future value adjustments.
OFF
Multiplier position will return to the lowest position for every change.
Multiplier Position refers to the digit highlighted when changing a setting value.
{ToDo: Add example image}
Note:
Upon each power-up of the RD60xx the multiplier will be reset to the lowest
position regardless of this setting.
SaveGraphSett.
➥Appearance
ON
Save the last used Graph Display Settings as default for next use.
OFF
Graph Mode will display everything using the default settings each power-up.
Notes:
●
Saves graph settings for Vertical Scale and Y-offsets.
●
See ‘Graph Display - Detailed Explanation’ for a detailed explanation of the
Graphing Mode.
Screensaver



![Figure](images/14-039-01-eaa60715.png)



![Figure](images/14-039-02-f7c2902f.png)



![Figure](images/14-039-03-6448956d.png)


40
➥Display
Never
Do NOT enable Screensaver after a set time.
Settable Range:
00h 01m - 59h 59m.
IF NO user input:
Screen brightness will decrease to the ‘ScrsaverBright’ value after set time.
Notes:
Timer will reset with each key press.
Will NOT activate if RD60xx Output ON.
(Unless ‘ScrsaverActive’ enabled)
When screensaver is active:
Any key press, except “ON/OFF”, will return ther display to the ‘Backlight’
setting.
A OVP, OCP, OPP, OTP, Battery detect, or Battery disconnect event will
return ther display to the ‘Backlight’ setting.
ScrsaverActive
➥Display
ON
Screensaver can activate when RD60xx Output is ON.
OFF
Screensaver will NOT activate with the RD60xx Output enabled.
ScrsaverBright
➥Display
Brightness of display when ‘Screensaver’ activated.
OFF
Turn off the display (Black Screen) when the screensaver is activated.
Settable Range:
0 - 4
Notes:
●
Values (0-4) are equivalent to the same value in ‘backlight’.
○
Ie, ‘ScrsaverBright’ 2 = ‘backlight 2.
●
When changing this setting, the display will adjust the backlight to ‘preview’ the
effect.
●
‘ScrsaverBright’ must be less or equal to the equivalent ‘Backlight’ value for
normal operation.
Server IP
➥Communication



![Figure](images/14-040-01-f7c2902f.png)


41
Settable Range:
000.000.000.000 - 255.255.255.255
Edit IP address of the server (if it was assigned during WiFi setup).
Note:
This is the IP address of the server (it will connect to port 8080).
i.e. your phone, PC, web server, etc...
Shift Table
➥Appearance
ON
Pressing “SHIFT” button will bring up the complete Memory Table
OFF
Pressing “SHIFT” button will NOT show the memory table
In either setting, Pressing “SHIFT” will illuminate the button and the unit will await the
next button press in the desired button combo.
Note:
Pressing “MEM” + “SHIFT” will bring up the complete memory table,
regardless of this setting.
Show [Option]
➥Layout 1
Each of the Options below have an option of being ON or OFF.
Show INPUT
Show V-SET
Show I-SET
Show OVP
Show OCP
Show OPP
Show RL
Show T° -EXT
Show V-BATT
Show T° -BATT
Show TIME
Show CHARGE
Show Ah
Show Wh
Show Timer
When ON, the Option’s Value will be displayed when ‘Layout 1‘ is selected as the current
screen Layout.
Notes:
-
A maximum of 6 ‘Show[Options]’ can be displayed at one time.
IF more ‘Show[Options]’ are selected:
The 6 ON options closest to the top of the list are shown.



![Figure](images/14-041-01-6448956d.png)


42
-
V-BATT, T° -BATT, and CHARGE are only shown if a battery is sensed on the
Charging (Green) Binding Post.
-
‘Show T° -EXT’ and ‘Show T° -BATT’ both reference the external temperature
probe.
-
‘Show T° -EXT’ - ALWAYS shows the temperature.
-
‘Show T° -BATT’ - Shows the temperature ONLY when a battery is
detected.
Layout 1 in small font.
Skip keys lock
➥Communication
ON
Prevents LOCKing of the physical buttons while the RD60xx unit is communicating.
OFF
LOCKs the physical controls when communicating.
IF OFF,
When the RD60xx is communicating via any interface (Interface-UART or
Interface-USB), the unit’s controls are LOCKed and can only be controlled by the
remote device. (PC, Smartphone App, etc)
IF ON,
The RD60xx unit can be controlled by the remote device OR the controls on the
unit itself.
Skip Exit
➥V-SET/I-SET/OVP/OCP/OPP
ON
Pressing the “ON/OFF” button will NOT exit Voltage or Current adjustments.
OFF
Pressing the “ON/OFF” button will accept and exit Voltage or Current adjustments.



![Figure](images/14-042-01-f7c2902f.png)



![Figure](images/14-042-02-6448956d.png)



![Figure](images/14-042-03-dabe36bd.png)


43
IF ON,
Pressing “ON/OFF” will toggle the output state only. Any in-process Voltage or
Current adjustments are NOT taken into account and the adjustment setting
cursor remains active.
IF OFF,
Pressing “ON/OFF” will toggle the output state AND immediately exit, without
saving any in-process Voltage or Current setting adjustment.
Small Font
➥Layout 1
Sets the font size in the labels in Layout 1. :
OFF:
or ON:
Solid Labels
➥Appearance
Sets the label style:
OFF:
or ON:
Standby Clock
➥Display
ON
Displays the clock in standby mode
OFF
No clock in standby mode



![Figure](images/14-043-01-f7c2902f.png)



![Figure](images/14-043-02-6448956d.png)



![Figure](images/14-043-03-fcb42424.png)



![Figure](images/14-043-04-89f5221c.png)



![Figure](images/14-043-05-98df9fce.png)


44
Standby LED
➥Power Settings
“POWER” Button Illumination when device turned off (In Standby)
Pulsating
Continually sweeps from OFF to full brightness and back.
0%
No illumination in OFF state.
5% - 100%
Continuous illumination at brightness selected.
(5% increments)
All options, except Pulsating, allow the RD60xx to go into a power-saving sleep mode.
(Lowering standby power usage)
Status Info
➥Appearance
Default
Cycles through Ah, Wh, and Sys Temp. (see below)
Empty
Do NOT show any Status data.
Ah
Amp Hours accumulated - From Battery Charging Mode.
Wh
Watt Hours accumulated - From Battery Charging Mode.
V-BATT
Battery Voltage - Only displayed if a battery is connected.
T-BATT
External Temperature Value - Only displayed if a battery is connected.
Sys Temp.
Internal Temperature Value.
Ah + Wh
Ah and Wh metrics from Battery Charging mode.
T° INT + EXT Internal and External Temperature Values.
ORP + Ω
‘ORP’ setting value and current Load resistance measurement.
ADC V/I
Raw ADC value of Voltage and Current measurements.
ADC IN/BA
Raw ADC value of Input (From Primary Supply) and Battery.
ADC Temp.
Raw ADC value of Internal and External Sensor values.
Notes:
Raw ADC values can be used for calibration purposes.
See ‘Raw ADC Values’ section for more detail.
SysFailureRst
➥Power Settings
On
Automatic restart in case of system failure.
Off
no change.
If the firmware hangs/freezes, the Watchdog timer will activate after 20 seconds.
If this option is active, the corresponding message will be displayed and the time will countdown.
After another 10 seconds there will be a restart, if you do not click any key (except Power it
immediately restarts).
If the option is not active, or you have pressed any key during the time countdown, then some
kind of BSOD will appear.



![Figure](images/14-044-01-f7c2902f.png)



![Figure](images/14-044-02-6448956d.png)


45
If you want to see a function in action, go to the calibration menu and enter the password
"135666" and double-click on ENTER, after that the firmware will freeze, now wait for 20
seconds (this is for the test).
T° -EXT icon
➥Appearance
ON
Battery Charging icon will include the value from the External Temperature Probe.
OFF
Battery Charging icon will not include temperature.
Example Icons:
OFF
ON
Temperature
➥Units
Selectable Options: °C / °F
Changes units for both Internal and External Temperature readings.
Time
➥Date and Time
Rotate the “Encoder” Knob to the desired value
Use “◄” or “►” to switch selected fields.
Note: The RTC gets updated the moment you change time fields, it does not wait for
“enter”. Look at the clock top left of the screen. It is best to use the encoder, and not the
up/down arrows.
*** If the wrong time is set, it may cause incorrect totals for accumulated values. ***
Timer Beep
➥Buzzer
ON
Buzzer sounds once when an active timer in the ‘Current Session’ (CS)
menu reaches zero.
OFF
Buzzer does NOT sound when a CS timer reaches zero.



![Figure](images/14-045-01-f7c2902f.png)



![Figure](images/14-045-02-6448956d.png)



![Figure](images/14-045-03-04575ab7.png)


46
Timer icon
➥Appearance
ON
Normal Operating Mode icon will include the value of any timer currently running.
OFF
Normal Operating Mode icon will NOT include any timer information.
Example Icons:
OFF
ON



![Figure](images/14-046-01-6448956d.png)



![Figure](images/14-046-02-d752a1b3.png)


47
Timer Mode
{CS Menu}
OFF
Output Timer is NOT enabled.
Single
Output ON/OFF will go through ‘Timer Off’ and ‘Timer On’ once.
Cyclic
Output ON/OFF continuously cycles through ‘Timer Off’ and ‘Timer On’,
IF ‘Timer Off’ is set to 00�00�00, Timer Mode will not do anything.
IF set to Single, will need to be re-enable after each use.
Notes:
Timers start when the “ON/OFF” Button is pressed, unless ‘Timer Reset’ is
enabled.
Changing the ‘Timer Mode’ settings while the output is ON may result in
unexpected behavior.
Setting is automatically disabled on power-down.
Timer Off
{CS Menu}
Settable Range:
00�00�00 - 99�59�59
(Hours, Minutes, Seconds)
IF Set to 00�00�00, ‘Timer Mode’ will not activate.
IF Timer Mode active:
When value reaches 00�00�00, output will turn OFF.
IF ‘Timer On’ is set to 00�00�00,
When ‘Timer Off’ expires:
Output will turn OFF.
The Normal Operating Mode indicator is replaced by a white on red
background ‘TIME’ icon.
Timer On
{CS Menu}
Settable Range:
00�00�00 - 99�59�59
(Hours, Minutes, Seconds)
IF Timer Mode active:
After ‘Timer Off’ expires and the output is turned OFF.
‘Timer On’ will then start counting down.
When ‘Timer On’ expires, the output will turn back ON.


48
Timer Reset
{CS Menu}
IF changing timer values while the output is already ON.
ON
‘Timer Mode’ timers will reset/begin after exiting from the menu.
OFF
‘Timer Mode’ timers will begin when the output is next turned ON.
Notes:
Timer begins counting after enabling the RD60xx output.
(If the output was already enabled, the timer is already running. )
e.g.
If you:
Turn on the output, and wait more than 1 min.
Enter the menu and set the ‘Timer Reset’ to 1 min
Exit from menu (apply setting)
Then:
Output will immediately turn OFF.
(Because 1 min. has already passed since the output was
turned ON.)
Enabling this option forces the timer to reset when the settings are applied.
Timeout
➥V-SET/I-SET/OVP/OCP/OPP
OFF:
IV Set Timeout is NOT enabled.
Settable Range:
00m 01s - 99m 59s
Determines if, and for how long, the unit will wait for data entry when setting a value using the
“I-SET” or “V-SET” buttons.
This applies for setting the Voltage, Current, OVP, OCP, or OPP values.
IF Set:
●
The timer will reset on any data entry, except “ENTER”.
○
Pressing “ENTER” will apply the current setting.
●
The value displayed at the end of the timeout timer will automatically be applied.
V-SET
(Set Voltage, in Volts)
Can Only be Enabled by Panel button
“V-SET”
Value of the Voltage Setpoint, in Volts, for when the unit is in CV Mode. It also represents an
upper limit for Voltage when in CC Mode. Limited by Max V-SET.
Rotate “Encoder” Knob to desired value.



![Figure](images/14-048-01-6448956d.png)


49
Use “◄” or “►” to switch selected multiplier (cursor location).
OR
Enter the desired value using the Keypad.
A long press on the button opens a menu that allows the settings of an upper and lower limit to the
value. These limits are not retained between reboots. For a lasting upper limit, see Max V-Set.
UART Baudrate
➥Communication
Selectable Options:
9600 / 19200 / 38400 / 57600 / 115200 / ��� / 1000000
Only applies to the INTERNAL communication ‘UART Interface’.
(NOT the front panel USB)
IF ‘WIFI’ selected as ‘UART Interface’ setting:
Baud Rate is FIXED at 115200, regardless of value selected.
UART Interface
➥Communication
Each Interface Option has a unique indicator at top of screen when in use.
OFF
Disable the UART (internal) communication interface
WIFI
Wi-Fi module (if installed)
TTL
Simple UART, 3.3V
RS485
RS485 Module (if installed)
When ‘UART Interface’ changed:
The RD60xx MUST be rebooted to apply the modification.
Notes:
●
‘Simple UART’ refers to a Full-Duplex, 3-wire, connection (Rx, Tx, and Gnd),
without hardware flow control.
○
The communication speed is set using the ‘UART Baudrate’ setting.
●
Front Panel Micro-USB interface can be used concurrently with any of these
options.
Setup via the ‘USB Interface’ setting
●
‘WIFI’ configures the optional WiFi module using AT+ commands.
See ‘How to Connect to WiFi’ section for details.
●
RS485 uses a simple UART + Enable (En) pin Set while communicating.
○
For interface with the optional, proprietary, RS485 module designed for
the RD60xx series.



![Figure](images/14-049-01-f7c2902f.png)


50
RS485 Interface Mode has NOT Been Tested
(UniSoft kept the original Riden firmware code)
●
TTL option can be used for any user-defined connection using a Simple UART
(No hardware flow control) configuration with 3.3V logic levels.
(ie, an additional USB interface, Bluetooth Wireless, Etc)
See 'Using the TTL Interface' for more details.
●
When enabled an associated Icon is displayed at the top of the screen:
WIFI:
TTL:
RS485:
The Icon Color will change to yellow when actively communicating.
(See the USB Icon in the ‘USB Interface’ setting for example.)
Update Rate
➥Display
Regarding measured values, Voltage, Current, Power, Etc.
Extra Slow
Average value of the last 16 measurements
Very Slow
Average value of the last 8 measurements
Slow
Average value of the last 6 measurements
Medium
Average value of the last 3 measurements
High
Value of most recent measurement only
Options DO NOT affect measurement accuracy.
These options are available to smooth measurement Jitter, it is for readability only.
USB Interface
➥Communication
Selectable Options:
OFF / 9600 / 19200 / 38400 / 57600 / 115200 /���/ 1000000
Selects the Baud Rate for use with the Front Panel Micro-USB connector.
When enabled, a USB icon will be displayed at the top of the screen:
Attention: Baud rate higher than 115200 will not work unless the isolator IC π122U31 is
replaced by a faster one, like ISO7221A, ADuM1201ARZ (Both tested). Using baud rate
1000000, reading dump of the screen takes around 2 seconds.



![Figure](images/14-050-01-f7c2902f.png)



![Figure](images/14-050-02-ceac7bd7.png)



![Figure](images/14-050-03-66659ae2.png)



![Figure](images/14-050-04-e634a6e1.png)



![Figure](images/14-050-05-a664a6c4.png)


51
UVP
(Under Voltage Protection)
➥Power Settings
or
Quick Setting Menu
(“SHIFT” + “▼”)
Value Minimum allowable output Voltage, during normal operation
IF the Voltage falls below the set value:
●
Unit will enter Protection Mode.
●
The output will immediately turn OFF.
●
The “ON/OFF” button will turn off its illumination,
○
or react per the setting of ‘External LED’.
●
The Normal Operating Mode indicator is replaced by a red background with a
white ‘UVP’ Icon.
Notes:
-
Disabled by setting to 0.
-
Protection is not enabled until the Voltage has stopped rising for at least 500ms.
-
The PC Software and Smartphone App from Ruideng DO NOT Recognize this error.
IF the RD60xx enters Protection mode due to UVP:
Connected (Riden) Software, using any interface (USB, UART), will report
an ‘OVP’ Error.
UCP
(Under Current Protection)
➥Power Settings
or
Quick Setting Menu
(“SHIFT” + “▼”)
Value Minimum allowable output Current, during normal operation
IF the Current falls below the set value for more than about a second:
●
Unit will enter Protection Mode.
●
The output will turn OFF.



![Figure](images/14-051-01-f7c2902f.png)



![Figure](images/14-051-02-976e7c16.png)


52
●
The “ON/OFF” button will turn off its illumination,
○
or react per the setting of ‘External LED’.
●
The Normal Operating Mode indicator is replaced by a red background with a
white ‘UCP’ Icon.
●
Working only in Power Supply mode, no effect in charger mode.
Notes:
-
Disabled by setting to 0.
-
The same remarks as for UVP probably apply.
-
Works in conjunction with UCP Trigger
UCP Trigger
(Under Current Protection Trigger value)
➥Power Settings
or
Quick Setting Menu
(“SHIFT” + “▼”)
Value The output Current at which the UCP option gets activated, during normal operation
IF the Current goes above the set value, or when OFF:
●
Unit will activate the UCP option
Notes:
-
Set to OFF by setting to 0.
Voltage
➥Units
This affects the display on the voltage in the main screens (not on the graph screen)
V
Voltage will always be displayed in V
mV
If the voltage is less than 1V, then it will be displayed in mV.
Note: If the voltage is less than 990mV (plus some delay), then the screen switches to
display in mV, if the voltage >= 1V, then it switches to display in V.



![Figure](images/14-052-01-f7c2902f.png)
