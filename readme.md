# arrow cluster

extremely good for navigating spectra or arrowkeyless keyboards

<br>

## pics
| | |
| --- | --- |
| <img src="images/_DSC5131.JPG" alt="drawing" width="380"/>  | <img src="images/_DSC5118.JPG" alt="drawing" width="380"/>|
| <img src="images/_DSC5119.JPG" alt="drawing" width="380"/>  | <img src="images/more.png" alt="drawing" width="380"/> | 


## bom

| | |
| --- | --- |
| 1 | pcb |
| 1 | rp2040 zero |
| 8 | Millmax HS socket |
| 4 | 1N4148W diodes | 
| 4 | MX switch | 
| 4 | MX keycaps | 
| 1 | case (top and bottom) | 
| 6 | M2x3mm heatset inserts | 
| 6 | M2x8mm screws |

## build guide

Step 1.

Solder all four diodes in place. Bear in mind one of them face the opposite direction (second from the left).

<img src="images/IMG_9704 copy.jpg" alt="drawing" width="300"/>

<br>
<br>

Step 2.

Solder the Millmax sockets onto the pcb. To ensure the Millmax sockets are properly aligned for the keypad, insert the MX switches onto the top case. Then attach the Millmax sockets onto the pins of the MX switches. With the MX switch pins facing up, place the pcb through all the Millmax sockets/switch pins, then solder the Millmax sockets in place. 

| | |
| --- | --- |
| <img src="images/IMG_9726.JPG" alt="drawing" width="300"/> | <img src="images/IMG_9736.JPG" alt="drawing" width="300"/> | 
|<img src="images/IMG_9742 copy.jpg" alt="drawing" width="300"/>|<img src="images/IMG_9749 copy2.jpg" alt="drawing" width="300"/>|

<br>
<br>

Step 3. 

Set up the rp2040-zero. There should be two longer sets of header pins for the two long edges of the rp2040 board (9 pins). Remove one pin header from the pin headers, so that now there is two sets of pin header containing 8 pins. You may safely discard the short set of header pin (the one with 5 pins). Solder the pin headers to the left and right edges of the rp2040-zero, ignoring the horizontal row (pins 8-14). Make sure pins 5V to GP15 and GP0 to GP7 is what you are soldering the header pins onto.

| | |
| --- | --- |
| <img src="images/IMG_9753 copy.jpg" alt="drawing" width="300"/> | <img src="images/IMG_9763 copy.jpg" alt="drawing" width="300"/> | 
| <img src="images/IMG_9777 copy.jpg" alt="drawing" width="300"/> | <img src="images/IMG_9786 copy.jpg" alt="drawing" width="300"/> | 

<br>
<br>

Step 4.

Solder the header pinned rp2040-zero onto the pcb, making sure the 5V pin and GP0 pin aligns to the top edge of the pcb. To do this, you will need to remove the pcb from the pcb-switch-top case assembly that was made earlier, since the header pins will not fit the gap between the pcb and top case by default.

| | |
| --- | --- |
| <img src="images/IMG_9793 copy.jpg" alt="drawing" width="300"/> | <img src="images/IMG_9798 copy.jpg" alt="drawing" width="300"/> | 

<br>
<br>

Step 5. 

Once the rp2040-zero is soldered onto the pcb, header pins on the other side of the pcb should be trimmed with flush cutters (or any other suitable tool) so that the microcontroller and pcb will fit into the case of the keypad.

| | |
| --- | --- |
| <img src="images/IMG_9807 copy.jpg" alt="drawing" width="300"/> | <img src="images/IMG_9806 copy.jpg" alt="drawing" width="300"/> | 

<br>
<br>

Step 6. 

Flash firmware onto the rp2040-zero. To do this, hold the BOOT button whilst plugging it into a computer. Release the BOOT button once the microcontroller is connected to the computer. A new device should now appear on the computer. Drag the provided .uf2 file (under firmware) into the rp2040. The device should now disappear from the file explorer. Go to https://vial.rocks/ to ensure the keypad is now appearing as a keyboard device.
<br>
<br>

Step 7. 

Place the pcb onto the bottom case by aligning the usb-c port of the rp2040-zero to the cut out of the bottom case. Fasten the top case onto the bottom case by using the six M2 screws. Now add the switches and keycaps and the macropad should be ready to go!

| | |
| --- | --- |
| <img src="images/IMG_9832 copy.jpg" alt="drawing" width="300"/> | <img src="images/IMG_9836 copy.jpg" alt="drawing" width="300"/> | 

<br>
<br>



