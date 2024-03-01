# BYD Atto 3 battery pack info
The extended range nominal 60.48 kWh BYD Atto 3 blade battery pack is 1.2m wide by 2.1m long and 120mm high, weighing 402kg. 
The battery chemistry is LFP (LiFePO4). The battery configuration is 126s1p (estimated capacity of fully charged pack is 126 cells at nominal 3.2V x 150Ah connected in series = 60.48 kWh. Fully charged the pack produces total voltage of 445V max (3.5V/cell) and at 10% SOC, about 405V (3.2V/cell), as measured and monitored by OBD2 CarScanner during charging.
![](https://github.com/juancruz1953/Images/blob/main/Bat%20on%20trailer.png)
![](https://github.com/juancruz1953/Images/blob/main/Mounted%20bat.png)
 
Viewed from the front, left is the low voltage connector, central is two refrigerant lines and right is the HV connector.
![](https://github.com/juancruz1953/Images/blob/main/Connectors.jpg)  
Unplugged on scissor jack as below.
![](https://github.com/juancruz1953/Images/blob/main/Unplugged%20bat%20on%20scissorlift.png)
 
With reference to a description of the disassembly of a battery pack (courtesy of Brendon_M on https://forums.aeva.asn.au/viewtopic.php?t=8323 & https://www.youtube.com/watch?v=x5kw-EgxRs4) the 96cm long cells are arranged parallel to each other across the breadth of the pack with BMS balancing boards covering the terminals down the driver’s side in RHD countries.  The 10 localised BMS balancing boards, comprising 3x 14s boards and 7x 12s boards, appear to be powered from the cells themselves as there are only 2 data wires coming out of the contactor block at the front and linking each board in a daisy chain fashion. Each board also has a temperature probe going into the cells. These report directly to the BMS motherboard, which lies directly behind the low-voltage connector. The red highlighted 10-pin connector is wired to the low-voltage connector at the front of the battery.
![](https://github.com/juancruz1953/Images/blob/main/Marked%20BMS%20motherboard.png)

The front connectors end of the battery also includes the contactor block. There is a well-hidden 800V/350A fuse near the positive contactor(coil:12VDC/contactor:250A) along with a mini pre-charge contactor (coil:12VDC/contactor:10A) and a pre-charge resistor. On the LHS of the block is the BMS motherboard behind the LV connector plug, alongside the negative contactor (coil:12VDC/contactor:250A). 
![](https://github.com/juancruz1953/Images/blob/main/FrontContactorBlock.png) 


## Battery specifications

## LV Connectors
The Atto 3 HV battery is an independent domain, with its own CAN bus, which interfaces with the overall 8-in-1 integrated electronics. All technical descriptions are in Chinese which still requires availability and translation. Hence this initial attempt is based on what empirically can be identified from the LV connectors, namely the square 4x4 that connects directly to the front end of the battery, as well as the wires from the associated plug to the 10x1 connector on the battery BMS motherboard.
Two views of the accessible wires into the battery through the 4x4 square connector are presented, showing a total of 7:
![](https://github.com/juancruz1953/Images/blob/main/4x4%20back_LVconnector.jpg)
![](https://github.com/juancruz1953/Images/blob/main/backAltviewLVconnector.png)
The front pins of the connector are shown below, with 7 of the 8 pins used.
![](https://github.com/juancruz1953/Images/blob/main/frontplugLVconnector.png)

The backend of the receiving connector into the battery shows that most of the wires change colour, except 12V+, which duplicates, as shown in the following two photos:
![](https://github.com/juancruz1953/Images/blob/main/backReceivingLVconnector.png)
![](https://github.com/juancruz1953/Images/blob/main/backAlviewReceivingLVconnector.png)

The resulting 8 wires plug into a 10-pin connector, one (#4) of which is not used. Pin#1 also does not directly connect to the outer LV connector but may be associated with the contactors.
![](https://github.com/juancruz1953/Images/blob/main/backBMSconnector.png)
![](https://github.com/juancruz1953/Images/blob/main/AltviewbackBMSconnector.png)
``
## Connection diagram
The connection diagram is derived from the wiring in the above discussion above. Most of these wires require confirmation, although the CAN-H and CAN-L have been properly assigned.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/XPS/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/XPS/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;}
.xl64
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;}
.xl65
	{font-family:Arial, sans-serif;
	mso-font-charset:0;}
.xl66
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;}
.xl67
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:.5pt solid windowtext;}
.xl68
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl69
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl70
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl71
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl72
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl73
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl74
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl75
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl76
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl77
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl78
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl79
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl80
	{color:#C00000;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl81
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl82
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl83
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl84
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:none;}
.xl85
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl86
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	border-top:none;
	border-right:none;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl87
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl88
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:none;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl89
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:none;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl90
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl91
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl92
	{color:#1F2328;
	font-size:12.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	vertical-align:middle;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D" lang=EN-AU style='tab-interval:36pt;
word-wrap:break-word'>
<span lang=EN-GB>


  | NOTE:   LV WIRING NOT CONFIRMED YET |   |   |   |   |   |   |   |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
  |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
  | Relationship between LV   Battery connector and BMS motherboard connector |   |   |   |   |   |   |   |  
  |   | Battery |   |   | BMS   motherboard |   |   |   |   |   |   |   |   |  
  |   | Connector 4x4 |   | Connector   10x1 |   |   |   |   |   |   |   |   |  
  | Manual Start? | Pin# | Wire Colour | Signal Name | Pin# | Wire Colour | Notes/Guess |   |   |   |   |   |   |  
  |   |   |   |   | 1 | Black? | Splits to 2 lines wrapped in protective   black tape (Ground?) with lugs for contactors?
  | 12V+ constant | 1 | Red | 12V+ | 2 | Red | Definitely 12V+ |   |   |   |   |   |   |  
  |   | 1 | Red | 12V+ | 3 | Red | 12V+ split to BMS -   automatic Ignition? |   |   |   |   |  
  | ? | 2 | White | ? | 9 | Green/White |   |   |   |   |   |   |   |   |  
  | ? | 3 | Yellow | ? | 10 | Blue/White |   |   |   |   |   |   |   |   |  
  |   | 4 | empty |   | 4 | empty |   |   |   |   |   |   |   |   |  
  | Lilygo CAN-H | 5 | Pink | CAN-H | 5 | Green | Confirmed 2.85V | Resistance 63 ohms with   no current. |   |   |  
  | Lilygo CAN-L | 6 | Purple | CAN-L | 6 | Yellow | Confirmed 2.15V |   |   |   |   |   |   |  
  |   | 7 | empty |   |   |   |   |   |   |   |   |   |   |   |  
  |   | 8 | empty |   |   |   |   |   |   |   |   |   |   |   |  
  |   | 9 | empty |   |   |   |   |   |   |   |   |   |   |   |  
  |   | 10 | empty |   |   |   |   |   |   |   |   |   |   |   |  
  |   | 11 | empty |   |   |   |   |   |   |   |   |   |   |   |  
  |   | 12 | empty |   |   |   |   |   |   |   |   |   |   |   |  
  |   | 13 | empty |   |   |   |   |   |   |   |   |   |   |   |  
  | Ground | 14 | Yellow/Red | Ground | 7 | Black |   |   |   |   |   |   |   |   |  
  | Ground | 15 | Yellow/Blue | Ground | 8 | Black |   |   |   |   |   |   |   |   |  
  |   | 16 | empty |   |   |   |   |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  



</body>

</html>


## Parts list