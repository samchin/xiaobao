
- Want to put calculations / notes  for future reference
    - USB calculation somewhere in the schematic
    - Thing about 3V3 power
    - resistor selection for the switching regulators

- Missing shield, consider moving USB up higher so shield fits

PRODUCTION NOTES:
- Did not note castellated holes
- Board size wrong
- No stackup information in the production notes

VALUES:
- [x] Swap the 1.5k resistor for a 330 ohm resistor (R1)
- [x] Swap out the 12.1k resistor for a 15.4k resistor (R6)

CONNECTIONS:
- [x] Connect neopixel LED is connected to a BIO (Swap PB2 and PA1)

FOOTPRINTS:
- BGAs (U2, U3, U7, U8, U9) are missing pin one indicator and silk box for alignment
    - [x] U2
    - [x] U3
    - [x] U7
    - [x] U8
    - [x] U9
- [x] D2, D3, D4 need markings for negative polarity (D4 can also have the box removed)
    - [x] D2
    - [x] D3
    - [x] D4

SILK:
- [x] D11 - D14 on the back are incorrectly labeled


PARTS:
- Some parts are still 0402 instead of 0201
- [x] Update USB chip to EMS4000RSW
- [x] Wrong schematic symbol + footprint pinout for LED
- [x] Stripped vendor/mfg part numbers from all R and C symbols (leftover 0402 numbers from Dabao). They now only have value, tolerance (R) or voltage + dielectric (C), and footprint for size

CHECK BEFORE PRODUCTION:
- [ ] Assign LCSC/MPN to every R and C, and check the package matches the footprint (0201 vs 0402)
- [ ] Update PCB from schematic and confirm the old part number fields are gone from the footprints
- [ ] Check all resistors really need 1% (set as default when the fields were stripped)
- [ ] Check R3 4.7M has an 0201 part in stock, otherwise change value or size
- [ ] Run DRC after updating the PCB (R12 pads got bigger, see below)
- [ ] Regenerate production/bom.csv and check every line has an LCSC number

DONE, DOUBLE CHECK:
- [ ] Removed LCSC numbers for all R and C from jlcpcb/project.db (ICs, connectors etc. untouched)
- [ ] Assigned values R1 = 330, R6 = 15.4k
- [ ] R12 footprint changed from xiao:R0201 to Resistor_SMD:R_0201_0603Metric in the schematic. Pads are larger (0.46x0.4 at +/-0.32 vs 0.28x0.32 at +/-0.25), so check clearance around R12 after updating the PCB
- [ ] Cap voltage ratings vs rails, all have margin:
    - VBUS (5V): C3 1uF 10V, C22 100nF 10V
    - VSYS (VBUS via D2 or VBAT, <= 5V): C14, C19 10uF 10V 0402. Rating is fine but X5R 0402 at 5V loses a lot of capacitance to DC bias, maybe add a third or go 0603 if regulators are unstable
    - VBAT (4.2V): C6 1uF 10V. U8 VOUT (from VBAT): C27 1uF 10V
    - +3.3V: C2, C4, C7, C18, C20 10V, C21 10uF 10V, C9 2.2uF 6.3V (~2x margin)
    - /2.5V: C5 2.2uF 6.3V
    - +0.9V: C8, C11, C15, C16, C17
    - Signals: C13 RST_N 10V, C26 ADC3 16V, C1/C10 crystal 50V C0G


