# Atlona AT-UHD-CLSO-601 Firmware Dump
This is a flash dump of the AT-UHD-CLSO-601 (Rev C) HDMI switch's flash ICs.
These can be used to recover from a failed firmware update, which would normally leave the device non functional, flashing an LED on the front panel and unresponsive via every method.
This has worked to fix a Rev B, suggesting the revision does not matter.

The switch's MAC address/SN are not stored in the flash, so this dump can be used without editing to include your device specific variables.
The only Flash IC not included is the Microchip 25LC04AI (U39, on the top of the large board located near the ADV7850 BGA IC), which is normally blanked (All 0xF) and used to store custom EDIDs.

## Larger board
- **Winbond_25Q32FVSIG_1**: U4, on the top of the board located near the large heatsinked IC in the middle of the board. Probably the FPGA's firmware.
- **Winbond_25Q32FVSIG_2**: U90, on the top of the board located near the front panel header/NXP IC. The USB/Main firmware.
- **Winbond_25Q80DVSIG**: U55, on the bottom of the board located near the ethernet jack/ Probably the Valens firmware.

## Smaller board
- **Winbond_25Q32FVSIG_3**: U24, located near the large CSK IC. The DSP/Audio firmware.
- **AMIC_A25L040AO-F**: U11, located near the Altera FPGA near the edge of the board. Probably the OSD firmware.
