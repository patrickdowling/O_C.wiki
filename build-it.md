# building the thing

### bill of materials (BOM)

- see [here](https://github.com/mxmxmx/O_C/blob/master/B_O_M.md) (2c)

### schematic:

- see [here](https://github.com/mxmxmx/O_C/blob/master/hardware/o_c_rev2d_schematic.pdf) (2d)

### populate the board: 

- should be fairly straightforward: you can follow the values printed on the board. typically, you'd do the SMD parts first, then the through-hole parts, and finally the mechanical stuff. **make sure to take a look** at the note re: [OLED](https://github.com/mxmxmx/O_C/wiki/build-it#oled) below.

- ignore the 3-pin header adjacent to the 2x14 teensy header, it's not needed; "Q" is where the four NPN transistors go. here is the [silkscreen as a .pdf](https://github.com/mxmxmx/O_C/blob/master/hardware/silkscreen_rev2c.pdf) (rev_2c).

- before installing the through-hole parts, check your soldering, especially around the dual op amps. some of the passives around them are a bit tricky to reach once the trimpots are in place; that is, **if you use them** (as noted, you can use jumpers instead, and 0.1% resistors). this is how things should look, with all the trimpots installed (pictured below is a rev2c pcb):

![](https://c2.staticflickr.com/6/5694/23848072780_78413de4b7_b.jpg)

### jacks: 

- the jacks **share the ground pad**, facing each other:

  ![](https://c2.staticflickr.com/2/1608/24704249576_c4cff539ee_b.jpg)

### encoders: 

- if using the bourns ones, they're **not tall enough**. don't try to push them in. you have to solder them onto the top side of the board, so that they line up with the jacks:

  ![](https://farm8.staticflickr.com/7481/15840079890_d7bf79a39f_b.jpg)

### OLED: 

- if using an aluminium panel, make sure **the OLED pins don't touch the panel!** (ie, cut them flush with the pcb).

- the OLED goes in between the two `^` marks: **ignore the right-most signal**, that's DIN/MISO, which isn't needed for the display. 

- also: **use a low profile socket!** you'll have to trim the pins somewhat so as to make things fit / line up with the other components (ie jacks, encoders):

![](https://farm8.staticflickr.com/7508/16027321145_e3c8ff81c2_b.jpg)


### finally. prepare the teensy. 

- you have to **cut one trace**:

![](http://www.teensypi.com/wp-content/gallery/teensy3-0/teensy3_0cut.png)