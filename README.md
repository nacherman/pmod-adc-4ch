# Pmod ADC: 4 channels, 24 bit, 96 kSPS

A Pmod board that lets an FPGA board measure four analog signals at the same time.
The schematic and the PCB were created with OpenTrace.

<p align="center"><img src="hardware/original/renders/iso_top.png" width="640" alt="3D render of the board, seen from above at an angle"></p>

| Top | Bottom | Bottom at an angle |
|---|---|---|
| <img src="hardware/original/renders/top.png" width="260" alt="3D render, top side"> | <img src="hardware/original/renders/bottom.png" width="260" alt="3D render, bottom side"> | <img src="hardware/original/renders/iso_bottom.png" width="260" alt="3D render, bottom side at an angle"> |

The pictures show the original board.

## Which board to order

There are two versions of the board. The circuit and the copper are the same.

| Version | Order it if | Size | Revision | Files |
|---|---|---|---|---|
| Original | you use the board **without** a case | 43.2 x 46.95 mm | REV A | [hardware/original/](hardware/original/) |
| Case version | you use the board **with** the case | 45.2 x 46.95 mm | REV B | [hardware/case-version/](hardware/case-version/) |

The case version has an insulated edge of 1.0 mm added on the left and on the right, and small notches at both rear corners. Parts and circuit are the same. The cases fit only this version.

| Case version, top | Case version, at an angle |
|---|---|
| <img src="hardware/case-version/renders/top.png" width="300" alt="3D render of the case version, top side"> | <img src="hardware/case-version/renders/iso_top.png" width="360" alt="3D render of the case version at an angle"> |

## Key numbers

These numbers are simulated or calculated. Nothing has been measured.

| Property | Value |
|---|---|
| Channels | 4, sampled at the same time |
| Converter | TI ADS127L14, 24 bit delta-sigma |
| Sample rate | 96 kSPS per channel. 192 kSPS is possible |
| Input range | ±2.048 V as built, or ±10.3 V |
| Input absolute maximum | ±12 V |
| Noise, ±2 V range | 8.7 uV rms at the converter, 4.4 uV rms at the input (simulated) |
| Resolution by noise only | 18.0 bit (default mode), 18.3 bit (high-speed mode), simulated |
| With distortion | about 17.3 bit at 1 kHz. The distortion is assumed, not simulated |
| Input stage response, ±2 V | -0.023 dB at 20 kHz, -0.092 dB at 40 kHz (simulated) |
| Crosstalk on the board | -107 dB at 20 kHz, -133 dB at 1 kHz (simulated, upper estimate) |
| Supply | 3.3 V from the Pmod port. Typical 72 mA, the port must give 175 mA |
| PCB | 4 layers |

## What it can do

- Measure four signals at exactly the same moment.
- Measure DC levels (DC coupled as built) or only the AC part of a signal.
- Use a ±2 V or a ±10 V range. Each channel is set on its own.
- Each input has a clamp against static discharge and short pulses.
- Send a status byte with every sample.
- Show a supply overload or short with the red LED `FAULT`.

### Range and coupling (solder bridges)

Each label is below its solder bridge.

- As built: ±2 V range, DC coupled. Input resistance 1 Mohm at DC, 28 kohm at 10 kHz, 7 kohm at 40 kHz. Use a source of 1 kohm or less.
- ±10 V range: cut `2V` first, then close `10V`. **Never close both.** Input resistance is then 20 kohm.
- AC coupling: cut `DC`. The corner frequency is 0.07 Hz (±2 V) or 3.6 Hz (±10 V).
- AC coupling does not raise the input limit. When a cable is plugged in, the DC part appears in full behind the capacitor. Keep the DC part plus the signal peak within ±12 V.

## Block diagram

![Block diagram](docs/img/block_diagram.svg)

The full schematic is in [docs/pmod_adc_schematic.pdf](docs/pmod_adc_schematic.pdf).

## Pmod pins

12-pin Pmod plug, 2 x 6. All signals are 3.3 V.

| Pin | Signal | Direction | Pin | Signal | Direction |
|---|---|---|---|---|---|
| 1 | CS | host to board | 7 | DCLK | **board to host** |
| 2 | SDI | host to board | 8 | FSYNC | **board to host** |
| 3 | SDO | board to host | 9 | DOUT0 | **board to host** |
| 4 | SCLK | host to board | 10 | DOUT1 | **board to host** |
| 5, 11 | GND | | 6, 12 | 3.3 V | |

## How to communicate

The board has two interfaces:

- **SPI** to write the registers of the converter.
- **Data port** (DCLK, FSYNC, DOUT0, DOUT1) that sends the samples without a break.

### Before you plug it in

- **Pins 7 to 10 are outputs of the board. Set them as inputs in the FPGA before you plug the board in.**
- Put DCLK on a clock-capable pin (Arty A7 JD, Arty S7 JB, Zybo Z7 JB/JD, Cora Z7 JA, Genesys-2 JB). Or sample it with a clock of 100 MHz or more.
- Plug the board in directly, without a cable.

### Registers (SPI)

- SPI mode 1 (CPOL 0, CPHA 1). SCLK at most 13 MHz.
- One register write is 16 bits while CS is low: first `0x80 + register address`, then the value. This format is from the [ADS127L14 data sheet](https://www.ti.com/lit/ds/symlink/ads127l14.pdf).
- Wait 100 ms after power-on. Then write in this order:

| # | Register | 96 kSPS | 192 kSPS | Meaning |
|---|---|---|---|---|
| 1 | 07h | 0x58 | 0x58 | reset |
| 2 | 0Dh | 0x09 | 0x08 | external clock 24.576 MHz, divided by 2 or 1 |
| 3 | 09h | 0x02 | 0x04 | mid-speed or high-speed mode |
| 4 | 08h | 0x03 | 0x03 | **reference range for 4.096 V, reference buffer on** |
| 5 | 0Bh | 0x50 | 0x60 | status byte on; one data line (DOUT0) or two (DOUT0, DOUT1) |
| 6 | 0Ch | 0x20 | 0x20 | DCLK = 12.288 MHz |
| 7 | 11h, 19h, 21h, 29h | 0x03 | 0x03 | input buffers on, 1x range |
| 8 | 12h, 1Ah, 22h, 2Ah | 0x01 | 0x01 | wideband filter, OSR 64 |
| 9 | 07h | 0x02 | 0x02 | start; always the last write |

- **Without step 4 the reference is outside its range and the gain is 2 to 4 % wrong.**
- Never set four data lines (0Bh bits 5-4 = 11) and leave register 10h at 0. The unused pins are tied to ground.
- A write to the registers 08h to 50h restarts the channels. Repeat step 9 after it.
- The START pin is tied low.
- With the clock divided by 2, two boards do not sample at exactly the same time.

### Host example

**Not yet tested on hardware.** It writes the table above for 96 kSPS.

```c
/* spi16() is your own function: CS low, send 16 bits (MSB first, SPI mode 1), CS high. */
static void wr(uint8_t reg, uint8_t val) { spi16((uint16_t)((0x80u | reg) << 8 | val)); }

void adc_start_96k(void)
{
    delay_ms(100);                 /* after power-on */
    wr(0x07, 0x58);                /* reset */
    delay_ms(1);                   /* the converter needs a short time after reset (data sheet) */
    wr(0x0D, 0x09);                /* external clock, divided by 2 */
    wr(0x09, 0x02);                /* mid-speed mode */
    wr(0x08, 0x03);                /* 4.096 V reference range, reference buffer on */
    wr(0x0B, 0x50);                /* status byte on, one data line */
    wr(0x0C, 0x20);                /* DCLK = 12.288 MHz */
    for (int ch = 0; ch < 4; ch++) wr(0x11 + 8 * ch, 0x03);   /* input buffers, 1x */
    for (int ch = 0; ch < 4; ch++) wr(0x12 + 8 * ch, 0x01);   /* wideband filter, OSR 64 */
    wr(0x07, 0x02);                /* start: always last */
}
```

### Data frames and clocks

- The board has its own 24.576 MHz oscillator. The host does not send a sample clock.
- DCLK is 12.288 MHz. FSYNC runs at the sample rate.
- Read DOUT on the rising edge of DCLK.
- Each channel sends 32 bits, MSB first: 8 status bits, then 24 data bits (two's complement).
- The channel order is from the data sheet and the board wiring:

| Mode | DCLK periods per FSYNC period | DOUT0 | DOUT1 |
|---|---|---|---|
| 96 kSPS | 128 | CH1, CH2, CH3, CH4 | not used |
| 192 kSPS | 64 | CH1, CH2 | CH3, CH4 |

![Data port timing](docs/img/timing.svg)

Voltage at the input (nominal, before your own calibration):

- ±2 V range: `V = code / 2^23 * 2.048 V`
- ±10 V range: `V = code / 2^23 * 10.3 V`

Timing margin at the host pins (calculated): setup 27.6 ns (24.3 ns guaranteed), hold 29.3 ns. A clock skew of 2 ns in the host is assumed. See [simulation/adc_digital_timing.txt](simulation/adc_digital_timing.txt).

## Speeds

| Item | Value |
|---|---|
| Sample rate | 96 kSPS per channel, 192 kSPS possible |
| Oscillator on the board | 24.576 MHz |
| DCLK | 12.288 MHz |
| SPI clock | 13 MHz at most |
| Data rate, 96 kSPS | 12.288 Mbit/s on DOUT0 (4 channels x 32 bit x 96 kSPS) |
| Data rate, 192 kSPS | 12.288 Mbit/s on each of DOUT0 and DOUT1 |
| Input stage bandwidth | -0.092 dB at 40 kHz (±2 V), -0.385 dB at 40 kHz (±10 V), simulated |

The digital filter is inside the converter. See its data sheet for the pass band.

## Simulation results

All results below are simulated or calculated. They are not measurements. They were made for the original board.

### Frequency response

![Frequency response](simulation/adc_response.png)

The alias frequency at 6.144 MHz is reduced by 55.8 dB (±2 V) or 42.1 dB (±10 V).

### Noise

![Noise](simulation/adc_noise.png)

### Crosstalk

![Crosstalk](simulation/adc_crosstalk.png)

This is the board alone. The converter, the connectors and your cables add to it.

### Heat and current

<img src="simulation/adc_heat.png" width="520" alt="Simulated temperature rise on the board, worst case">

![Current density](simulation/adc_current.png)

### Other checks

| Check | Result |
|---|---|
| Gain spread from part tolerances, 100 random boards | ±0.093 % (±2 V), ±0.198 % (±10 V) |
| DC offset before calibration | up to 0.38 mV at the input; drift 2 uV/K typical, 10 uV/K worst case |
| Phase margin of the amplifiers (before layout) | 50 and 80 degrees |
| Start: supply rails valid | after 54 to 65 ms (82 ms at 3.0 V with the high-speed load) |
| Board without power, signal at an input | negative rail rises to +0.24 V at most (limit +0.3 V) |
| 12 V at an input | 6.4 mA into the amplifier with power, 8.0 mA without (limit 10 mA) |
| Voltage drop at 120 mA | 1.8 mV in the supply, 0.1 mV in ground |
| Copper | highest current density 17 A/mm2, busiest via 115 mA |

The details are in the text files in [simulation/](simulation/).

## Power and heat limits

### Supply

**3.3 V, 175 mA from the Pmod port.**

| Case | Current |
|---|---|
| Typical | 72 mA |
| Worst case, 96 kSPS | 95 mA |
| Worst case, 192 kSPS | 128 mA |
| At power-on, for some milliseconds | up to 174 mA |

**A host that allows only 100 mA per Pmod port is not supported.** These Digilent reference manuals allow "up to 1A of current" per port:

| Board | Reference manual | PDF page |
|---|---|---|
| Arty A7 | Digilent Arty A7 Reference Manual | 22 |
| Basys 3 | Digilent Basys 3 Reference Manual | 17 |
| Zybo Z7 | Digilent Zybo Z7 Reference Manual | 29 |
| Nexys A7 | Digilent Nexys A7 Reference Manual | 25 |

At 192 kSPS the current limiter on the board has little margin: up to 123 mA flow through it, and at the lowest it limits at 128 mA.

### Inputs

- **Absolute maximum: ±12 V.** The clamp stops static discharge and short pulses, not a lasting overvoltage.
- A lasting voltage above about 13 V from a strong source destroys the clamp.
- With the board off, 16.8 V at an input drives 11.3 mA into the amplifier. That is above its limit.
- **Pins 7 to 10 are outputs of the board.**

### Temperature

| Case | Board above the air | Warmest chip above the air |
|---|---|---|
| Default mode, 0.27 W | +7 K | +11 K |
| Worst mode, 0.43 W | +12 K | +17 K |
| Worst mode, weak cooling | +18 K | +23 K |

The chips are rated to +85 C or more. The heat transfer to the air is an assumption of the simulation. These numbers are for the bare board. For the board inside a case see [Case](#case): those limits are rough estimates, not a simulation.

The board covers the neighbouring Pmod port on each side.

## Ordering notes

These notes are for both versions. The files for JLCPCB are in [hardware/original/fab/](hardware/original/fab/) and [hardware/case-version/fab/](hardware/case-version/fab/). Read the `ORDER-NOTES.txt` in the folder you use before you order ([original](hardware/original/fab/ORDER-NOTES.txt), [case version](hardware/case-version/fab/ORDER-NOTES.txt)). The case version also has a cut-out at both rear corners: ask the board maker to keep it.

- 4 layers, 1.6 mm FR4, ENIG. Vias 0.2 mm hole / 0.45 mm pad. No impedance control.
- Standard PCBA is needed because of the SMA connectors.
- One-sided assembly leaves two legs of each SMA connector open on the bottom side. Solder these 8 joints by hand.
- SMA connector BWSMA-KE-P001 (LCSC C496550): the drawing of its maker gives a slot of 1.7 ±0.10 mm. A 1.6 mm board fits with 0.1 mm play. JLCPCB makes 1.6 mm ±10 % (1.44 to 1.76 mm): a board at the thick end can be up to 0.16 mm too thick for the slot. Ask for 1.6 mm or a little less, or bend the legs open by hand. A replacement drawn for a 1.6 mm board is Minlianda MLD-SMA-KE-H13.5-1.6 (LCSC C52766461). Its drawing gives no slot tolerance, and it was not tried.
- The Pmod plug is a through-hole part. JLCPCB can solder it for a fee, or solder it yourself.
- Low stock when checked: ADS127L14IRSHR (C46377303), 35 pieces, \$29.35 each.
- Parts cost per board: \$48.2 at 5 boards, \$47.0 at 10. No quote for boards and assembly was requested.
- Delivered state of the bridges: `DC` and `2V` closed, `10V` open.
- Follow the first-board tests in the order notes.

## Case

There are two cases. Both are for the **case version** of the board (REV B). The SMA connectors and the Pmod plug stay free. The LED shows through a small hole in the lid.

| | 3D printed | CNC aluminium |
|---|---|---|
| Outside | 49.60 x 48.45 x 13.2 mm | 55.40 x 48.35 x 13.0 mm |
| Lid | pressed on, no screws | six M2 x 8 screws |
| Material | PETG | aluminium EN AW-6082 T6 or 6061 T6, anodised |
| Shields noise | no | with the ground gasket (not measured) |
| Air temperature, up to (estimate) | 50 °C | 60 °C |
| Two cased modules side by side: plug centres at least | 49.6 mm | 55.4 mm |

The temperature is an estimate from a simple thermal network at full load. The chip limit would be reached at about 62 °C (printed) and 70 °C (aluminium). The aluminium value needs the thermal pad. Nothing was measured.

The two Pmod ports directly beside the module stay blocked, as with the bare board. Two cased modules fit three ports apart (68.58 mm). Two ports apart is not enough.

In both cases the `DC`, `2V` and `10V` solder jumpers are inside: set them before you close the case. The red `FAULT` LED shows through the hole in the lid.

### 3D printed

<p align="center"><img src="case/print/renders/assembled_front.png" width="420" alt="Printed case, assembled, front"> <img src="case/print/renders/exploded.png" width="420" alt="Printed case, the parts apart"></p>

<p align="center"><img src="case/print/renders/top.png" width="420" alt="Printed case, seen from the top"> <img src="case/print/renders/bottom.png" width="420" alt="Printed case, seen from the bottom"></p>

Files in [case/print/](case/print/):

| File | What it is |
|---|---|
| `bottom.3mf`, `lid.3mf` | the two parts in two colours, ready to print |
| `*_case_colour1.stl`, `*_text_colour2.stl` | the same, one STL per colour, for other slicers |
| `bottom.step`, `lid.step`, `*_no_text.step` | CAD files |
| `lid_press_0.05.*`, `lid_press_0.25.*` | lid with a looser or a tighter fit |
| `press_fit_test/` | small test print for the fit |

Print (made for a Bambu Lab X1 Carbon, 0.4 mm nozzle, profile "0.20mm Standard @BBL X1C"):

- PETG. PLA gets soft too early.
- Filament 1 is the case, filament 2 is the text and the logo. Use two colours with a strong contrast.
- Do not turn the parts: the faces with the text lie on the bed. Use a textured PEI plate, or a smooth one with glue stick.
- 3 walls, 15 % infill, no supports.
- Print `press_fit_test/press_fit_test.3mf` first. It has three lid slices with press ribs of 0.05, 0.15 and 0.25 mm (1, 2 and 3 grooves). The lid uses 0.15 mm. Too tight: print `lid_press_0.05.3mf`. Too loose: print `lid_press_0.25.3mf`.

Assemble:

1. Set the solder jumpers.
2. Lay the board into the bottom part from above. The SMA connectors go into the front openings, the two posts into the notches of the board.
3. Press the lid on until it touches the board. It then stands about 0.4 mm above the bottom part. This gap is wanted. Do not press harder.
4. To open: put a flat plastic tool (at most 1 mm thick, 4 mm wide) into the slot in a side wall, turn it until the lid edge rises, then do the same on the other side.

### CNC aluminium

<p align="center"><img src="case/cnc/renders/assembled_front.png" width="420" alt="Aluminium case, assembled, front"> <img src="case/cnc/renders/exploded.png" width="420" alt="Aluminium case, the parts apart"></p>

<p align="center"><img src="case/cnc/renders/top.png" width="420" alt="Aluminium case, seen from the top"> <img src="case/cnc/renders/bottom.png" width="420" alt="Aluminium case, seen from the bottom"></p>

Files in [case/cnc/](case/cnc/):

| File | What it is |
|---|---|
| `bottom.step`, `lid.step` | the two parts with engraving |
| `drawing.pdf` | 7 sheets: all dimensions, tolerances, threads, finish, engraving, places without anodising |
| `parts-list.md` | screws, thermal pad, ground gasket |
| `*_no_text.step` | the same parts without engraving |

Order:

- Send `bottom.step`, `lid.step` and `drawing.pdf` to the shop.
- A 3-axis mill makes both parts, each in two set-ups. The smallest cutter for the shape is Ø2.0 mm, for the engraving Ø0.3 mm.
- Ask for the masked places on sheet 5 of the drawing.

Assemble:

1. Set the solder jumpers.
2. Cut the thermal pad to 36 x 30 mm. Lay it on the floor of the bottom part: 5 mm from the left and right pocket walls, front edge 8 mm behind the front edge of the board. Keep the pins of the Pmod plug free.
3. For shielding: lay the ground gasket on the floor of the opening of CH1.
4. Lay the board in from above, then put the lid on.
5. Turn in the six screws crosswise, about 0.1 Nm. The lid touches the board, not the bottom part: a gap of about 0.3 mm stays all around. This gap is wanted.

## Folder overview

| Folder | Content |
|---|---|
| [hardware/original/](hardware/original/) | Original board: `kicad/`, `fab/` (Gerber and drill files, BOM, placement file, order notes), `renders/` |
| [hardware/case-version/](hardware/case-version/) | Board for the case (REV B): `kicad/`, `fab/`, `renders/`, schematic PDF. KiCad project: `kicad/pmod_adc4.kicad_pro` |
| [simulation/](simulation/) | Simulation results as text and pictures |
| [docs/](docs/) | Schematic PDF, block diagram, timing picture, [registers and unused pins](docs/registers_and_straps.txt), [design rule check results](docs/checks.txt) |
| [case/](case/) | Case files: `print/` (3D print) and `cnc/` (aluminium) |

The KiCad 10 project is `hardware/original/kicad/pmod_adc4.kicad_pro`. It has its own symbol, footprint and 3D model libraries.

## License

Copyright 2026 Nils Achermann. Created with OpenTrace, prompted by Nils Achermann.

This project is licensed under the [CERN Open Hardware Licence Version 2, Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0). In short:

- You may use, change, build and sell it.
- Keep the [NOTICE](NOTICE) with the names Nils Achermann and OpenTrace and the link to this project in your version, and state what you changed and when.
- If you pass on a changed version, or products made from it, its design files must be available under the same licence.
- Products must show the link `https://github.com/nacherman/pmod-adc-4ch` on the product, its packaging or its documentation.

The licence text and the NOTICE are what counts. Third-party material, such as the 3D models of purchased components, stays under its own terms.

<p align="center"><b>Designed and made by Nils Achermann</b><br><i>Developed with passion, fuelled by Mate.</i></p>
