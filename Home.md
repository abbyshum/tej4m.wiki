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
int green = 8;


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
if (digitalRead(button) == HIGH){
delay(15); // software debounce
if (digitalRead(button) == HIGH) {
changeLights();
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
