# Features I Added
For this project, I had to create custom voice commands using the EasyVR Commander software. I created two commands: one to turn the lights on and one to turn them off. I trained the commands twice to improve recognition accuracy. Once the commands were created, I used the software to generate an Arduino sketch that I could put my action code into to make my system operate as desired. The code I added is shown below.

void action()
{
    switch (group)
    {
    case GROUP_1:
      switch (idx)
      {
      case G1_LIGHTS_ON:
        digitalWrite(8, HIGH);
        break;
      case G1_LIGHTS_OFF:
        digitalWrite(8, LOW);
        break;
      }
      break;
    }
}