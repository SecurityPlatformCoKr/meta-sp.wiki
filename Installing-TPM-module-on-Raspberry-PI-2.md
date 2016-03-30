# Brief story
You might be able to see 5-pin femail socket. 

pin #1 with label "3.3v" is connected to #1 pin of J8 header. This module uses 3.3v, SDA, SCL, and GND.

And RESET pin must be connected to RUN header, because TPM chip needs reset signal for initialization.
You can connect with jumper wire to connect reset pin with RUN header.
You can see "RESET" word on TPM module.

![TPM module](https://raw.githubusercontent.com/SecurityPlatformCoKr/meta-sp/master/meta-sp-raspberrypi/doc/images/socket_rpi2.png)

![connecting reset and RUN](https://raw.githubusercontent.com/SecurityPlatformCoKr/meta-sp/master/meta-sp-raspberrypi/doc/images/rpm_on_rpi2_1.jpeg)

![connecting reset and RUN](https://raw.githubusercontent.com/SecurityPlatformCoKr/meta-sp/master/meta-sp-raspberrypi/doc/images/tpm_on_rpi2_2.jpeg)
![raspberry pi 2 J8 header pinout](http://www.jameco.com/Jameco/workshop/circuitnotes/raspberry_pi_circuit_note_fig2a.jpg)
