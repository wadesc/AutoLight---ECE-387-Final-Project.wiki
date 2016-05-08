# Voice Recognition Operation
The voice recognition element of AutoLight is operated via an EasyVR shield and module, purchased from SparkFun Electronics. The purpose of the shield is to allow for direct communication between the module and the host board. For this project, the host board used is an Arduino Uno. The module and shield were soldered together before use, and the shield/module combination and its pin assignments can be seen in the following images.

![](http://i.imgur.com/dVYWZB7.png?1)
![](http://i.imgur.com/HOX2EV8.png?1)

### What is the mode jumper?
On the EasyVR shield, there is a mode jumper that can be moved depending on what mode of operation the user desires. When voice commands are being created, the module must be in PC (PC connection) mode. In this mode, the Arduino is held in reset and the embedded serial/USB adapter is used. This mode is used for direct connection with the EasyVR Commander software, which is the software used to create custom voice commands. When uploading code to the Arduino and operating the system, the module must be in SW (Software Serial) mode. This mode is used for controlling the module from the Arduino sketch through a software serial port that uses pins 12 and 13.

# Communication
The Arduino communicates with the module by use of a standard UART interface that is compatible with 3.3V and 5V logical levels. The default configuration is a 9600 baud rate, 8 data bits, no parity bit, and one stop bit. The communication protocol uses printable ASCII characters which include command and status characters on the TX and RX lines respectively. These span all lowercase letters. There are also command arguments or status characters, also on the TX and RX lines, which include all capital letters. Each command that is sent on the TX line receives a response on the RX line in the form of a status byte followed by arguments. The communication protocol is shown in the following image.

![](http://i.imgur.com/FyohiBl.png?1)

Communication between the devices is host-driven. Each byte of a reply to a command has to be acknowledged by the host in order to receive more status data by use of the “space” character. The reply to the command is aborted if any other character is received. 
 