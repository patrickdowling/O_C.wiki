#hardware basics

- o_C is a fairly straight-forward breakout board for the Teensy 3.x ARM processor board; somewhat like a pimped-up [ardcore](http://snazzyfx.com/products/ardcore/), though its focus is on generating pitch CV rather than being general purpose (see the [schematic](https://github.com/mxmxmx/O_C/blob/master/hardware/o_c_rev2d_schematic.pdf) and circuits below). 

- the board features four **16 bit CV outputs** (range: -3V/6V), courtesy of a Texas Instruments DAC8565 chip. The outputs are "in-the-loop" compensated to ensure proper DC accuracy, ie. to prevent voltage "droop"/error when connected to (the usual) 100k input impedances downstream. with suitable equipment, it's feasible to tune the calibration points (9 per channel) accurate to +/- 0.0001V; ie **tracking shouldn't be half-bad**, at all.

- in addition, there are four CV inputs (~12 bit, -3V/6V range, 100k input impedance) as well as four digital inputs (100k input impedance, threshold ~2.5V). 

- as the DAC shares the SPI port with the OLED display (The Teensy 3.x only has one such port), **it's less suitable for devices that need to write to the DAC at audio-ish sample rates (LFOs, ADSRs, etc).** that said, with some DMA trickery, usable results are possible even in that direction (in fact, with pld's interleaved OLED/DAC driver, in the Ornaments & Crimes firmware, the update rate is 16.666kHz).

- the trigger-to-quantized-output latency is pretty decent (< 100us):

![](https://c2.staticflickr.com/2/1517/24481688162_261cea4a0b_b.jpg)

- (ASR -- blue: trigger input; yellow: DAC output (one channel thereof); grid is 500us)

- the 8-pin header (OLED header) brings out MISO (Teensy pin #12), too, so with some hardware hacking other/any SPI device(s) might be used (ie other than the OLED): ADCs, port expanders etc; as happened, for example, [here](https://farm6.staticflickr.com/5597/15384902927_303c42cd7d_b.jpg), using an atmega328 as spi slave. a variation of this uses two MCP23S17s and illuminated tact switches. or pots be used instead of the encoders (more details re available pins below). the board could also be mounted vertically, as a 4-6HP module: there's two mounting holes.

- the original firmware implemented a quantizing ASR; other possible uses would include: 

  * dual sequencer (abusing two outputs for gates) 
  * ~~quad S+H/quantizer~~ -- implemented in the Ornaments & Crimes firmware
  * ~~pitch CV generators~~ -- implemented in the Ornaments & Crimes firmware
  * usb-midi to CV stuff (teensies are easily turned into class compliant USB devices; though there's no socket on the panel, of course). 
 
============================================================================================

##disclaimer:
- i drew the schematic **by hand** (which is to say, in pcb-view); the [schematic (rev 2d)](https://github.com/mxmxmx/O_C/blob/master/hardware/o_c_rev2d_schematic.pdf) is entirely **post-hoc**, though should be a fairly accurate reflection of what's going on. anyways, it's all generic digital module stuff, so fairly unexciting; and here's the basics, more verbose (this pertains to rev 2c boards):

###output: 

- non-inverting op amp, - 4x gain and bias (Vref = 2.5v). there's a trimpot per channel (2k) to adjust the gain:

      <img src="https://c2.staticflickr.com/4/3751/19361616220_a54178d320_c.jpg" width="75%">.

- Vref/2 is formed by a voltage divider from the DAC reference (the two 47k resistors marked with `*`), so Vbias = 1.25v. this will result in an output range from -3.75v (min) to 6.25v (max), or -3v to 6v in terms of the actual range used after calibration. if you'd prefer a different range, you'll have to change the bias voltage, or the divider, for that matter. for instance, changing the input resistor (see below: the yellow one) to 22k results in Vbias = 1.703v (= 47/(47+22)*2.5v). the resulting range will be more like -1.5v to 8.5v, or -1v to 8v (the calibration procedure won't know, of course, and not reflect those shifted ranges; it can still be used or if that's confusing, you'd just have to hack the displayed values. easy.).

   <img src="https://c1.staticflickr.com/1/679/23174597339_866f04521d_o.png" width="40%">.

- you can shift up (or down) the output range by changing the divider.


###CV inputs: 

- inverting op amp with negative offset, from AREF (LM4040-5) via trimpot:

    <img src="https://c2.staticflickr.com/8/7564/15926519627_0a5f97d0e5_b.jpg" width="90%">.

- typically, the offset will be set (in the calibration menu) to about 6/9 of the ADC range (3.3v) or ~2.2v, so the inputs will match the DAC output range (-3v/6v). (so, alternatively, the trimpot could be left out and 75k resistors be used instead: `-(33k/75k * -5v) = 2.2v`).
- note the inputs have to be (are) inverted again in the software:
- NB: as of rev2c, a MCP6004 is used for the inputs. this runs off the 3v3 rail, so clamps the inputs to a sane range.

###digital inputs: 

- using (NPN) transistor 'switches'. ie collector tied to 3V3 via a series resistor; emitter to ground; the trigger signals go into the base via a 100k series resistor and 33k to ground.
- as of rev 2.c the internal pull-up resistors are used (50k, ish):

<img src="https://c2.staticflickr.com/6/5794/22739727543_a5f7b4fc28_c.jpg" width="60%">.
###encoders: 

- the encoders use pins 14, 15, 16 resp. 21, 22, 23 (any or all of these pins could be wired as/to potentiometers); the two tact switches use pins 4 and 5. here's the teensy pinout for reference: 

<img src="https://www.pjrc.com/teensy/card5a_rev7.png" width="60%">.