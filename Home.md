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

/*************************************************
 * Public Constants
 *************************************************/

#define NOTE_B0  31
#define NOTE_C1  33
#define NOTE_CS1 35
#define NOTE_D1  37
#define NOTE_DS1 39
#define NOTE_E1  41
#define NOTE_F1  44
#define NOTE_FS1 46
#define NOTE_G1  49
#define NOTE_GS1 52
#define NOTE_A1  55
#define NOTE_AS1 58
#define NOTE_B1  62
#define NOTE_C2  65
#define NOTE_CS2 69
#define NOTE_D2  73
#define NOTE_DS2 78
#define NOTE_E2  82
#define NOTE_F2  87
#define NOTE_FS2 93
#define NOTE_G2  98
#define NOTE_GS2 104
#define NOTE_A2  110
#define NOTE_AS2 117
#define NOTE_B2  123
#define NOTE_C3  131
#define NOTE_CS3 139
#define NOTE_D3  147
#define NOTE_DS3 156
#define NOTE_E3  165
#define NOTE_F3  175
#define NOTE_FS3 185
#define NOTE_G3  196
#define NOTE_GS3 208
#define NOTE_A3  220
#define NOTE_AS3 233
#define NOTE_B3  247
#define NOTE_C4  262
#define NOTE_CS4 277
#define NOTE_D4  294
#define NOTE_DS4 311
#define NOTE_E4  330
#define NOTE_F4  349
#define NOTE_FS4 370
#define NOTE_G4  392
#define NOTE_GS4 415
#define NOTE_A4  440
#define NOTE_AS4 466
#define NOTE_B4  494
#define NOTE_C5  523
#define NOTE_CS5 554
#define NOTE_D5  587
#define NOTE_DS5 622
#define NOTE_E5  659
#define NOTE_F5  698
#define NOTE_FS5 740
#define NOTE_G5  784
#define NOTE_GS5 831
#define NOTE_A5  880
#define NOTE_AS5 932
#define NOTE_B5  988
#define NOTE_C6  1047
#define NOTE_CS6 1109
#define NOTE_D6  1175
#define NOTE_DS6 1245
#define NOTE_E6  1319
#define NOTE_F6  1397
#define NOTE_FS6 1480
#define NOTE_G6  1568
#define NOTE_GS6 1661
#define NOTE_A6  1760
#define NOTE_AS6 1865
#define NOTE_B6  1976
#define NOTE_C7  2093
#define NOTE_CS7 2217
#define NOTE_D7  2349
#define NOTE_DS7 2489
#define NOTE_E7  2637
#define NOTE_F7  2794
#define NOTE_FS7 2960
#define NOTE_G7  3136
#define NOTE_GS7 3322
#define NOTE_A7  3520
#define NOTE_AS7 3729
#define NOTE_B7  3951
#define NOTE_C8  4186
#define NOTE_CS8 4435
#define NOTE_D8  4699
#define NOTE_DS8 4978

``````
![image](https://user-images.githubusercontent.com/131699605/234374334-5bc7cdf9-3714-44f5-9715-df55e1a7ee95.png)

````````
int button = 12;
int red = 10;
int yellow = 9;
int green = 13;
//buzzer is on pin 8
#include "pitches.h"
int melody[] = {
  NOTE_C1, NOTE_C1, NOTE_C1, NOTE_C1, NOTE_C1, 0, NOTE_C1, NOTE_C1
};
int noteDurations[] = {
  2, 2, 2, 2, 2, 2, 2, 2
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
changeLightsGreenRed(); //change lights from green to red
delay(5000); //wait for 5 seconds
changeLightsRedGreen(); //change lights from red to green 
delay(2000); //wait for 2 seconds 
}
}
}
void changeLightsGreenRed(){
digitalWrite(green, LOW);
digitalWrite(yellow, HIGH);
delay(1000);

digitalWrite(yellow, LOW);
digitalWrite(red, HIGH);
delay(1000);


}
void changeLightsRedGreen(){
digitalWrite(red, LOW);
delay(1000);
digitalWrite(green, HIGH);
delay(1000);
}
````
int button = 12;
int red = 10;
int yellow = 9;
int green = 13;
#include "pitches.h"
int melody[] = {
  NOTE_C1, NOTE_C1, NOTE_C1, NOTE_C1, NOTE_C1, 0, NOTE_C1, NOTE_C1
};
int noteDurations[] = {
  2, 2, 2, 2, 2, 2, 2, 2
};
void setup() {
  // put your setup code here, to run once:
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  digitalWrite(green, HIGH);
  
}

void loop() {
  // put your main code here, to run repeatedly:
  if (digitalRead(button) == HIGH) {
    delay(15);  // software debounce
    if (digitalRead(button) == HIGH) {
      changeLightsGreenRed();  //change lights from green to red
      delay(5000);             //wait for 5 seconds
      changeLightsRedGreen();  //change lights from red to green
      makeSound();             //make sound
      delay(2000);             //wait for 2 seconds
    }
  }
}
void changeLightsGreenRed() {
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(1000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(1000);
}
void changeLightsRedGreen() {
  digitalWrite(red, LOW);
  delay(1000);
  digitalWrite(green, HIGH);
  delay(1000);
}
void makeSound(){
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

``````
int button = 12;
int red = 10;
int yellow = 9;
int green = 13;
#include "pitches.h"
int melody[] = {
  NOTE_C1, NOTE_E2, 0, NOTE_C1, NOTE_E2, 0, NOTE_C1, NOTE_E2
};
int noteDurations[] = {
  4, 4, 2, 4, 4, 2, 4, 4
};
void setup() {
  // put your setup code here, to run once:
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  digitalWrite(red, HIGH);
  
  
}

void loop() {
  // put your main code here, to run repeatedly:
  if (digitalRead(button) == HIGH) {
    delay(15);  // software debounce
    if (digitalRead(button) == HIGH) {
      changeLightsRedGreen();  //change lights from red to green 
      makeSound();             //make sound
      delay(1000);             //wait for 5 seconds
      changeLightsGreenRed();  //change lights from green to red
      delay(2000);             //wait for 2 seconds
    }
  }
}
void changeLightsGreenRed() {
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(1000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(1000);
}
void changeLightsRedGreen() {
  digitalWrite(red, LOW);
  delay(1000);
  digitalWrite(green, HIGH);
  delay(1000);
}
void makeSound(){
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
![Capture](https://user-images.githubusercontent.com/131699605/235212201-079f7a6d-78d2-4462-9fc5-7c5a2a0ec545.PNG)

today; worked on presentation

![image](https://user-images.githubusercontent.com/131699605/235744771-56fa9871-2a30-4a29-bb73-00c8af66fb23.png)

![image](https://user-images.githubusercontent.com/131699605/236019437-4c6f2ad8-3c45-458f-b06c-025c6d9c023c.png)
``````
/*
  LiquidCrystal Library - Hello World

 Demonstrates the use a 16x2 LCD display.  The LiquidCrystal
 library works with all LCD displays that are compatible with the
 Hitachi HD44780 driver. There are many of them out there, and you
 can usually tell them by the 16-pin interface.

 This sketch prints "Hello World!" to the LCD
 and shows the time.

  The circuit:
 * LCD RS pin to digital pin 12
 * LCD Enable pin to digital pin 11
 * LCD D4 pin to digital pin 5
 * LCD D5 pin to digital pin 4
 * LCD D6 pin to digital pin 3
 * LCD D7 pin to digital pin 2
 * LCD R/W pin to ground
 * LCD VSS pin to ground
 * LCD VCC pin to 5V
 * 10K resistor:
 * ends to +5V and ground
 * wiper to LCD VO pin (pin 3)

 Library originally added 18 Apr 2008
 by David A. Mellis
 library modified 5 Jul 2009
 by Limor Fried (http://www.ladyada.net)
 example added 9 Jul 2009
 by Tom Igoe
 modified 22 Nov 2010
 by Tom Igoe
 modified 7 Nov 2016
 by Arturo Guadalupi

 This example code is in the public domain.

 https://docs.arduino.cc/learn/electronics/lcd-displays

*/

// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 6, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("hello, world!");
}

void loop() {
  // set the cursor to column 0, line 1
  // (note: line 1 is the second row, since counting begins with 0):
  lcd.setCursor(0, 1);
  // print the number of seconds since reset:
  lcd.print(millis() / 1000);
}

![image](https://user-images.githubusercontent.com/131699605/236287130-8416744d-6c4c-4fb8-b734-1403602ef561.png)

took apart the lcd wiring going to rewire it tomorrow 

``````
/*
  LiquidCrystal Library - Hello World

 Demonstrates the use a 16x2 LCD display.  The LiquidCrystal
 library works with all LCD displays that are compatible with the
 Hitachi HD44780 driver. There are many of them out there, and you
 can usually tell them by the 16-pin interface.

 This sketch prints "Hello World!" to the LCD
 and shows the time.

  The circuit:
 * LCD RS pin to digital pin 12
 * LCD Enable pin to digital pin 11
 * LCD D4 pin to digital pin 5
 * LCD D5 pin to digital pin 4
 * LCD D6 pin to digital pin 3
 * LCD D7 pin to digital pin 2
 * LCD R/W pin to ground
 * LCD VSS pin to ground
 * LCD VCC pin to 5V
 * 10K resistor:
 * ends to +5V and ground
 * wiper to LCD VO pin (pin 3)

 Library originally added 18 Apr 2008
 by David A. Mellis
 library modified 5 Jul 2009
 by Limor Fried (http://www.ladyada.net)
 example added 9 Jul 2009
 by Tom Igoe
 modified 22 Nov 2010
 by Tom Igoe
 modified 7 Nov 2016
 by Arturo Guadalupi

 This example code is in the public domain.

 https://docs.arduino.cc/learn/electronics/lcd-displays

*/

// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 11, en = 12, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("Walk");
}

void loop() {
  // set the cursor to column 0, line 1
  // (note: line 1 is the second row, since counting begins with 0):
  while(millis()<=20000){
    lcd.setCursor(0, 1);
    lcd.print(20- millis() / 1000);
    int count = 20 - millis() / 1000;
    if (count < 10){
    lcd.print(' ');  
    lcd.print(count);}
  }
}

![image](https://user-images.githubusercontent.com/131699605/236894337-93100564-0dbe-4e5f-aa70-bc99686768ee.png)

``````
int button = 6;
int red = 10;
int yellow = 9;
int green = 13;
#include "pitches.h"
int melody[] = {
  NOTE_C1, NOTE_C1, NOTE_C1, NOTE_C1, NOTE_C1, 0, NOTE_C1, NOTE_C1
};
int noteDurations[] = {
  2, 2, 2, 2, 2, 2, 2, 2
};

// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 11, en = 12, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
void setup() {
  // put your setup code here, to run once:
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  digitalWrite(red, HIGH);
  
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("Stop");
}

void loop() {
  // put your main code here, to run repeatedly:
  if (digitalRead(button) == HIGH) {
    delay(15);  // software debounce
    if (digitalRead(button) == HIGH) {
      changeLightsRedGreen();  //change lights from red to green 
      makeSound();             //make sound
      walkCount();             //start countdown for walking
      delay(1000);             //wait for 5 seconds
      changeLightsGreenRed();  //change lights from green to red
      delay(2000);             //wait for 2 seconds
    }
  }
}
void changeLightsGreenRed() { //change lights from green to red
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(1000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(1000);
}
void changeLightsRedGreen() { //change lights from red to green 
  digitalWrite(red, LOW);
  delay(1000);
  digitalWrite(green, HIGH);
  delay(1000);
}
void makeSound(){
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
void walkCount(){
  // set the cursor to column 0, line 1
  lcd.setCursor(0,0);
  lcd.print("Walk");
  while(millis()<=20000){
    lcd.setCursor(0, 1);
    lcd.print(20- millis() / 1000);
    int count = 20 - millis() / 1000;
    if (count < 10){
    lcd.print(' ');  
    }
  }
  lcd.setCursor(0,0);
  lcd.print("Stop");
}

![image](https://github.com/abbyshum/tej4m/assets/131699605/85f05daa-7af7-42fc-a1af-fe4d719a401e)
