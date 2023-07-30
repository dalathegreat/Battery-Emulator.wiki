# Kia e-Niro 64 kWh / Hyundai Kona Electric 64 kWh

## A word of caution 🔥
⚠️ The batteries manufactured by LG Chem were recalled due to fire risk. If you are using a battery from a vehicle that did not get the recall, there is a higher risk to re-use these 64kWh batteries. The recall started in 2021, so if you are using a battery from a vehicle that was crashed before 2021, there is a high probability you have an pre-recall battery. **You have been warned!**

## Specifications
* 64kWh, 98s, 352v nominal, 180Ah
* 39kWh, 90s, 324v nominal, 120Ah

## Development ongoing
The support for these 64kWh batteries are ongoing. Here are the sources used
* https://docs.google.com/spreadsheets/d/1dbOT9I-Aj7lU7yCiJDpXERjYRVOL_M1Tm2QFgmyYt4Y/htmlview?fbclid=IwAR3HZMGhDfGsOdJrbMfRUDkS8c-25cSwnZcwzIewC10mJ1gy6hf719BUBNM#
* https://docs.google.com/spreadsheets/d/1-9jZafV9eZeBUnPQo7qQHbX2-_4qZfWfRVpidoF1owA/edit#gid=660740603

Massive thanks to Lubos, Tyrel Haveman, goev1390, Peter Lord, Projectgus, JejuSoul, Heikki Jaakkola

## Wiring info
Connect the following wires
* C Pin 1 red -> 12V constant
* C Pin 2 red/white -> 12V constant
* C Pin 3 pink/red -> 12V Ign
* C Pin 7 pink/red -> 12V Ign
* C Pin 9 black -> Ground
* C Pin 11 black -> Ground
* C Pin 12 black -> Ground
* D Pin 16 red CAN H -> LilyGo CAN-H
* D Pin 15 blue CAN L -> LilyGo CAN-L
* Loop all interlock pins (D1,D4,D9,D12,C6,C8,C16,C18)
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/75923b9d-3a9f-4e5a-837e-8db2b93e1cbb)

