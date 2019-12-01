# Verkefni 5
### 5.1 Pushbutton (Digital Input)
#### i: Þá er ljósið alltaf kveikt þá að þú ýtir á takkan
#### ii: Til þess að hann virki
#### iii:
int buttonState = 0;

void setup()
{
  pinMode(2, OUTPUT);
  pinMode(13, INPUT);
}

void loop()
{
  // read the state of the pushbutton
  buttonState = digitalRead(2);
  // check if pushbutton is pressed. if it is, the
  // button state is HIGH
  if (buttonState == HIGH) {
    digitalWrite(13, LOW);
  } else {
    digitalWrite(13, HIGH);
  }
  delay(10); // Delay a little bit to improve simulation performance
}
#### Tenglar
https://github.com/BHB2187/Verksmidja1/tree/master/Arduino

https://github.com/BHB2187/Verksmidja1/blob/master/20191122_112910_1_1.mp4

### 5.2 Potentiometer (Analog input)
