**### eBUS**
***


Data parameter	Units
Error code (Otherwise known as fault code)	F.
Status code	S.
Water pressure	Bar
Flow temperature	Degrees C
Return temperature	Degrees C
Fan speed	RPM
Flame ionisation signal	Voltage
Gas valve	Open/close
DHW flow rate	l/min
DHW temperature	Degrees C
Exhaust temperature	Degrees C
Flame	Y/N


The following parameters are required for maintenance and preventative maintenance

Data parameter	Units
Operating hours heating	h
Operating hours water	H
Fault 1: Ignition attempt	
Fault 2: Ignition attempt	


**### EMS bus**


Data parameter	Units
Error code (Otherwise known as fault code)	F.
Service code	3 digits
Water pressure	Bar
Flow temperature	Degrees C
Return temperature	Degrees C
Fan speed	RPM
Flame ionisation signal	mA
Ignition	Yes/no
Pump working	Yes/no
Gas valve	Open/close
DHW flow rate	l/min
DHW temperature	Degrees C
Exhaust temperature	Degrees C


The following parameters are required for maintenance and preventative maintenance

Data parameter	Units
Operating time heating	mins
Burner working time	mins


**### OpenTherm**



Data parameter	Units	Frequency	Format
Error code- OEM specific code	F.	On demand	Alpha-numerical reading on platform 
CH water pressure	Bar	5sec	Graphical
DHW flow rate	l/min	5sec	Graphical
Boiler return temperature (ID 28)	Degrees C		
Boiler flow temperature (ID 25)	Degrees C		
DHW Temperature	Degrees C	5sec	graphical
Actual inlet fan speed	RPM	5sec	Graphical
Actual exhaust fan speed	RPM	5Sec	Graphical
Relative modulation level (ID 17)	%		
Boiler exhaust temperature	Degrees C		
Flame status (Slave side)	On/off		
Application specific fault flags:
-CH 


-DHW


-Cooling status


-Low water pressure

-Gas/flame fault



-Air pressure fault	

CH active/not active

DHW active/not active

On/off


WP fault

No G/F flame fault/ G/F flame fault

Yes/No	On demand	Alpha numerical reading on the platform


