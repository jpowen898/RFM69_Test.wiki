# Prototyping board
Built to be a transmitter or receiver
### Requirements 
* 5 Pin SWD interface
* 5 Pin seven segment display interface
* 1 Serial out Debug Pin
* Recommended power Regulator
   * Can be powered by a Coin Cell or external power.
* RFM69 
* Antennas (switch between either with jumpers or 0 ohm resistor)
   * Trace Antenna 
   * Wire antenna 
   * External directional antenna
* Interface for an External Buzzer

# Seven segment board
### Requirements 
* 5 pins
  * Vcc - Power in 2-6V
  * Gnd - Ground
  * SER - Serial In
  * SRCLK
  * RCLK
* 32 resistors 
  * 0402 330 Ohm
* 4 8-bit Shift Registers
  * OE tied to power, CLR tied to GND
  * Tie QH to inputs in sequence
  * http://www.ti.com/lit/ds/symlink/sn74hc595b.pdf
* 4-digit seven-segment display:
   * https://octopart.com/ldq-a512ri-lumex-548693

# Transmitter board
### Requirements 
* LPC824
  * https://www.nxp.com/docs/en/data-sheet/LPC82X.pdf
  * Reference schematic: https://www.nxp.com/downloads/en/schematics/LPC824_Xpresso_v2_schematic_Rev_B1.pdf
  * Oscillator? Do I need one?
* Program and debug
  * SWD using St-Link V2?
  * https://www.amazon.com/Electronics-Emulator-Simulator-Programmer-Programming/dp/B07CW72FKH/ref=sr_1_3?ie=UTF8&qid=1530072616&sr=8-3&keywords=St-Link+V2&dpID=51poC6TeffL&preST=_SY300_QL70_&dpSrc=srch
* Wire antenna
* Battery powered
  * Coin cell 3.3V
  * Power Regulator
* Power switch
* Reset button
* LEDs
* Buzzer??


# Receiver board
Just use Prototyping board
* Directional antenna
  * This one? http://www.flytron.com/antennas-filters/125-900mhz-3-element-yagi-antenna.html
* Use Seven Segment board to display ssi
* Battery Power?