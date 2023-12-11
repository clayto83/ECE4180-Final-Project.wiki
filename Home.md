Welcome to the ECE4180-Final-Project wiki!

Nirmal Karthik and Clayton Walker (Section B)

Our Project:
The purpose of our project is to create a Bluetooth media player with the following functionality:
 - Plays Wav Files from an SD card
 - Includes a Display to show the name of the file playing
 - Outputs the audio via a speaker and an audio jack
 - The user can use Bluetooth to pause/play, or skip/replay songs via the Bluefruit GUI

It accomplishes this using the Mbed with RTOS threads for the Bluetooth, the LCD, and the audio output.  The hardware we used is listed below.  

One way this project could be improved to in the future include adding support for mp3 files as this is a more common format.  However, this would most likely require additional hardware as the Mbed does not have enough memory to support RTOS and software decoding of mp3 files.  Another improvement which could be made is volume adjustment.  This could be done by driving a separate signal to the class D audio amplifier to control for the volume, or could be done via the wav player class; although the class does not have this specific functionality encoded so it would likely require a workaround.

Parts List
 - Mbed
 - SD Card
 - Class D Audio Amp
 - Speaker
 - Audio Jack
 - uLCD Display
 - Bluetooth Module
 - Barrel Jack (5V external Power Supply)

Schematic
![Schematic](https://github.com/clayto83/ECE4180-Final-Project/assets/153336072/762b4500-04fc-47bf-b687-92576d9a0190)

Source Code on main file in GitHub repository

Breadboard (with audio jack and speaker)
![Breadboard](https://github.com/clayto83/ECE4180-Final-Project/assets/153336072/d0245765-c59a-443f-9de5-6e4a603a5d7b)

Demo Video
![image](https://github.com/clayto83/ECE4180-Final-Project/assets/153334468/5bcc2e60-f77f-4ab1-a7bf-f2e76723157f)