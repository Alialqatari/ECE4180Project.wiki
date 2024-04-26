Team members: Ali Alqatari, Sophie Baker, Lana Younes, Ranga Ravikumar


![WhatsApp Image 2024-04-24 at 5 48 24 PM](https://github.com/Alialqatari/ECE4180Project/assets/101690975/5c14915d-3ad9-4cc5-b953-a485f3d499ea)


**Table of contents**


***
1. Project description
2. Parts list
3. Pinout guide
4. Operation
5. Future steps



**Project description**


***

All of us are avid enjoyers of music. We regularly find ourselves listening to hours of music every week, but we noticed that many of today's music services are either filled with ads or are employing price-gouging techniques to squeeze every penny possible from our pockets. We also felt a nostalgia towards the "basic" music players of the 90's and 2000's. As such, we decided to create a device that pays homage to the older music players, while maintaining the smooth controls of today's music players. 

Our music player, called The ASLR Music Player, utilizes an MBED microcontroller to operate many devices and components. A uSD transflash breakout has a uSD card inserted inside with the desired music. A speaker and class-D amplifier are used in conjunction to play the music stored in the uSD card, with a potentiometer connected to the amplifier that's responsible for volume control. Four push-buttons are utilized in this music player; one to play, one to pause, one to skip forward one song, and one to go backward one song. a uLCD is employed to display information such as song name and song status (play, pause, skipped).


**Parts list**


***
1x MBED LPC1768: https://www.sparkfun.com/products/9564
 
1x uLCD-144G2: https://www.sparkfun.com/products/11377

1x PCB-mount Speaker: https://www.sparkfun.com/products/11089

1x TPA2005D1 Amplifier: https://www.sparkfun.com/products/11044?gad_source=1&gclid=Cj0KCQjw_qexBhCoARIsAFgBletzCd-DTxBsmo1h1GxLtg8cijEfjzBQ6wr8sYGW4LWYkVQiRIpaGLMaAsV9EALw_wcB

1x Potentiometer: https://www.sparkfun.com/products/9806

4x Pushbuttons: https://www.sparkfun.com/products/97

4x  47-ohm Resistors: https://www.sparkfun.com/products/10969

Male to male wires: https://www.sparkfun.com/products/124



**Pinout Guide**



***
uSD adapter: pins 5 (MOSI), 6 (MISO), 7(SCK) , 8 

uLCD: pins 9(TX) , 10(RX) , 11 (MOSI)

Play button: pin 15 (AnalogIn)

Pause button: pin 16 (AnalogIn)

Speaker: pin 18 (AnalogOut)

Forward one song button: pin 19 (AnalogIn)

Back one song button: pin 20 (AnalogIn)



**Operation**



***

Code:

Insert code here



When the MBED is started, the first song loaded in the uSD will start playing. Clicking the button connected to pin 16 will pause the music, and clicking the button on pin 15 will resume the paused music. The button connected to pin 19 will cause the MBED to go forward one song and play it, while clicking on the button connected to pin 20 will cause the current song to be replayed if 5 seconds or more have passed, or will play the previous song if less than 5 seconds elapsed. The current song name is displayed on the uLCD, along with text for when any of the four buttons are clicked. The potentiometer can be moved to control the volume output.


**Future steps**



***

To address the fopen/fclose errors in the mbed environment for implementing skip/reverse functionalities, we need to carefully review our file handling code to ensure proper opening and closing procedures. This may involve debugging and refining our file operations to prevent resource conflicts and ensure smooth execution. Simultaneously, we can develop an application integrating Bluetooth functionality into our media player, enabling users to control playback wirelessly. Furthermore, we can enhance user experience by offering the option to switch button functionalities between RPG-style controls, traditional button layouts, and Bluetooth commands within the app settings, providing versatility to accommodate diverse preferences. As a longshot solution to potentially access an unlimited library of songs, we can explore alternative storage methods such as cloud-based storage or streaming services integration, which could offer extensive music catalogs without physical storage limitations. By addressing these aspects, we aim to improve the functionality and user-friendliness of our media player application while exploring innovative solutions to enhance its capabilities.