Team members: Ali Alqatari, Sophie Baker, Lana Younes, Ranga Ravikumar


![WhatsApp Image 2024-04-24 at 5 48 24 PM](https://github.com/Alialqatari/ECE4180Project/assets/101690975/5c14915d-3ad9-4cc5-b953-a485f3d499ea)


**Table of contents**


***
1. Project description
2. Parts list
3. Pinout guide
4. Operation
5. Demos
6. Future steps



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
Main.cpp code for mbed
```
#include "mbed.h"

#include "stdio.h"

#include "string.h"

#include "SDFileSystem.h"

#include "wave_player.h"

#include "PinDetect.h"

#include <cstring>

#include "uLCD_4DGL.h"

SDFileSystem sd(p5, p6, p7, p8, "sd"); // mosi, miso, sclk, cs
AnalogOut Speaker(p18);
wave_player waver( & Speaker);
PinDetect play(p15), pause(p16), forward(p19), back(p20);
uLCD_4DGL uLCD(p9, p10, p11); // tx, rx, reset

// Playlist and navigation
char songName[4][50] = {
   "intro",
   "song"
};
int songCount = 2; // Total number of songs
volatile int currentIndex = 0; // Current song index
FILE * wave_file;
bool skip = 0;

void playSong(const char * song) {
   char filePath[100] = "/sd/";
   strcat(filePath, song);
   strcat(filePath, ".wav");

   if (wave_file != NULL) {

      // if (fclose(wave_file) != 0) {
      //     printf("Error closing file.\n");
      // }
      fclose(wave_file);
      wave_file = NULL;
      printf("Previous file closed\n");

   }
   printf("Trying to open: %s\n", filePath);
   wave_file = fopen(filePath, "r");
   if (wave_file == NULL) {
      printf("Failed to open file: %s\n", filePath);
      return;
   }
   fseek(wave_file, 0, SEEK_SET);

   printf("File opened successfully: %s\n", filePath);
   waver.play(wave_file);
   fclose(wave_file);

   // #if defined(__MICROLIB) && defined(__ARMCC_VERSION) // with microlib and ARM compiler
   //         free(wave_file);
   // #endif
}

void songDisplay() {
   uLCD.locate(6, 11);
   uLCD.color(0xFFFFFF);
   uLCD.printf("%s", songName[currentIndex]);
}

void playIcon() {
   uLCD.cls();
   uLCD.triangle(60, 56, 60, 72, 70, 64, 0xFFFFFF);
   songDisplay();
}

void pauseIcon() {
   uLCD.cls();
   uLCD.filled_rectangle(59, 72, 61, 56, 0xFFFFFF);
   uLCD.filled_rectangle(67, 72, 69, 56, 0xFFFFFF);
   songDisplay();
}

int loadIndex() {
   FILE * file = fopen("/sd/index.txt", "r");
   if (file) {
      int index;
      fscanf(file, "%d", & index);
      printf("index: %i", index);
      fclose(file);
      return index;
   }
   return 0; // Default to the first song if file not found
}

// New function to save the current index to a file
void saveIndex(int index) {
   FILE * file = fopen("/sd/index.txt", "w");
   if (file) {
      fprintf(file, "%d", index);
      fclose(file);
   }
}

void pausePress() {
   printf("pause pressed\n");
   pauseIcon();
   waver.pause();
}

void playPress() {
   printf("play pressed\n");
   playIcon();
   waver.resume();
}

void skipForward() {
   currentIndex = (currentIndex + 1) % songCount;
   saveIndex(currentIndex); // Save the new index before resetting
   printf("index: %d\n", currentIndex);
   NVIC_SystemReset(); // Reset will be called, so playSong won't execute afterwards
}

void skipBackward() {
   currentIndex = (currentIndex - 1 + songCount) % songCount;
   saveIndex(currentIndex); // Save the new index before resetting
   printf("index: %d\n", currentIndex);
   NVIC_SystemReset(); // Reset will be called, so playSong won't execute afterwards
}

int main() {
   currentIndex = loadIndex();
   pause.attach_deasserted( & pausePress);
   pause.mode(PullUp);
   pause.setSampleFrequency();

   play.attach_deasserted( & playPress);
   play.mode(PullUp);
   play.setSampleFrequency();

   forward.attach_deasserted( & skipForward);
   forward.mode(PullUp);
   forward.setSampleFrequency();

   back.mode(PullUp);
   back.attach_deasserted( & skipBackward);
   back.setSampleFrequency();

   songDisplay();
   playIcon();
   playSong(songName[currentIndex]);

}
```

The complete repository for this project can be accessed [here](https://github.com/Alialqatari/ECE4180Project).

When the MBED is started, the first song loaded in the uSD will start playing. Clicking the button connected to pin 16 will pause the music, and clicking the button on pin 15 will resume the paused music. The button connected to pin 19 will cause the MBED to go forward one song and play it, while clicking on the button connected to pin 20 will cause the current song to be replayed if 5 seconds or more have passed, or will play the previous song if less than 5 seconds elapsed. The current song name is displayed on the uLCD, along with text for when any of the four buttons are clicked. The potentiometer can be moved to control the volume output.


**Demos**


***

uLCD demo: [Click here](https://youtube.com/shorts/yN5hLR7IINA?feature=share)

Volume demo: [Click here](https://youtube.com/shorts/IP-rbBYUOok?feature=share)

Play and Pause demo: [Click here](https://youtube.com/shorts/SeGfMicN9sk?feature=share)

Skip demo: [Click here](https://youtube.com/shorts/VH8cKeiRoFQ?feature=share)


**Future steps**


***

To address the fopen/fclose errors in the mbed environment for implementing skip/reverse functionalities, we need to carefully review our file handling code to ensure proper opening and closing procedures. This may involve debugging and refining our file operations to prevent resource conflicts and ensure smooth execution. Simultaneously, we can develop an application integrating Bluetooth functionality into our media player, enabling users to control playback wirelessly. Furthermore, we can enhance user experience by offering the option to switch button functionalities between RPG-style controls, traditional button layouts, and Bluetooth commands within the app settings, providing versatility to accommodate diverse preferences. As a longshot solution to potentially access an unlimited library of songs, we can explore alternative storage methods such as cloud-based storage or streaming services integration, which could offer extensive music catalogs without physical storage limitations. By addressing these aspects, we aim to improve the functionality and user-friendliness of our media player application while exploring innovative solutions to enhance its capabilities.