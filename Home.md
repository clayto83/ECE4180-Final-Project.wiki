Welcome to the ECE4180-Final-Project wiki!

Nirmal Karthik and Clayton Walker (Section B)

Our Project:
The purpose of our project is to create a Bluetooth media player with the following functionality:
 - Plays Wav Files from an SD card
 - Includes a Display to show the name of the file playing
 - Outputs the audio via a speaker and an audio jack
 - The user can use Bluetooth to select initial song, pause/play, or adjust the volume via the Bluefruit GUI

It accomplishes this using the Mbed with RTOS threads for the Bluetooth, the LCD, and the audio output.  We also needed to make some modifications to the wave_player library to enable the pause/play, and volume adjustment features.  The hardware we used is listed below along with a schematic and picture of our breadboard.  We also have our source code in this repository: this includes our main file and our modified wave_player file.

One way this project could be improved to in the future include adding support for mp3 files as this is a more common format.  However, this would most likely require additional hardware as the Mbed does not have enough memory to support RTOS and software decoding of mp3 files. Another adjustment would be to include a progress bar for each song beneath the playing or paused icon; however, we are unsure of how this could be accomplished as it would require a way to find the length of each wav file before playing it.  

Bluefruit GUI Control Mapping:
![GUI_Controls](https://github.com/clayto83/ECE4180-Final-Project/assets/153336072/ec17ba67-e3b1-41d5-aeb9-7fb5f77cd9bd)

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
![Breadboard](https://github.com/clayto83/ECE4180-Final-Project/assets/153336072/a8b7a55a-a676-45c3-abd1-143d56def38f)

Demo Video
![image](https://github.com/clayto83/ECE4180-Final-Project/assets/153334468/5bcc2e60-f77f-4ab1-a7bf-f2e76723157f)