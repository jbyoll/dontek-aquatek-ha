# Aquatek (Dontek) pool controller: register map

**Unofficial. Not made, checked or approved by Dontek. It may be wrong, and it may change with firmware. Use it at your own risk.**

Where it comes from: reading the Android app, version 1.12.3, and comparing with the readings of one Aquatek controller (firmware 1.17B01) with a salt chlorinator, acid doser, heat pump, jets and blower. The facts are in our own words; no app code is included. **No register was written for this map.**

**580 registers: 502 explained, 19 with a guessed meaning, 59 unknown.** That controller sends 574 of them.

Each line says how it is known:

| Mark | Meaning |
|---|---|
| CODE | seen in the app only |
| LIVE | seen in the controller's readings only |
| BOTH | in the app, and real readings fit it. "Seen" lists which values, where that matters. A few come from the captures other owners posted in issues 12 and 22; those say so |
| GUESS | not proven |

The mark is for the register, not for every value. The test controller has one single-speed pump and does not use Spa mode, solar, a second heater, a smart heater or a speed-controlled pump, so what is said about those comes from the app, apart from what other owners saw.

## Warnings

Anybody who writes to this controller moves real equipment, heats real water and doses real acid.

- **Do not assume the controller protects you.** We have not tested whether it stops a heater or doser without flow. The limits below are the app's limits, not proven for the controller.
- **NEVER** in the tables: firmware and lock codes. Do not write these at all.
- **DANGER**: starts equipment, heat or dosing, or changes what the controller believes is connected.
- **care**: changes what the pool does later by itself.
- **Upside down:** 65512, 65526 and 57683 mean ON when they are 0.
- **"R+W" means the app can write it**, not that it was tried for this map.

**Before you share a dump, blank these**, besides serial and MAC: 65289 and 65487 (lock codes), 57344-57469, 57590-57605 and 65488-65495 (names people typed), 65303 (location), 148 and 150-153 (unknown, could identify the unit).

## How to talk to it

- JSON over MQTT: `{"messageId":"read" or "write","modbusReg":n,"modbusVal":[...]}`. Registers are 16 bit, 0 to 65535.
- **Read:** `modbusVal` holds how many registers you want. **Write:** it holds the values for `modbusReg` and the ones after it.
- **Read everything:** register 1, value 1. The answer is one long list: register, value, register, value.
- A write is answered with the same `messageId` and register. The app waits up to 15 seconds and does not try again.
- The app never writes more than 15 values in one message. The controller's own limit is not known.
- The app does not poll. It reads everything when a screen opens and about 2 seconds after many writes. It also makes a few short reads: 54 x 4 after a sensor correction, 182 x 2 after a pH or ORP correction, 175 x 5 every second or two while priming.

Coding used everywhere:

| Kind | Coding |
|---|---|
| Time of day | hour x 256 + minute. Stop before start runs over midnight |
| Temperature | degrees C x 2; 255 = Off or no sensor |
| Names | 8 registers, 2 ASCII letters each, zeros at the end, written in one message |
| Corrections | never negative: an offset is added |
| Several switches in one register | read it, change one bit, write it all back |

**Output order.** Outputs are always counted the same way: sockets 1-8, valves 1-4, heater 1. For output i (0 to 12):

| | Register |
|---|---|
| Type | 65323 + i |
| Switch | 65336 + i |
| Running now | 160 + i |
| Timers on | 65362 + i |
| Timer 1 start, stop | 65375 + i, 65388 + i |
| Timer 2 start, stop | 65401 + i, 65414 + i |
| Run Once on, start, stop | 57613 + i, 57633 + i, 57653 + i |
| Name (8 registers) | 57344 + 8i |

Heater 2 is a 14th output with its own registers. The filter pump has its own Run Once at i = 17, solar at 18, the spa at 19.

## Messages and device information

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 1 | Read everything. Special: read with value 1. The answer is one long list of pairs: register, value, register, value | 1 | R |  | BOTH |
| 16 | Start marker. A full answer begins with it; the app stores device details only then | 53489 | R |  | BOTH |
| 17 | Hardware version. High byte . low byte x 10 | 515 = 2.30 | R |  | BOTH |
| 18-19 | Controller firmware. First: major (high byte), minor (low byte). Second: B number in the high byte | 273, 256 = 1.17B01 | R |  | BOTH |
| 20-21 | IO controller firmware. as 18-19 |  | R |  | BOTH |
| 22-23 | Expansion 1 firmware. as 18-19 *(with Expansion 1)* |  | R |  | BOTH |
| 24-25 | Expansion 2 firmware. as 18-19 *(with Expansion 2)* |  | R |  | BOTH |
| 26-27 | Aquachem firmware. as 18-19 *(with Aquachem)* |  | R |  | BOTH |
| 50 | Temperature inside the controller box? Half degrees. Follows the warmth of the day, up to 50 C, too hot for outside air | C x 2 | R |  | GUESS |
| 51 | Brand of the controller. Changes only picture and name in the app | 1 Aquatek, 2 Theralink/Theralux, 6 Oasis, 10 Pooltek, 11 Henden, 12 My Chilli | R |  | BOTH |
| 64 | Hours since the controller started. Counts up by one an hour without a gap over two days. That it starts at power-up is a guess | count | R |  | LIVE, meaning guessed (seen: counting) |
| 149 | Wi-Fi strength. The app uses the low byte as a signed number and keeps it between -90 and -30 | dBm, signed | R |  | BOTH |
| 312-314 | Expansion 1 / Expansion 2 / Aquachem answering. The app greys a version when the part is set as fitted but this and its partner in 315-317 are both 0 *(with that part)* | 1 = answering (exact word is a guess) | R |  | BOTH, meaning guessed |
| 315-317 | Link quality of the same three. Moves between 14 and 15; perhaps good replies out of 15 *(with that part)* | 0-15 | R |  | GUESS |
| 318-319 | Kind of Expansion 1 / 2 | 2 = Smart Heater expansion | R |  | CODE |
| 57585 | Which expansion holds the second heater contact. Bit 6 (64) is ignored. The app writes it only when restoring a template | 0 none, 1, 2 | R+W | **DANGER:** says where the second heater contact is | CODE |
| 57677 | Label number. Stored by the app, its effect not found. The app writes it only when restoring a template | 0 on the test controller | R+W |  | CODE, meaning guessed |
| 65033 | Smart Heater expansion fitted. Adds output 14 and the Smart Heater type | 1 = yes | R |  | CODE |
| 65453-65454 | Expansion 1 / Expansion 2 fitted. Sockets 3-5 / 6-8 exist. The app writes it only when restoring a template | 1 = yes | R+W | **DANGER:** says which sockets exist | BOTH |
| 65488-65495 | Name of the controller. 2 letters a register, 16 at most. Editable in the app, so not a sure sign of the brand (use 51) | text (left out) | R+W |  | BOTH |
| 65504 | Aquachem fitted. Shows all pH/ORP parts. The app writes it only when restoring a template | 1 = yes | R+W | **DANGER:** says whether the dosing unit exists | BOTH |
| 65024, 65025, 65280, 65284, 65292 | Firmware update |  |  | **NEVER write** | CODE |

## Clock, locks, guest mode

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 65296-65300 | Clock: year, month, day, hour, minute. Written as ONE message of five | year 2019 or later, month 1-12 | R+W | care | BOTH |
| 65302 | Set the time by itself | 0 / 1 | R+W |  | BOTH (seen: 1 only) |
| 65303 | Location (time zone) | 0 ACT, 1 NSW, 2 NT, 3 QLD, 4 SA, 5 TAS, 6 VIC, 7 WA, 8 NZ; in the code but not offered: 9 to 14 USA Eastern, Central, Mountain, Pacific, Alaska, Hawaii | R+W | care | CODE |
| 65304 | Daylight saving by itself. Switch hidden for NT, QLD and WA | 0 / 1 | R+W | care | BOTH (seen: 1 only) |
| 65464 | Guest mode. Leaves Home, Temperature, Control and Device; only blower, jets and Pool/Spa can be switched | 0 / 1 | R+W |  | CODE |
| 65289, 65487 | Lock codes. Blank them before sharing a dump | (left out) |  | **NEVER write** | BOTH |

## Sockets, valves, contacts

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 48 | Faults, one bit each. Bit 8 has a text but is never shown; bits 12-15 are ignored. A sensor fault shows only if that sensor is set up | bit 0 internal comms; 1 / 2 sensor 1 short / open; 3 / 4 sensor 2; 5 pump comms; 6 Expansion 1; 7 Expansion 2; 8 ambient sensor; 9 Aquachem; 10 / 11 sensor 3 | R |  | CODE |
| 160-167 | Socket 1-8: running now | 0 off, 1 on, 2 nothing set up; 3 checking and 4 override are only in the code | R |  | BOTH |
| 168-171 | Valve 1-4: on now | 0 off, 1 on, 2 nothing set up; 3 checking and 4 override are only in the code | R |  | BOTH |
| 172 | Heater 1 contact: on now. 1 while heat (or cooling) is called for | 0 off, 1 on, 2 nothing set up; 3 checking and 4 override are only in the code | R |  | BOTH |
| 185 | Heater 2 contact: on now *(second heater contact)* | 0 off, 1 on, 2 nothing set up; 3 checking and 4 override are only in the code | R |  | CODE (seen: 2 only (nothing set up)) |
| 57344-57447 | Names of outputs 1-13. 8 registers each: socket n = 57344 + 8(n-1), valve n = 57408 + 8(n-1), heater 1 = 57440. 2 ASCII letters a register, high byte first, zeros at the end. Always written as 8 in one message | text (left out) | R+W |  | BOTH |
| 57462-57469 | Name of heater 2. as above *(second heater contact)* | text | R+W |  | CODE |
| 57510 | VF Contact 2 (heater 2): type. Used only when 57585 (masked) is not 0 or 65033 = 1 *(second heater contact)* | as 65335 | R+W | **DANGER:** changes what the controller does with that output | CODE |
| 57517 | Heater 2: switch *(second heater contact)* | 0 Off, 1 On, 2 Auto | R+W | **DANGER:** starts real heating | CODE |
| 65323-65330 | Socket 1-8: type. What is plugged in | 0 None, 1 Sanitiser, 2 Filter Pump, 3 Cleaning Pump, 4 Blower, 5 Pool Light, 6 Spa Light, 7 Garden Light, 8 Water Feature, 9 Solar, 10 Other, 11 Always On, 12 Jet Pump, 13 Heating Pump (ind.), 14 UV Sanitiser | R+W | **DANGER:** changes what the controller does with that output | BOTH |
| 65331-65334 | Valve 1-4: type | 0 None, 1 Pool/Spa, 2 Solar, 3 Water Feature, 4 In Floor, 5 Feature from Solar, 6 Other, 7 Heating | R+W | **DANGER:** changes what the controller does with that output | BOTH |
| 65335 | VF Contact 1 (heater 1): type. 3 is offered only when 65033 = 1 | 0 None, 1 Gas Heater, 2 Heat Pump, 3 Smart Heater | R+W | **DANGER:** changes what the controller does with that output | BOTH |
| 65336-65343 | Socket 1-8: switch. Solar has no On; Always On and Heating Pump (ind.) have no switch | 0 Off, 1 On, 2 Auto | R+W | **DANGER:** switches real equipment | BOTH (seen: 0, 2) |
| 65344-65347 | Valve 1-4: switch. Solar: Off / Auto only. Pool/Spa and Heating have no switch | 0 Off, 1 On, 2 Auto | R+W | **DANGER:** switches real equipment | BOTH (seen: 0, 1, 2) |
| 65348 | Heater 1: switch | 0 Off, 1 On, 2 Auto | R+W | **DANGER:** starts real heating | BOTH (seen: 2) |

## Filter pump

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 92 | Pump state. Also for a single-speed pump | high byte: 0, 1 Off; 2-4 Power Up; 5 Priming; 6-8 Set Speed; 9-11 Set On; 12 Running; 13, 19 Run On; 14-16 Power Down; 17 Fault; 18 Prime Off. Low byte 0-3 = Speed 1-4, else no speed | R |  | BOTH (seen: 12 and 0 without a speed; in another owner's capture 7, 5, 12 after On, with about 3 minutes of priming) |
| 93 | Why the pump runs, one bit each. Shown only while Running; bit 0 has no name. Bit 4 is set while heater 1 needs the FILTER pump: with its own pump only for sampling and checking | 1 Sanitiser, 2 Solar, 3 Insnrg Heater, 4 Heater 1, 5 Solar Test, 6 Backwash, 7 Manual On, 8 Spa, 9 Antifreeze, 10 Filter, 11 Pump Call, 12 Heater 2, 13 Water Feature, 14 In Floor or Cleaning Pump, 15 Run Once | R |  | BOTH (seen: bits 1, 4, 10, 15; bits 7 and 8 in other owners' captures) |
| 94 | Pump last ran at. Follows the clock while it runs | hour x 256 + minute; 65535 none | R |  | BOTH |
| 57678 | Pump Call: input active time. HALF seconds | 2-240 = 1-120 s; outside that the app shows 5 s | R+W | care | CODE |
| 65430 | Pump type. Single to multi is ONE message of two values: 1 and the pump brand (the app sends brand 9 when it knows none; send the real one) | 0 Single Speed, 1 Multi Speed | R+W | **DANGER:** wrong pump protocol | BOTH (seen: 0 on the test controller; 1 in another owner's dump) |
| 65431 | Pump brand *(speed-controlled pump)* | see "Pump brands" | R+W | **DANGER:** wrong pump protocol | BOTH (seen: 11, with sensible RPM speeds, in another owner's dump) |
| 65432-65435 | Speed 1-4 in RPM. Steps of 50; limits in the brand table *(brands set in RPM)* | RPM | R+W | **DANGER:** too slow starves a heater of flow | CODE |
| 65448 | Pump Call. Lets chosen outputs start the pump | 0 / 1 | R+W | **DANGER:** decides whether an appliance brings the pump on | CODE |
| 65463 | Default speed. Send exactly ONE value: a second one would land in 65464 (Guest mode) *(speed-controlled pump)* | 0-3 = Speed 1-4 | R+W | care | CODE |
| 65477 | Pump Call: speed *(speed-controlled pump)* | 0-3 = Speed 1-4 | R+W | care | CODE |
| 65478-65481 | Speed 1-4 in percent. Steps of 5; limits in the brand table *(brands set in %)* | % | R+W | **DANGER:** too slow starves a heater of flow | CODE |
| 65485 | Speed-controlled pump: switch. On from the Home tile asks for the highest speed the pump has: 257 on a single-speed pump *(speed-controlled pump)* | 0 Off; 257 / 513 / 769 / 1025 On at Speed 1 / 2 / 3 / 4 (speed x 256 + 1); 65535 Auto; 65281 skip priming (in state 5); 65282 skip run on (in state 13) | R+W | **DANGER:** switches real equipment | BOTH (seen: 65535; 0, 257 and 1025 in other owners' captures) |
| 65524 | Pump Call: minimum run time | minutes 0-60, 0 = Off | R+W | care | CODE |
| 65525 | Pump Call: who calls, one bit each | bits 0-7 sockets 1-8, 8-11 valves 1-4, 12 / 13 heater contacts 1 / 2, 14 Spa, 15 Filter Pump (input) | R+W | **DANGER:** decides whether an appliance brings the pump on | CODE |
| 65526 | Priming, UPSIDE DOWN *(speed-controlled pump)* | 0 = priming on, 1 = off | R+W | **DANGER:** priming off can run a pump dry | CODE |

### Pump brands (65431)

A stored speed outside the limits is shown as the limit, but not changed.

| No. | Brand | Speeds | Set in | Limits |
|---|---|---|---|---|
| 1 | Theralux TVS Pro 1.0 & 1.5hp V2 | 4 | RPM | 1000 to 2850 |
| 2 | Reltech (485) | 4 | RPM | 1000 to 2850 |
| 3 | Hayward (485) | 4 | RPM | 1000 to 2850 |
| 4 | Pentair (485) | 4 | not set in the app |  |
| 5 | Insnrg Qi | 4 | RPM | 600 to 3300 |
| 6 | DAB | 4 | % | 20 to 100 |
| 7 | Theraflo TVS 1.0 & 1.5hp V1 | 3 | not set in the app |  |
| 8 | Reltech | 3 | not set in the app |  |
| 9 | Henden 3 Speed | 3 | not set in the app |  |
| 10 | Speck | 3 | not set in the app |  |
| 11 | Reltech P (485) | 4 | RPM | 1000 to 2850 |
| 12 | Oasis V Series | 4 | RPM | 1000 to 2850; NOT in this app's list, shows as None on Pump Setup |
| 13 | Pentair EM1500 | 4 | not set in the app |  |
| 14 | Theralux TVS Pro 1.25 & 1.75hp V3 | 4 | RPM | 1000 to 2850 |
| 15 | Hayward MaxFlo VS / TriStar VS | 4 | % | 20 to 100 |
| 16 | Davey VSD | 4 | % | 20 to 100 |
| 17 | Insnrg Zi | 4 | RPM | 1000 to 2850 |
| 18 | Theralux TVS Pro II 1.0 & 1.5hp V4 | 4 | RPM | 1000 to 2850 |
| 19 | Legend Ultra VS 1.0 & 1.5hp | 4 | RPM | 1000 to 2850 |
| 20 | Henden VSD 400 | 4 | % | 20 to 100 |
| 21 | Waterco Hydrostorm Eco | 3 | not set in the app |  |
| 22 | Pentair EM800 | 3 | not set in the app |  |
| 23 | Madimack Inverflow Eco | 3 | not set in the app |  |
| 24 | Madimack Inverflow Pro/Ultra | 4 | % | 30 to 100 |
| 25 | Henden 280 3 Speed | 4 (the app gives 4 in spite of the name) | RPM | 1000 to 2850 |
| 26 | Insnrg LSV | 4 | RPM | 600 to 2000 |
| 27 | Emaux E-Turbo VSP | 4 | RPM | 800 to 3400 |
| 28 | Emaux SuperPower VSP | 3 | RPM | 800 to 3400 |
| 29 | Emaux EcoFlow VSP | 4 | RPM | 800 to 3400 |
| 30 | Neptune X-Eco | 3 | not set in the app |  |
| 31 | Neptune X-Pro | 4 | % | 30 to 120 |
| 32 | Madimack Inverflow Plus | 4 | % | 30 to 100 |
| 33 | Maytronics ecoclear 900 | 3 | not set in the app |  |
| 34 | Maytronics ecoclear 1400 | 4 | RPM | 600 to 3000 |

## Filter times, timers, Run Once

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 57531 | Timers on, heater 2. Before firmware 1.15B15 heater 2 has one timer only *(second heater contact)* | bit 0 timer 1, bit 1 timer 2 | R+W | care | CODE |
| 57538 | Heater 2 timer 1 start *(second heater contact)* | hour x 256 + minute | R+W | care | CODE |
| 57545 | Heater 2 timer 1 stop *(second heater contact)* | hour x 256 + minute | R+W | care | CODE (seen: 6:00 and 22:00 in 57538 and 57545 in another owner's dump, while the water was 27.5 C) |
| 57552 | Heater 2 timer 2 start *(second heater contact)* | hour x 256 + minute | R+W | care | CODE |
| 57559 | Heater 2 timer 2 stop *(second heater contact)* | hour x 256 + minute | R+W | care | CODE |
| 57606 | Spa timer 2 *(spa enabled)* | as 65517 | R+W | care | CODE |
| 57607-57608 | Spa timer 2: start, stop *(spa enabled)* | hour x 256 + minute | R+W | care | CODE |
| 57613-57625 | Run Once on, outputs 1-13. Start, stop, then enable = 1, as three messages. The controller puts enable back to 0 at the stop time | 0 / 1 | R+W | **DANGER:** switches real equipment | BOTH |
| 57626 | Run Once on, heater 2 *(second heater contact)* | 0 / 1 | R+W | **DANGER:** switches real equipment | CODE |
| 57630 | Run Once on, filter pump. Keep the high byte when switching | low 4 bits 1 = on, 0 = off; high byte = speed 0-3, or 255 for a single-speed pump (65280 off, 65281 on) | R+W | **DANGER:** switches real equipment | BOTH |
| 57631 | Run Once on, solar. 15 minutes at most in the app *(solar)* | 0 / 1 | R+W | **DANGER:** switches real equipment | CODE |
| 57632 | Run Once on, spa *(spa enabled)* | 0 / 1 | R+W | **DANGER:** switches real equipment | CODE |
| 57633-57645 | Run Once start, outputs 1-13. From the PHONE's clock | hour x 256 + minute | R+W | care | BOTH |
| 57646 | Run Once start, heater 2 *(second heater contact)* | hour x 256 + minute | R+W | care | CODE |
| 57650 | Run Once start, filter pump | hour x 256 + minute | R+W | care | BOTH |
| 57651 | Run Once start, solar *(solar)* | hour x 256 + minute | R+W | care | CODE |
| 57652 | Run Once start, spa *(spa enabled)* | hour x 256 + minute | R+W | care | CODE |
| 57653-57665 | Run Once stop, outputs 1-13 | hour x 256 + minute | R+W | care | BOTH |
| 57666 | Run Once stop, heater 2 *(second heater contact)* | hour x 256 + minute | R+W | care | CODE |
| 57670 | Run Once stop, filter pump | hour x 256 + minute | R+W | care | BOTH |
| 57671 | Run Once stop, solar *(solar)* | hour x 256 + minute | R+W | care | CODE |
| 57672 | Run Once stop, spa *(spa enabled)* | hour x 256 + minute | R+W | care | CODE |
| 65318 | Filter Times on, one bit each. The app rewrites the whole register | bits 0-3 = Filter Time 1-4 | R+W | care | BOTH |
| 65319-65322 | Filter Time 1 start, stop; Filter Time 2 start, stop | hour x 256 + minute | R+W | care | BOTH |
| 65362-65374 | Timers on, outputs 1-13. One register per output (sockets 1-8, valves 1-4, heater 1) | bit 0 timer 1, bit 1 timer 2 | R+W | care | BOTH (seen: 2 on one output) |
| 65375-65387 | Timer 1 start, outputs 1-13 | hour x 256 + minute | R+W | care | BOTH |
| 65388-65400 | Timer 1 stop, outputs 1-13 | hour x 256 + minute | R+W | care | BOTH |
| 65401-65413 | Timer 2 start, outputs 1-13 | hour x 256 + minute | R+W | care | BOTH |
| 65414-65426 | Timer 2 stop, outputs 1-13 | hour x 256 + minute | R+W | care | BOTH |
| 65465 | Heater 1's only timer on. Old firmware; newer uses output 13 of the table *(firmware before 1.15B15)* | 0 / 1 | R+W | care | CODE |
| 65466-65467 | Heater 1's only timer: start, stop. On newer firmware they equal timer 1 of output 13 (issue 36 saw them follow it) *(firmware before 1.15B15)* | hour x 256 + minute | R+W | care | BOTH |
| 65469-65472 | Filter Time 3 start, stop; Filter Time 4 start, stop | hour x 256 + minute | R+W | care | BOTH |
| 65473-65476 | Filter Time 1-4: speed *(speed-controlled pump)* | 0-3 = Speed 1-4 | R+W | care | CODE |
| 65517 | Spa timer 1 *(spa enabled)* | bit 0 = on; bit 8 set = NO heating in this timer | R+W | care | CODE |
| 65518-65519 | Spa timer 1: start, stop *(spa enabled)* | hour x 256 + minute | R+W | care | CODE |

## Temperatures and heaters

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 54 | Roof temperature | C x 2; 255 = no sensor | R |  | CODE (seen: 255 only, no roof sensor) |
| 55 | Pool temperature. Used by the app when 57 is 0 or 255 | C x 2; 255 = no sensor | R |  | BOTH |
| 56 | Roof temperature, copy of 54. Said to mirror 54 (public table). Never read by the app | C x 2; 255 = no sensor | R |  | GUESS (seen: 255 only) |
| 57 | Pool temperature, first choice of the app. Always equal to 55 | C x 2; 255 = no sensor | R |  | BOTH |
| 79 | Pool temperature, copy of 55. Never read by the app | C x 2; 255 = no sensor | R |  | LIVE |
| 80 | Roof temperature, copy. Never read by the app; 0 without a roof sensor | C x 2 | R |  | GUESS |
| 81 | Heater 1 state. Shown as Off when the switch 65348 is 0, except state 5 | 1 Waiting, 2 Sampling, 3 Checking, 4 Heating, 5 Run On, 6 Limit, 7 Stopping, 8 Fault, 9 Waiting (Solar Priority), 10 Chilling, 11 Off in Pool, 12 Off in Spa, other Off | R |  | BOTH (seen: 1 to 6; 5 lasted the minutes set in 65451; 6 came with water 3.5 C over target) |
| 184 | Heater 2 state. Shown as Off when 57517 is 0, except state 5 *(second heater contact)* | 1 Waiting, 2 Sampling, 3 Checking, 4 Heating, 5 Run On, 6 Limit, 7 Stopping, 8 Fault, 9 Waiting (Solar Priority), 10 Chilling, 11 Off in Pool, 12 Off in Spa, other Off | R |  | BOTH (seen: 11 in Pool and 12 in Spa, with no second heater) |
| 186 | Water temperature (third kind of sensor). Where the sensor sits is a guess: heater line | C x 2; 255 = no sensor | R |  | CODE |
| 192-193 | Smart Heater state, as primary / secondary *(Smart Heater expansion)* | 0 Unknown, 1 Fault, 2 Start Requested, 3 Start Confirmed, 4 Stop Requested, 5 Stop Confirmed | R |  | CODE |
| 310 | Smart Heater fault code. Home shows it only when the heater state (81 or 184) is 8, that heater is of type 3 and 65026 gives the smart heater to it *(Smart Heater expansion)* | 65535 = no error; see "Smart heater faults". Reads 256 on a controller without a smart heater, so "not 65535" alone is not a fault | R |  | CODE (seen: 256 on three controllers, not in the app's list) |
| 57566 | Heater 2 heats which water (heat pump, smart heater) *(second heater contact)* | 0 Off, 2 Pool and Spa, 3 Pool only, 4 Spa only; without a spa only 0 or 3. 1 is never offered but is treated as 2 | R+W | care | CODE |
| 57567 | Heater 2 heats which water (gas) *(second heater contact)* | 0 Off, 2 Pool and Spa, 3 Pool only, 4 Spa only; without a spa only 0 or 3. 1 is never offered but is treated as 2 | R+W | care | CODE |
| 57568 | Heater 2 cool down time *(second heater contact)* | minutes 0-30, 0 Off | R+W | **DANGER:** too short can harm a heater | CODE |
| 57569 | Heater 2: Chilling *(heat pump or smart heater)* | 0 / 1 | R+W | **DANGER:** turns heating into cooling and changes the target range | CODE |
| 57570 | Heater 2: Sanitiser switch. as 65501 *(second heater contact)* | 0 / 1 | R+W | care | CODE |
| 57571 | Heater 2: filter pump speed. Shown unless 57574 = 2 *(speed-controlled pump)* | 0-3 = Speed 1-4 | R+W | **DANGER:** too slow starves the heater of flow | CODE |
| 57572 | Heater 2: Solar Priority *(solar)* | 0 / 1 | R+W | care | CODE |
| 57573 | Heater 2: the same *(solar)* | 40-140 in steps of 2 = 20-70 C | R+W | care | CODE |
| 57574 | Heater 2: pump type and sensor place in one *(second heater contact)* | 0 Filter Pump; 1 own Heating Pump, sensor in Filter Line; 2 own Heating Pump, sensor in Heater Line | R+W | **DANGER:** wrong pump = heat without flow | CODE |
| 57575 | Heater 2 target, pool *(second heater contact)* | as 65447 | R+W | **DANGER:** real heating; a wrong target can make the water dangerously hot | CODE |
| 57576 | Heater 2 target, spa *(second heater contact)* | 40-80, 255 Off | R+W | **DANGER:** real heating; a wrong target can make the water dangerously hot | CODE |
| 57577 | Heater 2: Boost (Party Mode). Heater 2 takes heater 1's target *(second heater contact)* | 0 / 1 | R+W | **DANGER:** real heating; a wrong target can make the water dangerously hot | CODE |
| 57578 | Heater 2: Track Heater 1 (Setback) *(second heater contact)* | 0 / 1 | R+W | care | CODE |
| 57579 | Setback: how far under heater 1. The slider is reversed, the register is not; result never under 20 C *(second heater contact)* | 0-30 half degrees = 0 to 15 C under | R+W | care | CODE |
| 57580 | Kind of sensor 3 *(second heater or smart board)* | 0 None, 1 Pool, 2 Roof, 3 Water | R+W | **DANGER:** a wrong sensor or correction heats to a false temperature | CODE |
| 57581 | Correction of sensor 3 *(second heater or smart board)* | as 65316 | R+W | **DANGER:** a wrong sensor or correction heats to a false temperature | CODE |
| 57582 | Heater 1: sensor used. Shown only with two fitting sensors | 0 Pool, 1 Water | R+W | **DANGER:** a wrong sensor or correction heats to a false temperature | CODE |
| 57583 | Heater 2: sensor used *(second heater contact)* | 0 Pool, 1 Water | R+W | **DANGER:** a wrong sensor or correction heats to a false temperature | CODE |
| 57586 | Heater 1: Hydrotherapy. Only with Chilling; target range becomes 2-20 C *(heat pump or smart heater)* | 0 / 1 | R+W | **DANGER:** turns heating into cooling and changes the target range | CODE |
| 57587 | Heater 2: Hydrotherapy *(heat pump or smart heater)* | 0 / 1 | R+W | **DANGER:** turns heating into cooling and changes the target range | CODE |
| 65026 | Smart Heater: used as *(Smart Heater expansion)* | 0 Not Used, 1 Primary, 2 Secondary | R+W | care | CODE |
| 65027-65028 | Smart Heater: use its own sensor, as primary / secondary *(Smart Heater expansion)* | 0 / 1 | R+W | **DANGER:** a wrong sensor or correction heats to a false temperature | CODE |
| 65031 | Smart Heater: make *(Smart Heater expansion)* | 0 Auto, 1 None, 2 Theralux, 3 Aquark, 4 Oasis, 5 Rheem | R+W | **DANGER:** wrong heater protocol | CODE |
| 65314-65315 | Kind of sensor 1 and 2 | 0 None, 1 Pool, 2 Roof, 3 Water (offered only with a second heater contact or a Smart Heater expansion) | R+W | **DANGER:** a wrong sensor or correction heats to a false temperature | BOTH |
| 65316-65317 | Correction of sensor 1 and 2. Not for roof | 5-25: degrees = (v - 15) / 2, so -5 to +5 C | R+W | **DANGER:** a wrong sensor or correction heats to a false temperature | BOTH (seen: 15 and 17) |
| 65441 | Heater 1 target, spa | 40-80, 255 Off | R+W | **DANGER:** real heating; a wrong target can make the water dangerously hot | BOTH |
| 65447 | Heater 1 target, pool | C x 2: 40-80 (20-40 C), 255 Off; with Hydrotherapy 4-40 (2-20 C) | R+W | **DANGER:** real heating; a wrong target can make the water dangerously hot | BOTH |
| 65449 | Heater 1 heats which water (heat pump, smart heater) | 0 Off, 2 Pool and Spa, 3 Pool only, 4 Spa only; without a spa only 0 or 3. 1 is never offered but is treated as 2 | R+W | care | BOTH |
| 65450 | Heater 1 heats which water (gas) | 0 Off, 2 Pool and Spa, 3 Pool only, 4 Spa only; without a spa only 0 or 3. 1 is never offered but is treated as 2 | R+W | care | CODE |
| 65451 | Heater 1 cool down time. Pump runs on after heating | minutes 0-30, 0 Off | R+W | **DANGER:** too short can harm a heater | BOTH |
| 65462 | Heater 1: filter pump speed. Shown unless 65499 = 2 *(speed-controlled pump)* | 0-3 = Speed 1-4 | R+W | **DANGER:** too slow starves the heater of flow | CODE |
| 65499 | Heater 1: pump type and sensor place in one. Two lists on screen, one register | 0 Filter Pump; 1 own Heating Pump, sensor in Filter Line; 2 own Heating Pump, sensor in Heater Line | R+W | **DANGER:** wrong pump = heat without flow | BOTH (seen: 1: the heater's own pump ran while the filter pump was off) |
| 65500 | Heater 1: Run till Heated (or Cooled). Stops at the target instead of holding it | 0 / 1 | R+W | care | CODE |
| 65501 | Heater 1: Sanitiser switch. Exact effect not explained by the app | 0 / 1 | R+W | care | CODE |
| 65506 | Heater 1: lowest roof temperature for solar priority *(solar)* | 40-140 in steps of 2 = 20-70 C | R+W | care | CODE |
| 65507 | Heater 1: Solar Priority *(solar)* | 0 / 1 | R+W | care | CODE |
| 65523 | Heater 1: Chilling *(heat pump or smart heater)* | 0 / 1 | R+W | **DANGER:** turns heating into cooling and changes the target range | CODE |

### Smart heater faults (310)

About 160 codes, grouped here by meaning. All CODE, no smart heater to test with. The heater's own manual is the better guide to what to do.

| Fault | Codes |
|---|---|
| No water flow, or too little | 521, 771, 774, 1033, 1043 |
| Inlet and outlet water too far apart | 1038, 1304-1315 |
| Gas pressure too high | 519, 769, 1031, 1041 |
| Gas pressure too low | 518, 770, 1032, 1042 |
| Pressure sensor | 1070 |
| Water sensor, inlet | 512, 785, 1024 |
| Water sensor, outlet | 513, 786, 1025 |
| Outside air sensor | 520, 791, 1026 |
| Coil, gas or heat sink sensor | 525, 526, 529, 542, 787, 788, 789, 790, 792, 1027, 1028, 1029, 1059 |
| Outlet water outside its range, or too hot | 775, 1316 |
| Outside air too cold or outside its range | 516, 779 |
| Gas, coil or heater too hot or too cold | 514, 515, 517, 524, 776, 778, 1037, 1045 |
| Frost protection, or defrosting (often not a fault) | 522, 781, 1034, 1035, 1036, 1039, 1044, 1072, 1073 |
| Compressor | 535, 803, 804, 1030, 1040, 1049, 1292-1303 |
| Fan | 536, 809, 1069, 1074, 1075, 1076, 1077 |
| Mains supply or internal voltage | 534, 538, 540, 772, 773, 811, 1050, 1053, 1054, 1055, 1056, 1060 |
| Current too high, or its measurement | 527, 541, 793, 805, 807, 810, 1051, 1064, 1066, 1071 |
| Power electronics: module, drive or overheating | 528, 532, 533, 537, 543, 801, 802, 806, 808, 1046, 1048, 1052, 1057, 1061, 1062, 1063, 1065, 1068 |
| Boards not talking to each other | 530, 539, 784, 1047, 1058 |
| Software or memory | 523, 531, 794, 1067 |
| Numbered probe alarm, 1 to 12 | 1280-1291 |
| Code only, no explanation in the app | 768, 777, 800 |
| Trouble with the link itself | 65533, 65534 |
| No error | 65535 |

## Solar

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 75 | Solar state *(solar)* | 1 Inactive, 2 Waiting, 3 Sampling, 4 Checking, 5 Active, 6 Limit, 7 Active (Winter Mode), 8 Antifreeze, other Off | R |  | CODE |
| 57584 | Solar: pump type *(solar)* | 0 Filter Pump, 1 Heating Pump (ind.) | R+W | **DANGER:** wrong pump = no flow through solar | CODE |
| 57588 | Solar: Antifreeze. The only frost protection in the app *(solar)* | 0 / 1 | R+W | **DANGER:** off can let pipes freeze | CODE |
| 57589 | Solar: Antifreeze below *(solar)* | 0-10 half degrees = 0-5 C | R+W | **DANGER:** too low can let pipes freeze | CODE |
| 57609 | Solar: sensor used *(solar)* | 0 Pool, 1 Water | R+W | **DANGER:** a wrong sensor or correction heats to a false temperature | CODE |
| 57674 | Solar: Force Run On. Only the name is in the app *(solar)* | 0 / 1 | R+W | care | CODE |
| 57675 | Solar: start difference. If both are moved, one message of two values from this register *(solar)* | half degrees. The slider sends 16-40 (8-20 C). A stored 12-40 is accepted; anything else shows as 16 (8 C); less than 8 above the stop value shows as stop + 8 | R+W | care | CODE |
| 57676 | Solar: stop difference. At least 4 C under the start *(solar)* | 8-32 half degrees = 4-16 C; anything else shows as 8 (4 C) | R+W | care | CODE |
| 65436 | Solar master. 0 makes the app show solar as Off; no screen writes it *(solar)* | 0 / 1 | R+W | care | CODE |
| 65437 | Solar type *(solar)* | 0 None, 1 Separate, 2 Valve, 3 Boosted | R+W | **DANGER:** wrong type = wrong pump or valve | CODE |
| 65438 | Solar target *(solar)* | 40-80 = 20-40 C, 255 Off | R+W | **DANGER:** real heating; a wrong target can make the water dangerously hot | CODE |
| 65439 | Solar: pump speed *(solar and speed-controlled pump)* | 0-3 = Speed 1-4 | R+W | **DANGER:** too slow starves solar of flow | CODE |
| 65440 | Solar: start time. Shown for type Separate *(solar)* | hour x 256 + minute | R+W | care | CODE |
| 65496 | Solar: end time? No screen shows it, but it sits with the start time: the app's demo data pairs 65440 with 19:00 in this register *(solar)* | hour x 256 + minute | R+W | care | GUESS (seen: 19:01 on the test controller and in two other owners' dumps) |
| 65498 | Solar: sensor place *(solar)* | 0 Filter Line, 1 Solar Line, 2 Heater Line (offered only with a Heating Pump (ind.) socket) | R+W | care | CODE |
| 65505 | Solar: Winter Mode *(solar)* | 0 / 1 | R+W | care | CODE |

## Chemistry and sanitiser

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 84 | Chemistry state *(with Aquachem)* | 0 Init, 1 Test Sensors, 2 Idle, 3 Waiting, 4 Check Level, 5 Take Reading, 6 Settle, 7 Regulate, 8 Regulate Wait, 9 Stop, 10 Limit, 11 Outside Timer | R |  | BOTH (seen: 2, 5, 8) |
| 85 | Taking a reading now. 1 exactly while 84 = 5, in 1,475 looks over two days *(with Aquachem)* | 0 / 1 | R |  | LIVE (seen: 0, 1) |
| 173 | pH, last settled reading. Updated only while 84 = 5 (Take Reading) or as that state ends *(with Aquachem)* | pH x 10; 252, 253 no reading; 254 over 8.5; 255 under 5.5 | R |  | BOTH |
| 174 | ORP, last settled reading. Updated only while 84 = 5 (Take Reading) or as that state ends *(with Aquachem)* | mV / 10; 252, 253 no reading; 254 over 800; 255 under 300 | R |  | BOTH |
| 175 | Last acid dose *(with Aquachem)* | hour x 256 + minute; 65535 none | R |  | BOTH (seen: moved with 13 doses) |
| 176 | Last chlorine dose *(with Aquachem)* | hour x 256 + minute; 65535 none | R |  | CODE (seen: 65535 only) |
| 178 | Acid doser state *(with Aquachem)* | 1 Priming, 2 Active, 3 Limit, else Waiting | R |  | BOTH (seen: 0, 2) |
| 179 | Chlorine doser state *(with Aquachem)* | 1 Priming, 2 Active, 3 Limit, else Waiting | R |  | CODE (seen: 0 only) |
| 180 | pH word *(with Aquachem)* | 1 Low, 2 High, 3 OK; else the app compares with the target | R |  | BOTH (seen: 1, 2, 3) |
| 181 | ORP word *(with Aquachem)* | 1 Low, 2 High, 3 OK | R |  | BOTH (seen: 1 only) |
| 182 | pH right now. Moves at once; not a plain copy of 173 *(with Aquachem)* | as 173 | R |  | BOTH |
| 183 | ORP right now. Moves at once; not a plain copy of 174 *(with Aquachem)* | as 174 | R |  | BOTH |
| 194 | Acid dose flag. Not shown by the app *(with Aquachem)* | 0 at rest, 1 around a dose; 2 while acid dosing is off (seen by another owner, issue 36) | R |  | LIVE, meaning guessed (seen: 0, 1; 2 in two other owners' dumps with dosing off) |
| 195 | Chlorine dose flag. Likely twin of 194; 2 with chlorine dosing off *(with Aquachem)* | as 194 | R |  | GUESS |
| 300 | Acid dosing allowance left. Falls with each dose, by more for a larger pool size (20 at 40,000 L, 28 at 55,000 L). Starts again when the pool size is changed. That it counts seconds is a guess *(with Aquachem)* | 2700 when full, on the test controller | R |  | LIVE, meaning guessed (seen: 2700 down to 2500; 65535 on a controller without Aquachem) |
| 301 | Chlorine dosing allowance left. Likely twin of 300 *(with Aquachem)* | 10800 on the test controller | R |  | GUESS (seen: 10800; 65535 without Aquachem) |
| 57681 | Sanitiser duty cycle. Hidden while ORP control works | 10-100 % in steps of 5; 255 Off | R+W | **DANGER:** changes chemical dosing | BOTH |
| 65502 | ORP target in use. Slider steps 10 mV. The controller ignored 400 and 800 mV *(with Aquachem)* | mV / 10, 55-75 | R+W | **DANGER:** changes chemical dosing | BOTH |
| 65503 | pH target in use. Slider steps 0.1 *(with Aquachem)* | pH x 10, 70-80 | R+W | **DANGER:** changes chemical dosing | BOTH |
| 65508 | pH sensor on. Off: the app also writes 65515 = 0. On does not bring dosing back *(with Aquachem)* | 0 / 1 | R+W | **DANGER:** changes chemical dosing | BOTH |
| 65509 | ORP sensor on. Then ORP runs the sanitiser and the duty cycle is hidden *(with Aquachem)* | 0 / 1 | R+W | **DANGER:** changes chemical dosing | BOTH |
| 65510 | Pool size. Sets the size of each dose; changing it restarts the dosing allowance (300) *(with Aquachem)* | litres / 5000 - 1: 1 = 10,000 L to 19 = 100,000 L | R+W | **DANGER:** changes the size of every dose | BOTH |
| 65511 | Spa size. Shown when the spa is enabled *(with Aquachem)* | 1-11 = 1000, 1500, 2000, 2500, 3000, 4000, 5000, 6000, 7000, 8000, 9000 L | R+W | **DANGER:** changes the size of every dose | CODE |
| 65512 | Probe settle time, UPSIDE DOWN *(with Aquachem)* | 0 = on, 1 = off | R+W | **DANGER:** with settle time off a dose may follow an unsettled reading | CODE (seen: 1 only) |
| 65513 | pH correction *(with Aquachem)* | (v - 30) / 10; 15-45 = -1.5 to +1.5 | R+W | **DANGER:** a wrong correction means wrong dosing | BOTH |
| 65514 | ORP correction *(with Aquachem)* | (v - 30) x 10 mV; 15-45 = -150 to +150 | R+W | **DANGER:** a wrong correction means wrong dosing | BOTH |
| 65515 | Dosing. No chlorine-only value *(with Aquachem)* | 0 none, 1 acid, 2 acid and liquid chlorine | R+W | **DANGER:** changes chemical dosing | BOTH |
| 65516 | Prime a doser. PUMPS CHEMICAL AT ONCE. Back to 0 by itself after about 10 s; no stop in the app. The app allows it only when 178 and 179 are 0 or 3 *(with Aquachem)* | 1 acid, 2 chlorine | R+W | **DANGER:** pumps acid or chlorine at once | CODE |
| 65520 | pH target, installer's. Centre of the owner's slider: 0.2 either side *(with Aquachem)* | pH x 10, 70-80 | R+W | **DANGER:** changes chemical dosing | BOTH |
| 65521 | ORP target, installer's. Centre of the owner's slider: 20 mV either side *(with Aquachem)* | mV / 10, 55-75 | R+W | **DANGER:** changes chemical dosing | BOTH |

## Lights

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 57610-57612 | Setup or Brightness, 1st / 2nd / 3rd light. Only brands 3 and 6. What the light then does is not in the app *(light brands 3 and 6)* | 0 idle, 1 Setup, 2 Brightness | R+W |  | CODE (seen: 57610 goes to 1 for about 8 s after a colour change, together with 65427 (issue 22)) |
| 65349-65356 | Light on socket 1-8: brand and colour. One write per colour; a new brand starts at colour 0 | brand x 256 + colour, see "Light brands" | R+W |  | BOTH |
| 65427-65428 | Sync, 1st / 2nd LIGHT (not socket). Counts lights, not sockets | write 1 to start; reads 1 while busy | R+W |  | CODE (seen: 65427 goes to 1 for about 8 s after a colour change (issue 22)) |
| 65446 | Light colour while the spa is on. The app changes only the low byte *(spa enabled)* | brand x 256 + colour; unknown brand = Not Used | R+W |  | CODE |
| 65468 | Sync, 3rd light | as 65427 | R+W |  | CODE |
| 65522 | Link Lights. Switch always hidden in this version | 0 / 1 | R+W |  | CODE |

### Light brands (high byte)

| No. | Brand | Colours (low byte) |
|---|---|---|
| 0 | Single Colour | no row of colours |
| 1 | Astral Pool | 0 Blue, 1 Magenta, 2 Red, 3 Orange, 4 Green, 5 Aqua, 6 White, 7 Custom 1, 8 Custom 2, 9 Rainbow, 10 Ocean, 11 Disco |
| 2 | Aquaquip | 0 Pure Red, 1 Deep Orange, 2 Pure Green, 3 Emerald, 4 Digital Blue, 5 Indigo, 6 Magenta, 7 Yellow, 8 Cyan, 9 RGB White, 10 Pink, 11 Pastel Green, 12 Pastel Blue, 13 Mauve, 14 Lime Green, 15 Baby Blue |
| 3 | Aquaquip Instatouch | 0 Blue, 1 Aqua, 2 Green, 3 Gold, 4 Magenta, 5 Red, 6 White, 7 Seaside, 8 Slow Scroll, 9 Fast Scroll, 10 Fireworks, 11 Disco, 12 Flash |
| 4 | Spa Electrics | 0 Blue, 1 Magenta, 2 Red, 3 Lime, 4 Green, 5 Aqua, 6 Daylight White, 7 Warm White, 8 Slow Colour Blend, 9 Fast Colour Change |
| 5 | Aquatight | 0 Season Transition, 1 Daybreak Transition, 2 Neutral White, 3 Rainbow, 4 River of Colours, 5 Disco, 6 Four Seasons, 7 Party, 8 Sun White, 9 Red, 10 Lush Green, 11 Storm Blue, 12 Sky Blue, 13 Sunset Amber, 14 Violet, 15 Storm Transition |
| 6 | Spa Electrics Multi-Plus | 0 Blue, 1 Magenta, 2 Red, 3 Lime, 4 Green, 5 Aqua, 6 White, 7 Oceanic Views, 8 Transcendence, 9 Outback Australia, 10 Spring Equinox |
| 7 | Mod-Lite (S.R. Smith) | 0 Slow Colour Change, 1 White, 2 Blue, 3 Green, 4 Red, 5 Amber, 6 Magenta, 7 Fast Colour Change |
| 8 | Jandy | 0 Alpine White, 1 Sky Blue, 2 Cobalt Blue, 3 Caribbean Blue, 4 Spring Green, 5 Emerald Green, 6 Emerald Rose, 7 Magenta, 8 Violet, 9 Slow Colour Splash, 10 Fast Colour Splash, 11 America the Beautiful, 12 Fat Tuesday, 13 Disco Tech |
| 9 | LED Pro | named in the code with Jandy's colours, but not in the picker and refused by the colour check: not usable in this version |
| 10 | Aquatight Supa Nova | 0 Green, 1 Blue, 2 Red & Green, 3 Red & Blue, 4 Green & Blue, 5 Red, Green & Blue, 6 Red, Green & Blue (Fade), 7 Red (Green & Blue Fade), 8 Green (Red & Blue Fade), 9 Blue (Red & Green Fade), 10 Combo Fade, 11 Red & Green (Blue Fade), 12 Red & Blue (Green Fade), 13 Green & Blue (Red Fade), 14 Multiple Flash, 15 Multiple Fade |
| 11 | Waterco Britestream (not offered in this version) | 0 White, 1 Slow Changing Colours, 2 Fast Changing Colours, 3 Blue, 4 Magenta, 5 Red, 6 Yellow-Green (Gold), 7 Green, 8 Aqua |
| 12 | Pentair GloBrite | 0 SAm Mode, 1 Party Mode, 2 Romance Mode, 3 Caribbean Mode, 4 American Mode, 5 California Sunset Mode, 6 Royal Mode, 7 Blue, 8 Green, 9 Red, 10 White, 11 Magenta, 12 Hold, 13 Recall |
| 13 | PAL Evenglow | 0 Deep Blue, 1 Aqua/Teal, 2 Emerald Green, 3 White 4000k, 4 Soft Violet, 5 SunLover Sunset, 6 Northern Lights, 7 Candela, 8 Enchanted Forest, 9 Lunar Wonder, 10 Romance, 11 Halloween, 12 Symphony |

The app shows three lights at most: the first three sockets of type 5 or 6. Registers 65427, 65428, 65468 and 57610-57612 follow that order, not the socket number.

## Spa and water feature

| Register | What | Values |  | Risk | Proof |
|---|---|---|---|---|---|
| 187 | What put it in Spa. Meaning guessed from the two icons *(spa enabled)* | 34 clock icon (timer?), 51 switch icon (button or input?), else nothing | R |  | CODE, meaning guessed |
| 320 | A countdown is running? 1 while 321 counts down, else 0. Asked for by Filter Times and Spa Setup, shown nowhere | 0 / 1 | R |  | LIVE, meaning guessed (seen: 0 on the test controller; 0 and 1 in another owner's capture) |
| 321 | Seconds left of that countdown. In another owner's capture it fell by one a second, became 1799 when the pool went to Spa, and 0 when it went back. What it times is not known | seconds | R |  | LIVE, meaning guessed (seen: 0 on the test controller; 0 to 1799 in the capture) |
| 57590-57597 | Name for Pool | text | R+W |  | CODE |
| 57598-57605 | Name for Spa | text | R+W |  | CODE |
| 57673 | Blower and jet pump timeout. No length in the app *(spa enabled)* | 0 / 1 | R+W | care | CODE |
| 57683 | Spa uses the filter pump, UPSIDE DOWN. Row always hidden in this version; the app also writes 65444 = 0 and clears bit 8 of 65517 and 57606 *(spa enabled)* | 0 = uses it, 1 = does not | R+W | care | CODE |
| 65313 | Pool / Spa now. One write; valves, heater and speed are left to the controller *(spa enabled)* | 0 Pool, 1 Spa | R+W | **DANGER:** moves valves, heater and pump; people may be in the water | BOTH (seen: 0 on the test controller; 0 and 1 in another owner's capture) |
| 65442 | Blower comes on with the spa *(spa enabled)* | 0 / 1 | R+W | care | CODE |
| 65443 | ... how far under the spa target *(spa enabled)* | half degrees 2-20 = 1-10 C | R+W | care | CODE |
| 65444 | Spa: sanitiser *(spa enabled)* | 0 / 1 | R+W | **DANGER:** changes chemical dosing | CODE |
| 65445 | Spa: sanitiser duty cycle *(spa enabled)* | 10-100 % in steps of 5 | R+W | **DANGER:** changes chemical dosing | CODE |
| 65452 | Water feature: made of. Shown only with a Water Feature socket or valve *(water feature)* | 0 None, 1 Pump, 2 Valve, 3 Pump and Valve | R+W | care | CODE |
| 65459 | Spa: pump speed *(spa and speed-controlled pump)* | 0-3 = Speed 1-4 | R+W | care | CODE |
| 65460 | Jet pump comes on with the spa *(spa enabled)* | 0 / 1 | R+W | care | CODE |
| 65461 | Water feature: pump speed. Shown when 65452 = 2 *(speed-controlled pump)* | 0-3 = Speed 1-4 | R+W | care | CODE |
| 65482 | Spa enabled. Off hides every spa setting and the Pool/Spa buttons | 0 / 1 | R+W | care | BOTH (seen: 0 on the test controller; 1 in another owner's capture) |
| 65486 | When they come on *(spa enabled)* | 0 Always, 1 At Temperature | R+W | care | CODE |
| 65497 | Spa timeout *(spa enabled)* | hours 1-24, 0 Off | R+W | **DANGER:** off keeps the spa running | CODE |

## Seen, meaning unknown

**Do not write any of these.** Ideas are welcome.

| Register | What is known | Value | Proof |
|---|---|---|---|
| 49 |  | 0 | LIVE |
| 76-77 |  | 0 | LIVE |
| 78 | never moved | differs between controllers | LIVE |
| 82 | Home asks for it, uses it nowhere | 65535 | LIVE |
| 83 | Named in the app, not sent by this controller. Kept in one group with the Aquachem registers 26, 27, 84, 85 | never seen | CODE |
| 86 | Kept by the app in one group with the Aquachem registers 26, 27, 84, 85 | 0 | LIVE |
| 148 | Never moved | (left out) | LIVE |
| 150-153 | Never moved; differs between controllers, could identify the unit | (left out) | LIVE |
| 154-156 | Read by the app, shown nowhere |  | CODE |
| 177 |  | 255 | LIVE |
| 188-191 | Read by the app, shown nowhere |  | CODE |
| 196-197 |  | 0 | LIVE |
| 302-306 | Asked for by the Smart Heater tab, shown nowhere | 0; 306 reads 255 | LIVE |
| 322 | Asked for by the Smart Heater tab | 255 | LIVE |
| 323 | Moves by itself (68 to 70). Public pull request 1 also saw it move | about 69 | LIVE |
| 324 |  | 51 one day, 46 the next | LIVE |
| 40993 | written only by a template restore | differs between controllers | LIVE |
| 40994 | written only by a template restore; same number as 65290 and 65455 | 186 | LIVE |
| 57524 | By its place the light register of output 14 (guess) | 0 | LIVE |
| 57679-57680 | written only by a template restore | 0 | LIVE |
| 57682 | written only by a template restore | 0 | LIVE |
| 65029-65030 | Named in the app, not sent by this controller. Asked for by the Smart Heater tab | never seen | CODE |
| 65032 | Asked for by the Smart Heater tab | 0 | LIVE |
| 65282-65283 |  | 0, 1 | LIVE |
| 65285 |  | 7 | LIVE |
| 65290 |  | 186, same as 40994 and 65455 | LIVE |
| 65294-65295 | never moved | differs between controllers | LIVE |
| 65301 | never moved; beside the clock but not the seconds | differs between controllers | LIVE |
| 65312 | written only by a template restore | 2 | LIVE |
| 65357-65361 | Places of outputs 9-13 in the light table; no light there | 0 | LIVE |
| 65429 | Asked for by Pump Setup, used nowhere | 0 | LIVE |
| 65455-65456 | written only by a template restore | 65455 reads 186; 65456 differs between controllers | LIVE |
| 65457-65458 | written only by a template restore | 0 | LIVE |
| 65483-65484 | Left out of templates | 0 | LIVE |

## Order of messages

1. **Run Once on:** start, stop, then enable = 1, as three messages. **Off:** enable = 0 only. A new length rewrites start and stop from now.
2. **Clock:** five values in one message from 65296.
3. **Single to multi-speed pump (DANGER):** one message at 65430 with two values, 1 and the brand. Back: 65430 = 0.
4. **Acid dosing (DANGER):** on 65515 = 1 (2 if chlorine was on), off 0. Switching the pH sensor off also writes 65515 = 0; switching it on does not bring dosing back.
5. **Installer's pH target (DANGER):** 65520, then 65503 with the same value. ORP: 65521, then 65502.
6. **Chilling with solar:** the app keeps the heater's target at least 2 C above solar's.
7. **Lights:** one write per colour. After Sync and Setup the app reads again every 5 seconds until the register is back at 0. After Brightness it does not.
8. **Restoring a template (do not copy this):** the app rewrites nearly every setting: 65453-65456, then the types 65323-65335, then the rest from the lowest number up, at most 15 at a time, each after the last answer. That includes Run Once and the prime register 65516 with whatever was saved, so a bad copy could start equipment or a doser (the sending is CODE, the effect a GUESS).

## Screens of the app

| Screen | Registers it can write |
|---|---|
| Home | 65336-65348, 57517, 65485, 65313, 65349-65356, 65427, 65428, 65468, 57610-57612, targets (65447, 65441, 57575, 57576, 65438, 65502, 65503) |
| Control | 65336-65348, 57517, 65485 |
| Temperatures | 65447, 65441, 57575, 57576, 65438, 65500, 57577, 57578, 65505 |
| Filter Times | 65318-65322, 65469-65476, 57630, 57650, 57670, 57681 |
| Appliance Timers | 65362-65426, 65465-65467, 65517-65519, 57531, 57538, 57545, 57552, 57559, 57606-57608, 57613-57672 |
| Chemical Balance | 65502, 65503, 65516 |
| Chemical Setup | 65502, 65503, 65508-65515, 65520, 65521 |
| Heating Setup | 65437, 65439, 65440, 65449-65451, 65462, 65498, 65499, 65501, 65506, 65507, 65523, 57566-57574, 57578, 57579, 57582-57584, 57586-57589, 57609, 57674-57676, 65026-65028, 65031 |
| Pump Setup | 65430-65435, 65463, 65478-65481, 65526 |
| Light Setup | 65349-65356, 65522, 57610-57612 |
| Spa Setup | 65442-65446, 65459, 65460, 65482, 65486, 65497, 57673, 57683 |
| Appliance Setup | 65323-65335, 57510, names 57344-57447 and 57462-57469 |
| Misc Setup | 65314-65317, 57580, 57581, 65448, 65452, 65461, 65464, 65477, 65524, 65525, 57678, names 57590-57605 |
| Device | clock 65296-65300, 65302-65304 |
| Device Information, Systems | name 65488-65495 |
| Diagnostics | none; shows 149 |

Not in this app: flow, watts or real RPM, tank level, salt or cell data, probe calibration with liquids, day-of-week timers, a holiday setting, fault history, factory reset, restart.

## Compared with the table of dontek-aquatek-ha

Checked on 1 January 2027 against `const.py` and the README.

**The same:** types, switches, running flags and names of sockets and valves; filter times and their speeds; 65313, 65482, 65500; 65478-65481; 57630, 57650, 57670; 54-57, 79 and 80; 173, 174, 65502, 65503; the colours of light types 3 and 6.

**Different:**

| Register | Table | App | Comment |
|---|---|---|---|
| 57545 | Fallback water temperature, raw / 256 | Heater 2, timer 1 stop | hour x 256 + minute divided by 256 gives the hour, so a stop at 22:00 reads as 22.0 C. The dump in issue 12 shows just that: 57538 = 1536 (6:00), 57545 = 5632 (22:00), while 79 said 27.5 C. The fallback is used only when 79 is missing. Older firmware could differ |
| 65348 | No Auto in the app | Off, On, Auto | 2 was read on the test controller; issue 40 says the same |
| 65344-65347 | 0 / 1 | 0 / 1 / 2 | 2 was read on a valve of type Other. In Floor can be switched by hand, Solar is Off / Auto only, Heating and Pool/Spa have no switch |
| 65447, 65441 | 10 to 40 C | 20 to 40 C, 255 = Off; 2 to 20 C with Hydrotherapy | The app's range. What the controller accepts was not tested |
| 65485 | 1025 = On | On at Speed 4; 257, 513, 769 = On at Speed 1, 2, 3 | 257 is also the plain On of a single-speed pump (65430 = 0 in the dump of issue 12), 1025 was seen in issue 22 |
| 92 | States 0 to 12 | also 13 and 19 Run On, 14-16 Power Down, 17 Fault, 18 Prime Off | CODE |
| 182, 183 | Copies of 173, 174 | The reading of this moment; 173, 174 are the last settled one | They differ in about half the readings of the test controller |
| 65502, 65503 | Steps of 20 mV and 0.2 | Sliders of 10 mV and 0.1 | |
| 65520, 65521 | (issue 22: not the set point) | The installer's targets, centre of the owner's slider | |
| 65488-65495 | Used to spot an Oasis | A name that can be edited | 51 = 6 is a safer sign of an Oasis |
| 57630 | Off = 65280 | The high byte is the speed, 255 on a single-speed pump | Keep the high byte when switching |
| 162 | Solar pump | Socket 3, whatever is plugged in | The project's own comment agrees |

**Issue 36:** everything fits, with two small changes: state 6 of 81 is "Limit" in the app, not stopped, and 65512 is upside down.

**New, as far as we could find:** most other lines are not in the README table or the issues. Bits 4 and 13 of 93 came first from pull request 1, which also saw 65506 as an unknown set point.

## Still open

- The registers under "Seen, meaning unknown".
- What the controller does with values outside the app's limits. In an earlier test, separate from this map, it ignored ORP targets of 400 and 800 mV.
- What the controller sends by itself, and how often.
- How long the blower and jet pump timeout (57673) and the probe settle time (65512) are.
- What Force Run On (57674), the heaters' Sanitiser switch (65501, 57570) and Brightness do exactly.
- Spa, solar, smart heater, heater 2 and speed-controlled pumps: readings from owners who have them would turn CODE into BOTH.
- What the countdown in 321 times. On a controller with Spa enabled it started at 30 minutes when the pool went to Spa (issue 12).
