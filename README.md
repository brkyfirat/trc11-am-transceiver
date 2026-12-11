# TRC-11 – 27 MHz AM Transceiver

A single-channel, amplitude-modulated walkie-talkie operating at **27.002 MHz**, built stage by stage on a double-sided, plated-through PCB and tested in the lab until two units could talk to each other.

> EEE 211 – Analog Electronics, Bilkent University (Spring 2026)

![Completed TRC-11 board](docs/images/trc11_board.jpg)

## System overview

```
            ┌──────────── TRANSMIT ────────────┐
 Mic ─► Mic amp ─► Supply modulator ─► TX amplifier (2N2222, tuned) ─┐
                         ▲                                           │
             27.002 MHz crystal oscillator                           ├─► T/R switch ─► Monopole antenna
                         │                                           │   (series-L tuned)
            ┌──────────── RECEIVE ─────────────┐                     │
 Speaker ◄─ Speaker amp ◄─ Envelope detector ◄─ IF amp (2× BJT) ◄─ Crystal filter ◄─ Mixer ◄─┘
                               │                   ▲      (15.003 MHz)
                               └──── AGC (op-amp + PIN diode) ┘
```

## Build stages

| Lab | Stage | Key parts / concepts |
|---|---|---|
| 1–2 | Oscilloscope probe compensation, **voltage regulator** | LM7806, +12 V → +6 V, reverse-polarity protection |
| 3 | **Microphone and loudspeaker amplifiers** | LM358 single-supply op-amp, +6 V virtual ground |
| 4 | **Two-stage IF amplifier** at 15 MHz | BJT RF amplifiers, bias design |
| 5 | **Transmitter amplifier** + supply modulator | 2N2222 tuned amplifier, PNP supply modulation, output transformer |
| 6 | **Crystal filter** + IF input transformer | Two 15 MHz quartz crystals, narrowband selectivity |
| 7 | **Envelope detector + AGC** | Silicon diode detector, op-amp comparator driving a PIN diode, signal LED |
| 8 | **Transmitter oscillator**, AM generation, **receiver mixer** | 27 MHz crystal oscillator trimmed to 27.002 MHz |
| 9 | **Antenna tuning** and over-the-air test | Monopole antenna, series inductor cancels capacitive reactance |

## Measurements & simulations

<table>
  <tr>
    <td width="50%"><img src="docs/images/mic_amplifier_response.jpg" width="100%"><br><sub>Microphone amplifier – measured gain vs. frequency</sub></td>
    <td width="50%"><img src="docs/images/crystal_filter_response.jpg" width="100%"><br><sub>15 MHz crystal filter – narrowband response</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/tx_amplifier_ltspice.jpg" width="100%"><br><sub>Transmitter amplifier (2N2222 + supply modulator) in LTspice</sub></td>
    <td><img src="docs/images/tx_output_transformer.jpg" width="100%"><br><sub>Hand-wound toroidal output transformer</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/passband_sweep_scope.jpg" width="100%"><br><sub>Passband observed with a frequency sweep (XY mode)</sub></td>
    <td><img src="docs/images/am_output.jpg" width="100%"><br><sub>Amplitude-modulated output</sub></td>
  </tr>
</table>

## Repository contents
- `ltspice/` – simulations for the first IF amplifier stage and the transmitter amplifier
- `docs/images/` – measurement plots and photos from the lab work

## Tools
LTspice · Tektronix oscilloscope · RF signal generator · soldering station
