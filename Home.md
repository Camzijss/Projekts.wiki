# GitHub Wiki par Arduino
Arduino ir atvērta avota elektronikas platforma, kuras pamatā ir ērti lietojama apratūra un programmatūra.
![](https://www.arduino.cc/en/uploads/Trademark/ArduinoCommunityLogo.png)
## ATMEGA 328
ATMEGA 328 ir augstas veiktspējas 8 bitu mikrokontrolieris. 32 savienojum adatas. Zibatmiņa ar iespēju lasīt datus vienlaicīgi rakstot datus. 3 skaitītāji (timers/counters).
![](https://www.microchip.com/_images/ics/medium-ATmega328-TQFP-32.png)
## Arduino Nano
Arduino Nano ir maza mikroshēma. Tā ir pilnvērtīga un saderīga ar "maizes dēli(bredboard)" mikroshēma, kas ir balstīta uz ATMEGA 328.
Komponenšu saraksts (https://www.arduino.cc/en/uploads/Main/ArduinoNanoManual23.pdf)
#### Darbošanās spriegums: 5V
#### Ienākošais spriegums(ieteicamais): 7-12V
#### Ienākošais spriegums(min-max): 6-20V
#### Digitālās I/O pieslēgvietas: 14 (6 no tām piedāvā PWM izvades) 
#### Analogās ievades pieslēgvietas: 8
#### Līdzstrāvas stiprums katrai I/O pieslēgvietai: 40 mA
#### Zibatmiņa 32 KB no kuriem 2 KB tiek izmantoti sāknēšanas programmai.
#### SRAM: 2KB
#### EEPROM: 1 KB 
#### Taktārums: 16 MHz
#### Izmēri: 1.8542cm x 4.318cm
![](https://imgaz2.staticbg.com/thumb/large/oaupload/banggood/images/4D/75/bfacef5e-9ca0-4650-85a3-87a23e196292.JPG)
## Arduino programmēšana 
Lai programmētu Arduino ir nepieciešama Arduino aplikācija (IDE). Tā ir pieejama gan tiešsaistē, gan bezsaistē. Bezsaistes versiju var lejupielādēt no Arduino mājaslapas (https://www.arduino.cc/en/Main/Software). Arduino IDE aplikācijā programmas kodu raksta C/C++. 
Esmu strādājis jau ar Arduino Nano, Arduino IDE un visu kas te aprakstīts.
## I/O pieslēgvietas
I/O apzīmē Input/Output, ievade/izvaade. Input/Output pieslēgvietas izmanto ienākošo un izzejošo signālu izmantošanai. Tie nepieciešami, jo, piemēram, Arduino Nano ir bezjēdzīgs bez tām. Input pieslēgvietas izmanto, lai Arduino uztvertu kādu signālu un to apstrādātu, un tad to apstrādāto signālu var izvadīt attiecīgā Output pieslēgvietā. 
## Mājaslapas kur meklēt palīdzību
#### https://www.arduino.cc/ Šeit var atrast visu nepieciešamo par Arduino.
## Projekti, ko gribētu izgatavot
Es nezinu vai to var izdarīt ar parasto Arduino, bet (https://www.youtube.com/watch?v=fkVBAcvbrjU).
Gribētu automatizēt istabu... Arduino ar google asistentu gaismas kontrolēšanu un žalūzijas
Gaismas, kas reaģē ar mūziku. Man jau kas līdzīgs ir, bet ļoti primitīvi.