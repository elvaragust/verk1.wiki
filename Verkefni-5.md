 ##  5.1 Push button
   ###  1. ljósið myndi ekki koma
   ###  2. til að mynda hringrás
   ###  [3. LINK](https://github.com/elvaragust/verk1/blob/master/New%20Text%20Document.txt)
 ##  5.2 Potentiometer
   ###  1. það eru analog pinnar sem eru tengdir við Arduino analog to digital converter (ADC), sem breytir aðkomandi  analog signal á milli 0V and 5V í ákveðnar tölur á milli 0-1023 (0 er virkar líka).
   ###  2. það kemur ofl lítið rafmagn í gegnum potentiometer (1.6 volts) og það er ekki nóg til að kveikja á ljósinu
 ##  5.3 Using the Serial Monitor
   ###  1. Með því að breyta serial begin þá ertu að breya hversu mikið af inputs kemur á sekúndu. t.d. ef þú ert með 100 þá breytist serial monitorinn rosalega hægt en ef hann er 100.000 þá gerist það rosalega oft á sekúndu 
 ##  5.4 Photorestistor
   ### 1. analogRead() commandið
gefur okkur tölur á milli 0 og 1023, en analogWrite()
commandið vill fá tölur á milli 0 og 255.
Við getum leyst þetta með því að nota map() commandið. map mun breyta einu gildi yfir í annað gildi. Ef við segjum map() commandinu að fara frá gildinu 0-1023,
yfir í sviðið 0-255, map() mun þá kreista stærra
gildinu (0-1023) í minna gildið (0-255).
 ##  5.5 Ultrasonic Distance Sensor (UDS)
   ### 1. herna er coðinn bara með cm
int distanceThreshold = 0;

int cm = 0;

long readUltrasonicDistance(int triggerPin, int echoPin)
{
  pinMode(triggerPin, OUTPUT);  // Clear the trigger
  digitalWrite(triggerPin, LOW);
  delayMicroseconds(2);
  // Sets the trigger pin to HIGH state for 10 microseconds
  digitalWrite(triggerPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(triggerPin, LOW);
  pinMode(echoPin, INPUT);
  // Reads the echo pin, and returns the sound wave travel time in microseconds
  return pulseIn(echoPin, HIGH);
}

void setup()
{
  Serial.begin(9600);

  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(4, OUTPUT);
}

void loop()
{
  // set threshold distance to activate LEDs
  distanceThreshold = 350;
  // measure the ping time in cm
  cm = 0.01723 * readUltrasonicDistance(7, 6);
  Serial.print(cm);
  Serial.print("cm, ");
    if (cm > distanceThreshold) {
    digitalWrite(2, LOW);
    digitalWrite(3, LOW);
    digitalWrite(4, LOW);
  }
  if (cm <= distanceThreshold && cm > distanceThreshold - 100) {
    digitalWrite(2, HIGH);
    digitalWrite(3, LOW);
    digitalWrite(4, LOW);
  }
  if (cm <= distanceThreshold - 100 && cm > distanceThreshold - 250) {
    digitalWrite(2, HIGH);
    digitalWrite(3, HIGH);
    digitalWrite(4, LOW);
  }
  if (cm <= distanceThreshold - 250 && cm > distanceThreshold - 350) {
    digitalWrite(2, HIGH);
    digitalWrite(3, HIGH);
    digitalWrite(4, HIGH);
  }
  if (cm <= distanceThreshold - 350) {
    digitalWrite(2, HIGH);
    digitalWrite(3, HIGH);
    digitalWrite(4, HIGH);
  }
  delay(100); // Wait for 100 millisecond(s)
}
   ### 2. 
**Pin** er talan á hvaða arduino pinna þú vilt láta lesa púlsinn.

**Value** erhvernig tegund af púls þú vilt lesa, annaðhvort: HIGH eða LOW.

**Timeout** þarf ekki að nota en það er hversu margar míkrósekúndur þú vilt bíða þangað til að púlsinn byrjar venjulega er hann settur á 1 sekúndu
 ##  5.6 Project 5: Mood Cue (MC)
   ### 1. 
e. capacitor virkar eins og battery hann getur haldið inni í sér rafmagni og svo sent það út í ákveðnu magmi og á akveðnum tíma.
   ### 2. 
servo motor var notaður fyrst í fjærstýrða bíla og er meira notað næuna í róbota og þessu mótor hefur bara verið notaður í það og er frekar góður í því en það er hægt að breyta honum í 360* en það er aðeins meiri vinna
 ##  5.7 Project 6: Light Theremin (LT)
   ### 1. 
duty cycle virkar þannig að hann sendir púls á einhverjum ákveðnum tíma og segjum eins og ég set hann á 60% þá sendir hann púls 60/100 sinnum eða 6 sinnum púls og svo 4 bil og svo aftur og aftur. svo getur þetta breyst með frequnzy og duty cycleið breytist eftir hversu nálægt þú ert frá t.d. einhverjum skynjara og því leingra sem þú ert í burtu hækkar tíðnin
   ### 2. 
tíðni er mæld með hversu oft hljóð alda fer fram hjá hverja sekúndu

  