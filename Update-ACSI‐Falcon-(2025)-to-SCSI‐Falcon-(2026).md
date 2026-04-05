# What is new
- some CPU-Fixes
- SCSI-Gigafile connected to WF5380 (Falcon SCSI-Chip)
- 16 512k Slots in Flash for Cartridges
- Bankswitching of Falcon Cartridge Space possible (example 512k ROMDISK with USB-Driver)
- The Flash for TOS and Cartridges can now be erased/written in 512k portions
# What equippment is needed to perform the update
- UART-Adapter to communicate with the FPGA-Shell
- USB-Blaster for the Core update (can alternatively be done with FPGA-Shell too see [FPGA Update](https://github.com/umatthe/suska4/tree/main/Configware))
- AVRISP to update the AVR-Firmware.
# What needs to be updated
## FPGA Core ([Downloads](https://github.com/umatthe/suska4/tree/main/Configware))
After the Update of the Core the Falcon will boot SCSI (no ACSI boot anymore). Therefore a new EmuTOS is needed see below.
## Operation System Flash ([Downloads](https://github.com/umatthe/suska4/tree/main/Tos))
The EmuTOS that did boot the ACSI-Falcon wont boot from SCSI, so a new EmuTOS is needed. A standard EmuTOS should be ok. We will provide EmuTOS file that can be used to flash using the FPGA-Shell.
## AVR Firmware ([Downloads](https://github.com/umatthe/suska4/tree/main/Firmware) optional)
The new AVR Firmware is an optional update that unlocks the handling of the Cartridge Slots and the selective erasing/writing of the Flashes.