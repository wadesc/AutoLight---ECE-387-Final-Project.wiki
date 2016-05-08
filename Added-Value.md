# Features I Added
For this project, I had to create custom voice commands using the EasyVR Commander software. I created two commands: one to turn the lights on and one to turn them off. I trained the commands twice to improve recognition accuracy. Once the commands were created, I used the software to generate an Arduino sketch that I could put my action code into to make my system operate as desired. Pin 8 of the Arduino is setup to be an output pin, and the digitalWrite() function is used to operate the LED. The code I added is shown below.

![](http://i.imgur.com/vfybbkY.png?1)

The CdS photoresistor has a resistance that varies with light intensity. In order to interface the photoresistor with the Arduino, I had to convert the resistance to a voltage. I did this by using a voltage divider, which is shown below.

![](http://i.imgur.com/UTVGKCl.png?1) 

I chose the value of R1 to be between the lowest and highest resistances the photoresistor reaches. This assures there is a large variation in the voltage when light intensity changes, and I can use that variation to make the light turn on when the light in the surrounding environment is below a certain level. V1 is connected to analog pin A0 of the Arduino and the analogRead() function is used to read in the voltage. V1 varies from 0V to 5V depending on light intensity, but through A/D conversion, the voltage is converted to an integer between 0 and 1023. Therefore the voltage has to be calculated in the code. I used the Serial.println() function so I could see the voltage values through the serial monitor. The code that makes the light work with the photoresistor's voltage is shown below.

![](http://i.imgur.com/c9S9Nu3.png)


