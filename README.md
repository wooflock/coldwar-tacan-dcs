# coldwar-tacan-dcs
project to integrate a real TACAN head from a west german F104 starfighter with DCS. I managed to comne across a real F-104 Starfighter TACAN control head, and since i play DCS and the module just came out for the starfighter, i though i should document this. Since i managed to find one, i guess other people as well can stumble across them, and then we can put some new life in them.

This is the reverse engineering i made with a trusty multimeter and some reference diagrams.

I will later add some connection to an Arduino and some code to get it working in DCS with DCS-BIOS.

# SEL AZN-113 — F-104 Starfighter TACAN control head

Reverse-engineering notes · 14 December 2026

## Identification

| Item | Value |
|---|---|
| Aircraft | F-104 Starfighter (confirmed by supplier) |
| Manufacturer | Standard Elektrik Lorenz (SEL) |
| Model | AZN-113 / ER 421907 |
| NATO stock number | 5826-12-143-9286 |
| SEL part number | 5800670-0000.000 |
| LCC part number | 616218 |
| Serial number | 660307 |
| Radio family | AN/ARN-52 (schematic strongly supported by measurements) |
| Connector marking | EMRA20PF2006; MRA 20P |

![Front panel](IMG_1729.jpeg)

## Reference schematic

The AN/ARN-52 Theory of Operation manual, Figure 4-37, describes a control box with two precision resistor ladders, a cumulative mode switch, a ganged audio attenuator and two illumination lamps. Measurements on this SEL unit strongly support the schematic, although mode-switch pin lettering differs from the drawing or was misread.

![Figure 4-37, original screenshot](IMG_1735.webp)

Source: [AN/ARN-52 Theory of Operation](https://www.vintageavionics.nl/index_bestanden/Diagrams/arn52%20theory.pdf); [Vintage Avionics AN/ARN-52 overview](https://www.vintageavionics.nl/index_bestanden/ARN52_tacan.htm).

## Connector

![Connector mating face](IMG_1736.jpeg)

![Connector layout](connector.svg)

Illustration is viewed from the mating face, guide pin left. Unverified letters are inferred from the earlier photograph; verify embossed markings before wiring. A mating socket viewed from its mating face is mirrored.

| Pin | Function | Evidence |
|---|---|---|
| V | Common / chassis | 1.2 Ω to chassis |
| X | Fine ladder end | Measured |
| B | Fine ladder opposite end | Measured |
| E | Coarse ladder end | Measured |
| J | Coarse ladder opposite end | Measured |
| C | Standby contact | User measurement; verify lettering |
| F | Receive contact | User measurement; verify lettering (schematic shows T instead of F among mode pins) |
| K | Short-range contact | Measured |
| N | Transmit/receive contact | Measured |
| M | Audio input | Schematic and resistance measurements |
| U | Audio output | Schematic and resistance measurements |
| W | Audio attenuator connection | Schematic and resistance measurements |
| R | Illumination supply | Continuity to lamp wiring |

Other contacts are unverified; do not assume they are unused.

## Channel selection

S2001 selects units 0–9; S2002 selects tens 0–12. Mechanical range 00–129; standard TACAN channels 1–126. Both wipers connect to V. Fine ladder: nine 250 Ω steps and two 111 Ω end resistors. Coarse ladder: twelve 200 Ω steps and two 185 Ω end resistors. Nominal tolerance 1%.

![Internal resistor network](IMG_1731.jpeg)

| Measurement | Nominal | Measured |
|---|---:|---:|
| X–B | 2472 Ω | 2475 Ω |
| E–J | 2770 Ω | 2764 Ω |
| V–chassis | 0 Ω | 1.2 Ω |
| X–V at channel 09 | 2361 Ω | 2380 Ω |

Other sampled selector positions were reported close to nominal. The following table is calculated, not a complete set of measured values.

| Position | X–V (units) | E–V (tens) |
|---:|---:|---:|
| 0 | 111 | 185 |
| 1 | 361 | 385 |
| 2 | 611 | 585 |
| 3 | 861 | 785 |
| 4 | 1111 | 985 |
| 5 | 1361 | 1185 |
| 6 | 1611 | 1385 |
| 7 | 1861 | 1585 |
| 8 | 2111 | 1785 |
| 9 | 2361 | 1985 |
| 10 | — | 2185 |
| 11 | — | 2385 |
| 12 | — | 2585 |

## Operating mode switch (S2003)

Cumulative contacts, measured relative to V. First reported standby entry interpreted as OFF; confirm this and C/F lettering before final assembly.

| Mode | C | F | K | N |
|---|---|---|---|---|
| OFF | Open | Open | Open | Open |
| STBY | Closed | Open | Open | Open |
| REC | Closed | Closed | Open | Open |
| T/R SHORT | Closed | Closed | Closed | Closed |
| T/R NOR | Closed | Closed | Open | Closed |

## Volume control

R2026A/B are mechanically ganged with opposite resistance changes. R2027/R2028 are 150 Ω, 2 W resistors according to the schematic. The circuit was retested and no connection to V was found.

| Volume | M–U | M–W | U–W |
|---|---:|---:|---:|
| Minimum | 298 Ω | 153 Ω | 151 Ω |
| 50% | 190 Ω | 161 Ω | 160 Ω |
| Maximum | 0.6 Ω | 7.5 Ω | 7.5 Ω |

M–U is the proposed sensing pair. Verify monotonic behaviour throughout the range; W can remain disconnected.

## Illumination

Two lamps I2003/I2004 in parallel between R and chassis/common according to the schematic. Green and yellow wires share the R supply node. Reported bulb resistance: 33 Ω (if measured across the parallel pair, individual identical bulbs would be approximately 66 Ω cold). Rated voltage is unknown. Illumination will not be powered in this project; leave R disconnected.

## Proposed Arduino / DCS-BIOS interface

For a standalone controller disconnected from aircraft equipment. Proposed 5 V Arduino with 10-bit ADC; not yet tested. No external aircraft power.

| TACAN pin | Arduino connection |
|---|---|
| V | GND |
| X | A0, with 2.2 kΩ pull-up to 5 V |
| E | A1, with 2.2 kΩ pull-up to 5 V |
| M | A2, with 330 Ω pull-up to 5 V |
| U | GND |
| C | D2, INPUT_PULLUP |
| F | D3, INPUT_PULLUP |
| K | D4, INPUT_PULLUP |
| N | D5, INPUT_PULLUP |
| B, J, W, R | Leave disconnected |

Each analogue circuit is a voltage divider: `5V — fixed resistor — ADC node — TACAN resistance — GND`. The fixed resistor should be rated at least 0.25 W. ADC = 1023 × R / (R + Rfixed). Decode channels using nearest calibrated positions; debounce mode contacts and reject invalid combinations. For volume, invert and calibrate the measured response. Actual DCS-BIOS mappings depend on the simulated aircraft.

| Volume | Calculated ADC |
|---|---:|
| Minimum | 485 |
| 50% | 374 |
| Maximum | 2 |

## Mating connector options

![MRA 20P marking](IMG_DA8E83F3-5942-4D0A-9C8E-3BEBA02FDF52.jpeg)

Likely Winchester MRA family. Search for MRA20S or MRA20S-G; MRE20H / MRE20H-1 are candidate hoods. Guide hardware and shell fit must be verified. [Winchester catalogue](https://www.winconn.com/wp-content/uploads/2022/10/Winchester-Rack-and-Panel-Brochure.pdf#page=27).

Lower-cost alternative: 3D-printed housing with individual female socket contacts. Candidate Molex Standard .062 contacts: 02-06-1103 (tin) and 02-06-5103 (gold, verify plating against datasheet). Search Mouser, TME or Farnell by part number. Nominal pin diameter 1.57 mm; measure actual pins and test fit without forcing. Nine contacts needed. Provide insulation, retention and strain relief. Compatibility and shipping prices are not verified.

## Remaining work

- Verify connector dimensions, pin lettering and guide hardware.
- Confirm OFF and C/F mode assignments against embossed labels.
- Record complete ADC calibration and check volume monotonicity.
- Obtain mating connector or fabricate a reversible adapter.
- Test standalone Arduino interface before implementing DCS-BIOS mappings.
