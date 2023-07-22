## FAQ: Nissan LEAF battery
Here are some frequently asked questions and good info on the LEAF batteries
* Remember to seat the service disconnect switch. Without this fitted, the battery will not output any voltage when contactors are closed.
* If you are using the 2011-2012 24kWh battery, you can enable INTERLOCK_REQUIRED in the software for extra safety.
* The default %-limits for battery charging (80%) and discharging (20%) is excellent for maximizing battery life. 
* Do not set the battery MAXPERCENTAGE over 93.0% , the LEAF BMS sometimes treats this percentage as an absolute max under some conditions
* On a similar note, it is not recommended to set MINPERCENTAGE under 10.0%, the LEAF BMS sometimes treats the battery as absolutely empty at this percentage level.

## Part numbers for Nissan LEAF batteries
Incase your battery is missing some wires/disconnect switches, here are the OEM part numbers and purchase links. Do note that it might be cheaper to source from your local scrapyard!
|  Product |  Purchase Link |
| :--------: | :---------: |
| Service disconnect switch (2011-2012) 2971C13NA0B |  [Ebay](https://www.ebay.com/sch/i.html?_from=R40&_nkw=2971C13NA0B&_sacat=0)   |
| Service disconnect switch (2013-2023) 297C1-3NF0A |  [Ebay](https://www.ebay.com/sch/i.html?_from=R40&_nkw=297C1-3NF0A&_sacat=0)   |
| 22pin battery connector (2011-2012) Yazaki 7283-8750-30 |  [AliExpress](https://nl.aliexpress.com/item/1005003344398420.html)   |
| 36pin battery connector (2013-2023) Yazaki 7287-1065-30 |  [AliExpress](https://nl.aliexpress.com/item/1005004180391674.html)   |
| High voltage connector 80kW 297A6-5SH1A |  [Ebay](https://www.ebay.com/sch/i.html?_from=R40&_nkw=297A65SH1A&_sacat=0)   |
| High voltage connector 6kW PTC 297A6 3NA0A |  [Ebay](https://www.ebay.com/sch/i.html?_from=R40&_nkw=297A6-3NA0A&_sacat=0)   |

## Communication cable AWG limits
22 or 36pin connector are designed with an hole of 2.1mm that would contain cable and included elastic ring for water proof seal.
AWG 22 (0.5mm2) is enough cable section for the supported Amps.

Normal cable of the above section (22AWG) have a protective rubber that is too thick (usually 2.1mm external diameter) => need to choose automotive cable that follow reduced rubber cable standard (FLRY-A or B ISO 6722) that shouldn't be thicker than 1.5/1.7mm (better 1.5) outside diameter.

Need at least 0.7/1mm thick cable (e.g. cable + wrap) to allow correct water proof e.g. no ethernet cable can be used because too thin.
Eth cable can go from 23 to 26 AWG. Normal AWG is usually 24 AWG that is rated for max 0.5A.
HV battery contactors drain continuously 0.4A each one at 12v.

BTW it's not strictly necessary to be automotive grade cable if it has enough copper diameter (0.5mm2) and outer diameter of ~1.5mm.

### NOTE about cable code
* FLRY-A Automotive low voltage cable (FL) with reduced thickness of insulation (R)
made of PVC (Y), with regularly stranded conductor (A)
* FLRY-B Automotive low voltage cable (FL) with reduced thickness of insulation (R)
made of PVC (Y), with irregularly stranded conductor (B)

## Alternative HV connectors 
Original part number for nissan leaf battery is 297A65SH1A but a cheaper alternative for battery HV connector can be found in scrapyards. Renault Zoe or Kangoo Batteries use the same connector as Leaf battery. 297A22581R is the part numbers for both car.

If you are mounting the battery indoors, you can also 3d-print a high voltage plug. This is generally not recommended, due to no IP rating, and no voltage rating. So try to source a real HV connector if possible! That said, this is a link to Pelle_C's excellent 3d-printable connector: https://gitlab.com/pelle8/3d
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/rcs800_32A.jpeg)
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/rcs800_leaf.jpeg)