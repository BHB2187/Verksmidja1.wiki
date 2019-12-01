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
#### i: 
Microcontrollers eru færir um að greina tvöfald merki: er ýtt á hnappinn eða ekki? Þetta eru digital merki. Þegar örstýring er knúin frá fimm volt, þá skilur hún núll volt (0V) sem tvískiptur 0 og fimm volt (5V) sem tvöfaldur 1. Heimurinn er þó ekki svo einfaldur og finnst gaman að nota gráa lit. Hvað ef merkið er 2,72V? Er það núll eða eitt? Við þurfum oft að mæla merki sem eru mismunandi; þetta eru kölluð analog merki. 5V analog skynjari getur sent frá sér 0,01V eða 4,99V eða allt þar á milli. Sem betur fer hafa næstum allir örstýringar tæki innbyggt í þau sem gerir okkur kleift að breyta þessum spennum í gildi sem við getum notað í forriti til að taka ákvörðun. Það er verið að vinna með Analog In A0 og Digital (PWM-) 13.

#### ii ?

### 5.3 Using the serial monitor
#### i: Stillir gagnahraðann í bitum á sekúndu (baud) fyrir gagnaflutning. Til að eiga samskipti við Serial Monitor skaltu gæta þess að nota eitt af baudhraðunum sem taldir eru upp í valmyndinni neðst í hægra horninu á skjánum. Þú getur samt tilgreint aðra tíðni - til dæmis til að hafa samskipti yfir pinna 0 og 1 við íhlut sem krefst ákveðins baudhraða. Ef ég breyti því þá breytist hversu hratt talan 266 birtist á skjáinn.
