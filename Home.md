# Seven segment board
### Requirements 
* 9 pins
  * Vcc 2-6V
  * Gnd
  * 2 Serial in - LL Vcc
  * 2 SRCLK
  * 2 RCLK
  * 1 Reset pin, connected to both CLR pins on the shifter
* 16 resistors or 32
* 2 8 bit shifters or 1 32-bit and a 4-digit seven-segment
* 4-digit seven-segment display:
   * https://octopart.com/ldq-a512ri-lumex-548693

### Candidate 8 bit Shifter chip
* http://www.ti.com/lit/ds/symlink/sn74hc595.pdf 
* 32 bit ?? https://datasheet.octopart.com/LDQ-A512RI-Lumex-datasheet-153509.pdf


# Receiver board
* Directional antenna

# Transmitter board
### Requirements 
* LPC824
  * https://www.nxp.com/docs/en/data-sheet/LPC82X.pdf
  * Reference schematic: https://www.nxp.com/downloads/en/schematics/LPC824_Xpresso_v2_schematic_Rev_B1.pdf
  * how to program and debug
  * Oscillator? 
* Wire antenna
* Battery power??
* Power switch
* Reset button
* LEDs
* Buzzer??

