# d2000-bugboard
This is an open source mITX board feauturing the Phytium D2000 ARMv8 CPU. It is intended to provide the best possible platform for anyone who might be interested in desktop Chinese ARM.

Progress is going slow but news should be coming soon.

* Very WIP Kicad render
<img src='resources/pics/render.png' width=75%/>

# Specs:
* Phytium D2000 CPU
    * 8x FTC663 cores at 2.3GHz
* 2x DDR4-2666 DDR4 SODIMM sockets
* Full PCIe 3.0 x16 link, with support for a GPU
* 2x M.2 M-key NVMe sockets
* 3x 1GbE interfaces
* UEFI firmware
* Reimplementation of CPLD via an RP2350b on a spec-defiant M.2 M-key connector to allow for a completely open source embedded controller
* 2x Fan headers with PWM control
* ATX + planned USB-C PD 20V/5A support

## To-do:
* Finalize schematics
* Figure out illegal pinout for EC M.2 connector
    * Design board, and figure out best ways to prevent port or module being used elsewhere and causing damage
* Finalize board layout and stop swapping USB port designs
* Routing for:
    * PCIe
    * DDR4 sockets
    * Literally Everything
* Figure out the best connectors for breaking out I/O to keep it "standard"
* Triple check mITX specs for PCIe slot layout

# More info:
Hi, I am moth. I like weird hardware, and I really love these weird Chinese CPUs, and have been working with them for a few years at this point. Producing my own mITX board has long been a goal of mine. Thanks for checking out my attempt :)

Phytium unhelpfully does not like to share a lot of information, but I have scraped together a lot of it over [here](https://wiki.slop.gay/Phytium/D2000) on my personal wiki. 

A huge thank you to [wifi](https://github.com/a-little-wifi/) for the advice and help, and everyone else in Hackmods:3 
