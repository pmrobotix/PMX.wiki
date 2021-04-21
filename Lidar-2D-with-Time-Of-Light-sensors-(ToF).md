TODO

# Documentation Technique VL53L1X

[Long distance ranging Time-of-Flight sensor based on ST's FlightSense technology](https://www.st.com/en/imaging-and-photonics-solutions/vl53l1x.html#resource)

# Balise reflecteurs en catadioptre microcubes réfléchissant

https://fr.wikipedia.org/wiki/Catadioptre

# Differentes dispositions

# les drivers, lesquels ?

# Le but : Pour faire quoi ?


# Pinout teensy 4.1

| Couleur | Desc | PIN Name | Num | **USB**  | Num | PIN Name | Desc | Couleur |
|----|----|----|---|---|----|---|----|----|
||| | GND | - | VIN | ALIMENTATION ||
|Violet|FRONT | RX1 | 0 | - | GND ||||
|gris|FRONT | TX1 | 1 | - | 3V3 | 3V3 |||
|blanc|FRONT | | 2 | - | 23 | A9 |FRONT|rouge|
|noir|FRONT || 3 | - | 22 | A8 |FRONT|orange|
|marron|FRONT || 4 | - | 21 | A7 RX5 |FRONT|jaune|
|violet|BACK|| 5 | - | 20 | A6 TX5 |FRONT|violet|
|jaune|BACK|| 6 | - | 19 | SCL |(I2C FRONT)|vert|
||NOT_USED/RESERVED|RX2| 7 | - | 18 | SDA |(I2C FRONT)|bleu|
|Jaune | | TX2 LED_PANELS | 8 | - | 17 | SDA1 |(I2C BACK)| bleu|
|||| 9 | - | 16 | SCL1 |(I2C BACK)|vert|
|||CS| 10 | - | 15 | A1 |LED3||
|||MOSI| 11 | - | 14 | A0 |LED2||
|||MISO| 12 | - | 13 | LED| LED1||
||||3V3| - |GND||||
|||SCL2(SLAVE)|24| - |41|A17|NOT USED||
|||SDA2(SLAVE)|25| - |40|A16|||
|orange|BACK||26| - |39|A15|||
|rouge|BACK||27| - |38|A14|||
|marron|BACK||28| - |37||||
|noir|BACK||29| - |36||||
|blanc|BACK||30| - |35|TX8|||
|gris|BACK||31| - |34|RX8|||
|violet|BACK||32| - |33||||