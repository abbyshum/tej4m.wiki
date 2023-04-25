Welcome to the tej4m wiki!

![Capture](https://user-images.githubusercontent.com/131699605/234066977-2d7febe0-70dd-40ba-88c4-839f03ae6d36.PNG)
traffic lights

![Capture](https://user-images.githubusercontent.com/131699605/234067321-fec69796-3627-48d4-8236-f11de26f4a49.PNG)
traffic lights with button

![image](https://user-images.githubusercontent.com/131699605/234073842-4bf402f1-b2a0-4431-9a55-009ee734961a.png)
traffic lights with buzzer
****
````
int button = 12;
int red = 10;
int yellow = 9;
int green = 13;
//buzzer is on pin 8
#include "pitches.h"
int melody[] = {
  NOTE_C1, NOTE_G1, NOTE_G1, NOTE_A1, NOTE_G1, 0, NOTE_B1, NOTE_C1
};
int noteDurations[] = {
  4, 8, 8, 4, 4, 4, 4, 4
};
void setup() {
  // put your setup code here, to run once:
//pinMode(5,OUTPUT); //buzzer
pinMode(red, OUTPUT);
pinMode(yellow, OUTPUT);
pinMode(green, OUTPUT);
pinMode(button, INPUT);
digitalWrite(green, HIGH);
for (int thisNote = 0; thisNote < 8; thisNote++) {

    // to calculate the note duration, take one second
    // divided by the note type.
    //e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.
    int noteDuration = 1000 / noteDurations[thisNote];
    tone(8, melody[thisNote], noteDuration);

    // to distinguish the notes, set a minimum time between them.
    // the note's duration + 30% seems to work well:
    int pauseBetweenNotes = noteDuration * 1.30;
    delay(pauseBetweenNotes);
    // stop the tone playing:
    noTone(8);
  }
}

void loop() {
  // put your main code here, to run repeatedly:
if (digitalRead(button) == HIGH){
delay(15); // software debounce
if (digitalRead(button) == HIGH) {
changeLights();
(5,HIGH);
delay(2000); // wait for 15 seconds
}
}
}
void changeLights(){
digitalWrite(green, LOW);
digitalWrite(yellow, HIGH);
delay(1000);

digitalWrite(yellow, LOW);
digitalWrite(red, HIGH);
delay(1000);

digitalWrite(red, LOW);
digitalWrite(yellow, HIGH);
delay(1000);

digitalWrite(yellow, LOW);
digitalWrite(green, HIGH);
delay(1000);
}
``````
new picture 

````````
new code