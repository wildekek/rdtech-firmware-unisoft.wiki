# Battery Charging Methods with the RD60xx


78
21. Battery Charging Methods with the RD60xx
This power supply can be used to charge a wide variety of different battery types and chemistries, and
does so by proposing a large variety of charging strategies. This chapter is meant to group them
together and to find the right settings for your needs.
Please be aware that although the RD60xx has some nice features for battery charging, it is not a
specialist tool for that. High quality dedicated chargers often have more features and built-in
intelligence, allowing for example automatic detection of the battery type, or achieve a higher or a faster
charge, all while better preserving the battery life.
21.1. Battery chemistries
In order to be able to charge your battery, you must first determine the chemistry of your battery, as
many different types exist and that mostly have their own limitations and recommendations on how to
maintain them. Some of the most popular modern types are:
●
Lead acid (Pb)
●
NiMH
●
NiCd
●
Lithium-ion
●
Lithium Polymer (LiPo)
Many more types exist, and most have sub-types. Some types are more suited for standby use, others
for deep cycle, as there are types that do or do not support fast charging. Some batteries even have
protective circuits in them. This all can be important.
Also, know what you want to achieve. Do you just want a charged battery as fast as possible, do you
want the fullest possible battery, or do you want to find the right optimum for a long life of your battery?
You will have to choose, as it is very unlikely that you can have all of that at the same time.
Ideally, find out the exact type of battery you have, and determine the best charging approach for what
you want to achieve. There are many websites on batteries that can help with determining the best
approach for your use case. Unfortunately there are few with in-depth explanations of all different
chemistries that exist.
NOTE: The explanations and recommendations here are meant to give an entry level view of the
different charging strategies possible with the RD60xx. They are not complete, and may require
significant adaptations for your use case. It is highly recommended that you get yourself acquainted
with the do’s and don’ts of your battery. Charging batteries and especially overcharging can be
dangerous. On some battery types, overcharging can result in fire or even explosions.
As a minimum, find out the battery chemistry. That will quickly rule out certain approaches. Find out
what charging approaches are suitable for that chemistry. Best is if you can find the manufacturer
recommendations for your specific battery.


79
You will also need to know the capacity of the battery, which is expressed in Ah or mAh. Often, the
charge current is chosen depending on the capacity. In that case, recommendations for charge current
are likely expressed in “C”, or “Charge rate” or A/Ah. If a battery has a capacity of 2Ah, its C is 2A. If a
charge current is expressed as 0.1C, it would be 0.2A for a 2Ah battery, and 70mA for a 700mAh
battery.
And of course you must know the nominal voltage of the battery. Do not mistake the nominal battery
voltage with the voltage you set on the RD60xx. Every battery type has its own recommended
maximum charge voltage, which can be quite a bit higher than the nominal battery voltage. Most
charging strategies combine Constant Current (CC) and Constant Voltage (CV) charging in different
phases of the charge process. For a simple charger like this, you normally make sure that the CV limit
is the maximum charge voltage of your battery. Know that CV limit for your battery.
21.2. Connecting a battery
Before connecting the battery, make sure that:
●
The power supply is on, but the output is switched off.
●
The battery detection is not disabled via the "Green Output" setting.
Failure to heed these warnings may damage the PSU and the battery.
The battery should be connected to the black (-) and the green terminals (+), or respectively G and H in
the image in chapter Front Panel Layout. Do not connect the battery to the red terminal! Doing so will
damage the power supply.
When connected, and provided the battery provides more than 0.5V, the battery will be detected, and a
battery icon will be lit up at the bottom of the screen. If the battery provides less voltage, it is likely
damaged beyond repair anyway. The various battery charging functionality in the RD60xx is not
available unless the battery is detected.
You can see information about the battery on multiple screen configurations, the most verbose being
this screen (press “◄” or “►” one or more times to get to this layout):
The battery icon is shown mid bottom, and the battery detailed information is shown at the bottom of
the right column. The battery icon should be white (not gray), and the text “CHARGE: DETECT” should



![Figure](images/21-079-01-f3b47a1b.png)


80
be shown. The t-BATT line here refers to the external temperature sensor, and will show “---” if not
connected.
21.3. Battery settings
When the battery is detected, entering the menu as usual (via “SHIFT”+”MENU”), will bring you
directly to the menu for various battery charging settings. That menu is also identifiable by the battery
symbol being highlighted, with a red background, in the bottom left of the screen:
.
See chapter Description of Each Setting’s Options for a description of the various battery menu entries.
That menu is mainly focused on when to stop charging.
Outside of that menu, but nevertheless crucial for battery charging, you must set a V-SET and I-SET
suitable for your battery. These 2 settings will act as upper limits during charging.
See below, under Charging Strategies for a somewhat more in depth explanation on how to use all of
these settings, depending on your battery’s characteristics.
21.4. Charging Strategies
The chapters below mention some charging strategies, a small explanation of what types of batteries
these can be used for, and most importantly, how to configure that in the RD60xx.
21.4.1. Time limit
The simplest method of charging a battery is time limited charge. Provided a relatively low
current is used, and the charge time is not too long, most batteries can be charged this way. The
downsides are that this method is very unlikely to provide an optimum charge, and when used
inappropriately, can severely shorten the battery life or be downright dangerous.
If you use this method exclusively, be prepared to shorten the charge time as the battery ages,
or you will end up accelerating the aging even more.
Every type of battery has its own recommendations on how to set the charge current with this
method, but in general, charging an empty battery at 0.1C for 10 hours can be relatively safe. If
your battery was not empty at the start of charge, you must of course adapt the time.
The RD60xx allows you to set a maximum charge time, via CutOff time.
21.4.2. Capacity limit
Another simple method is the capacity limit. This method works by calculating the time integral
of the charging current over the length of the charge process. For example, if you charge a
battery with 0.5A for 2 hours, you will have put 1Ah “back into” the battery. As the charge current
often changes (lowers) during a charge cycle, this method will help you better tune the charging



![Figure](images/21-080-01-eaa60715.png)


81
than the simple time limit method. It will however still not prevent overcharging, if you set the
limit too high.
Every type of battery has its own recommendations on how to set the charge current with this
method, but in general, charging an empty battery at 0.1C up to 100% of the rated capacity can
be relatively safe. Like with the time limit, the capacity limit you set must be adapted to the
initial charge state of the battery, as the charger cannot know the pre-existing charge.
The RD60xx allows you to set a maximum charge limit, via ‘CutOff cap.’
21.4.3. Current limit
Another simple method is the current limit. When the charge current drops below a specific limit,
the charge is interrupted. This is a very basic method and can be relatively safe. It is however
not recommended for NiMH or NiCd batteries, where -∆V/∆t is better suited. Apart from that, it
may fail easily if the charge voltage is set too high. But even when the charge voltage is set
correctly, it may fail, especially in worn batteries, due to leakage in the battery. Overall it may be
wise to limit this method with other limit methods.
The RD60xx allows you to set a charge current limit, via CutOff current.
Be aware that this limit is a lower limit, not an upper limit.
21.4.4. Temperature limit
High temperatures can shorten the life of almost all battery types. Also, some battery types, like
Lithium-ion and NiMH, show a rather sharp increase in temperature once they reach a full
charge.
Therefore, it can be very interesting to use the external temperature sensor of the RD60xx for
the charging process, be it for detection of end of charge, or just as an additional safety
measure. This is not fool-proof however:
●
High charge currents can cause heating by itself, and cut the charging short too soon.
●
Detecting a temperature rise in large batteries can be hard due the thermal mass, and/or
convection, potentially causing the charge to continue too long.
●
In a pack of batteries, some cells will heat up before others. You may be measuring at
the wrong location.
The RD60xx allows you to set a maximum temperature, via Cutoff Temp. Be aware that this kind
of doubles up with OTP (EXT), but the latter is more to be used as a final safety measure, not
specifically for battery charging.
Both of these settings are absolute upper temperature limits, you will NOT be able to:
●
Specify temperature slopes (increase or temperature in a specific time), which would be
useful for Lithium-ion for example.


82
●
Adapt the charge current to the temperature, as can be interesting for Lead Acid float
charging.
●
Inhibit charging or adapt the charge current when the temperature is too low, as might be
useful for Lithium-ion batteries.
If you want to improve this, you can always hook the RD60xx up to a computer, and act on the
temperature from there. You can even add some more sensors that way.
All in all:
●
Do not use the temperature monitoring as your only “end of charge” trigger. Combine it
with other methods.
●
Make sure that the temperature sensor has a good thermal contact, as close as possible
to the center of the battery.
●
You may want to wrap some thermal insulation around the battery to improve the
temperature measurement fidelity. But never airtight, as some batteries gas out (most
Lead Acid types for example, even the “airtight”/sealed types).
●
Especially for Lithium-ion and NiMH: set the charge current just low enough that it will
not cause significant heating during the charge, and you will better be able to detect the
sudden temperature rise at the end of charge.


83
21.4.5. -∆V/∆t
The dV/dt method, or better, -∆V/∆t method, is for NiMH and NiCd batteries. These batteries are
normally charged with Constant Current (not Constant Voltage). When the battery charges, the
terminal voltage slowly rises. But when the battery is near full, the terminal voltage drops again
(or stagnates). This voltage drop happens before a temperature rise, so it is very interesting to
take into account.
To explain: (full credit goes to the excellent site https://lygte-info.dk/):
-∆V is voltage drop and ∆t is time, i.e. a voltage drop over time.
On the above curve you can see the red voltage line has a small drop at the end, it is the -∆V/∆t
and signals the battery is full.
The RD60xx with the “n” or later firmware has support for this, via CutOff -∆V/∆t, with the “p”
version having added filtering to improve reliability. However, due to the low resolution of the
ADC, it is best to combine -∆V/∆t with CutOff Temp., in order to improve the reliability and
safety.
Previous firmwares will not allow you to automate this. Also note that the ORP delay and ORP
set settings work differently, and are not suited for this type of cutoff detection.



![Figure](images/21-083-01-487e4095.png)


84
21.4.6. Float Charging (aka Trickle Charging)
This is the simplest method of charging, but it requires some care. It is normally reserved for
Lead Acid or, with precaution, for Lithium-ion batteries. It is not suited for NiMH or NiCd
batteries. It consists of applying a constant voltage charge at a rather low current, and can be
left on for lengthy periods, without significant damage to the battery.
As lithium-ion batteries do not support overcharging, they can only be float charged at a voltage
equal to or slightly lower than the cell voltage, resulting in 0 charge current after the cell is full. If
a charge current remains, you will damage the battery.
Lead acid batteries can be float charged with a small charge current remaining when full. That
small current is only meant to compensate for the self-discharge of the battery. Therefore, if you
set the voltage too high, you will damage (gas out) the battery.
Ideally, the float voltage is determined by the exact battery chemistry and the battery
temperature. The latter is not possible with the RD60xx (except when controlled from a PC for
example), as the temperature is only used for logging and cut off, not for controlling the charge
current or voltage.
If you want to use this method, set a low max current and a precisely chosen voltage.
