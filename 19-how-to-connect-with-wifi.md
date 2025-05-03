# How to Connect with WiFi


72
Original components are small 0603
footprints, but the larger 0805
footprint can be used as a
replacement with minimal effort.
(Need to scrape off a little solder
mask)
0805 Components can (fairly) easily fit for mod - (75K Resistor Installed)
The output surge becomes much smaller. (as measured with a 56K resistor installed)
Increasing the resistance of the resistor increases the turn-on delay even more.
Resultantly, the surge at the output will become even less or completely disappear.
(UniSoft suggests a resistor value between 68K - 100K.



![Figure](images/19-072-01-a9a377a5.png)



![Figure](images/19-072-02-33e64531.png)


73
19. How to Connect with WiFi
WiFi is only available on the W versions (RD6006W etc). If you bought a non-W version, you can transform it
into a W version by simply installing the WiFi module that can be bought separately. The firmware in the
RD60xx is already compatible with it.
Please Note: WiFi using 5G or 11AC is NOT supported. Use 2.4GHz WiFi.
This is a limitation of the WiFi module and can not be resolved by the RD60xx Firmware.
What is the WiFi module for and how is it used?
The WiFi connection of the RD60xx allows setting up point-to-point Modbus communication for remote control
via an app or specialized software, just like it would over TTL or RS485, but now over WiFi. The WiFi module is
only used as a serial-to-WiFi converter. As a result, once configured, the RD60xx initiates a WiFi connection to
what it calls a "server", and starts talking Modbus to that and only that server. The WiFi module will not allow
incoming IP connections from other devices. The RD60xx expects the "server" to be listening on port 8080.
It is possible to modify the WiFi module’s behavior though, as it is built around a very common device (the
ESP12-F). See https://cuttlefishblacknet.wordpress.com/2020/03/01/riden-rd6006-wifi/ or
https://community.home-assistant.io/t/riden-rd6006-dc-power-supply-ha-support-wifi/163849 and the ESP User
Guide.
19.1. If WiFi Has NOT been previously configured
19.1.1. With the help of the mobile app
This uses a method that is also called “Smart Config”.
●
Select WIFI in the ‘UART Interface’ setting.
●
Exit the menu - Press “ENTER” (The setting is saved on menu exit only.)
●
Power Cycle the RD60xx device (use the “POWER” button.)
●
On Boot-up, you will see red string: Server IP: ---.---.---.---
●
Run the mobile App.
(Note: the mobile App must run on a device that is connected to the same 2.4GHz WiFi
network that you want the RD60xx to connect to. Do not choose a WiFi network that has
guest isolation.)
●
In the app, click on "Network distribution" (in the menu)
●
Enter your home/lab's WiFi AP credentials
●
Click on “Initialization” (at the bottom)
●
After some time, usually 1-2 minutes, the RD60xx will change the string to yellow, which
contains IP, and one more string "Connecting wifi...."
○
If this does not happen, search for problems with the network. (this is an infinite loop,
firmware just waits for the response from the WiFi module).


74
What happens during this step?
○
The RD60xx and the mobile app use the ESPTOUCH protocol. The RD60xx starts listening to
the network (in promiscuous mode) for information that the mobile app sends out over the
network. Once the RD60xx has read that information, it will show the IP address read on
screen.
●
In the App click the checkbox “Device displays Server IP” and click ‘confirm’.
What happens next?
○
The RD60x will try to connect to that WiFi AP via the information just received.
○
When that is done, the RD60xx will try to connect to the mobile App, by opening a TCP
connection to the IP address given before (on port 8080).
○
Once that connection is done, everything is OK.
This entire last part of the procedure is pretty sensitive and can fail for 3 reasons:
○
You entered the wrong credentials or provided the credentials of an AP that is not on regular
2.4GHz. Check that. Look at the log of your WiFi AP to see if the connection from the RD60xx is
accepted..
○
Your WiFi AP has guest isolation. You can only bypass this by disabling guest isolation, or by
using a wired network to your PC, and controlling the RD60xx from there.
○
The signal strength was bad. Make sure that the signal strength is strong when you do this
procedure, and retry.
●
If all goes well, the configuration is done. These steps should only need to be done once.
19.1.2. From USB, with RDFlasher
●
Select OFF in the ‘UART Interface’ setting.
●
Disable output
●
Send the command SETUP: SSID, PASSWORD, IP via RDFlasher in the “Config WiFi” menu
The WiFi module will then try to (re)connect to the AP with entered SSID and Password. That can take
more than 20 seconds, and during this time the PSU will be frozen and will not react.
19.2. If WiFi has been configured previously
Run the mobile App or PC App first (it is working as a server), then start RD60xx.
19.3. If you want to change the "Server"'s IP address.
Use the menu entry "Server IP"
