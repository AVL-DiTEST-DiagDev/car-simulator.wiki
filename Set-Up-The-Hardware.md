##### Raspberry Pi & CAN Shield

Connect the CAN-Shield to the Raspberry Pi. In our case we are using the [PICAN Duo](http://skpang.co.uk/catalog/pican2-duo-canbus-board-for-raspberry-pi-23-p-1480.html) as a CAN Shield. Therefore we just have to plug it onto the 40 Pin Connector of the Raspberry PI. With the PICAN Duo board you can also Power the Raspberry PI by applying it to a 12V Power. 
In our case we also connected a jumper to the JP1 and JP2 to use the 120kΩ Terminator on the Board.

INSERT IMAGE HERE.

### Set Up The Software

You can skip the software setup by using our prepared image. [Download here!](DOWNLOAD LINK HERE)

The image contains a Rasbian desktop version with SocketCAN and ISO-TP ([by Hartkopp](https://github.com/hartkopp/can-isotp)). Since the simulator files are written in LUA, there is also lua version pre-installed in this image.