In order to configure the SPI controller of the Raspberry Pi to make it communicate with the CAN-Shield, you need to add a few lines to config.txt which is available on the boot partition of the RaspberryPi OS / CarSimulator Image. This is different for each CAN shield:

<table>
<tr><th>CAN-Shield</th><th>lines to be added to config.txt</th><th>Notes</th><tr>
<tr>
  <td><!-- Keep one empty line before Markdown to make it render correctly-->

  ![PiCAN 2](images/PiCAN-2.jpg)
  PiCAN 2
  
  </td>
  <td>

    dtparam=spi=ondtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25
    dtoverlay=spi-bcm2835-overlay

  </td>
  <td></td>
</tr>
<tr>
  <td>

  ![PiCAN 2 DUO](images/PiCAN-2-DUO.jpg)
  PiCAN 2 DUO
  
  </td>
  <td>

    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25
    dtoverlay=mcp2515-can1,oscillator=16000000,interrupt=24
    dtoverlay=spi-bcm2835-overlay

  </td>
  <td></td>
</tr>
<tr>
  <td>
  
  ![RS485 CAN HAT](images/RS485-CAN-HAT.jpg)
  RS485 CAN HAT
  
  </td>
  <td>

    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=8000000,interrupt=25,spimaxfrequency=1000000

  </td>
  <td>
  
  This CAN-Shield has a 8MHz clock only. During high bus activity this can lead to problems.</br>
  We especially experienced this during flashing where frames got lost.
  
  </td>
</tr>
<tr>
  <td>
  
  ![PiCAN 3](images/PiCAN-3.jpg)
  PiCAN 3

  <td>

    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25,spimaxfrequency=500000
    dtoverlay=spi-bcm2835-overlay

  </td>
  <td>

  [PICAN3_UGA_10.pdf](https://copperhilltech.com/content/PICAN3_UGA_10.pdf)
  
  Note: spimaxfrequency needs to be set, which is not mentioned in the User Guide, in case the shield is used on RPi4, because the SPI bus has a higher frequency by default than the CAN controller can handle. Maybe higher freq is possible. If it's too high, the controller driver can't be loaded during bootup and there is an error message in dmesg visible.
  
  See [this link](https://forums.raspberrypi.com/viewtopic.php?t=190868) for more details.
  
  </td>
</tr>
</tables>
