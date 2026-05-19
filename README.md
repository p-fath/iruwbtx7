# iruwbtx7
Open-source 7 GHz impulse-radio ultra-wideband (IR-UWB) transmitter in the IHP SG13G2 process, implemented using CMOS devices only.
## Overview
`iruwbtx7` is a transistor-level RF transmitter for short IR-UWB pulses around 7 GHz.
It includes a tunable oscillator, RF PA, digital/control decoding, output matching, and selected RF passive layouts.
The repository is intended for research, education, review, and open-source RF IC development.
## Status
Pre-release. Review, simulate, and verify before tapeout or reuse.
## Target Process
- Technology: IHP SG13G2
- PDK: `ihp-sg13g2`
- Nominal supply: `1.5 V`
## Nominal Settings
```text
en_testmode = 0
ctrlF       = 01010
ctrlBW      = 00111
ctrlI       = 00101
ctrlBST     = 11111
ctrlBST_DEL = 100
ctrlG       = 0101
ctrlM       = 011
```
## Specs
`f_RF=7.0 GHz`, `DC Power=29.4 mW` while sending a `2.6 ns` pulse, `RF Power=-4 dBm @ 50 Ω`, `S11=-16 dB` single-ended looking into PA with bondwire and matching series capacitor.
## Files
Main schematic: `xschem/iruwbtx7.sch`; testbench: `xschem/iruwbtx7_tb.sch`; selected layouts: `gds/iruwbtx7_balun.gds`, `gds/iruwbtx7_tank_inductor.gds`.
## License
Apache License 2.0. See [LICENSE](LICENSE).
