Miten rakentaa kosteusmittari! Wiki in english below

**Tarvikkeet:**

- Octopus kosteussensori

- Arduino Uno

- 3 kpl LED, (sininen, vihreä, keltainen)

- virtalähde, 9v patteri

- 3 kpl vastuksia, 220 ohm


**Kytkennät:**

![](http://i.imgur.com/0KLpq7y.jpg)


**Lähteet/Sources:**

- http://www.elecfreaks.com/wiki/index.php?title=Octopus_Soil_Moisture_Sensor_Brick
- http://kasvinkosteus.blogspot.fi/
- https://www.youtube.com/watch?v=W-T4Sq0VmGk

## In English

**Supplies**

- Octopus moisture sensor

- Arduino Uno

- 3x LED, (I used blue for too much water, green for just right and yellow for dry)

- 3x 220 ohm resistors

- 9v battery to power the whole shebang


**The code in English**


> _// led variables_

> _int ledBlue = 3;  //in water_

> _int ledGreen = 4;  //moist_

> _int ledYellow = 5;  //dry_


> _void setup() {_

>   _Serial.begin(9600);_

>   _//led pins_

>   _pinMode(3, OUTPUT); //blue-water_

>   _pinMode(4, OUTPUT); //green-moist_

>   _pinMode(5, OUTPUT); //yellow-dry_


> _}_

> _void loop() {_

>   _Serial.print("Kasvin kosteustilanne: ");_

>   _int moisture = analogRead(1);  // read the value of Analog pin 1_

>   _Serial.println(moisture);_

>   _if (moisture >= 0 && moisture <= 580) {_

>     _Serial.println("Too dry.");_

>     _//Yellow is on_

>     _digitalWrite(ledBlue, LOW);_

>     _digitalWrite(ledGreen, LOW);_

>     _digitalWrite(ledYellow, HIGH);_

>   _} else if (moisture < 890) {_

>     _Serial.println("Perfect!");_

>     _//Turn on the green led_

>     _digitalWrite(ledBlue, LOW);_

>     _digitalWrite(ledGreen, HIGH);_

>     _digitalWrite(ledYellow, LOW);_

>   _} else {_

>     _Serial.println("Too much water is too much");_

>     _//Turn the blue led on_

>     _digitalWrite(ledBlue, HIGH);_

>     _digitalWrite(ledGreen, LOW);_

>     _digitalWrite(ledYellow, LOW);_

>   _}_

>   _delay(2000);_

> _}_
