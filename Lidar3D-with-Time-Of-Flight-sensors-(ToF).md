# Notre article sur le pourquoi du comment ?

Cliquer ici pour voir notre artice [L'idée, le problème, l'histoire, et le fonctionnement](https://www.pm-robotix.eu/2021/12/28/balise-lidar-3d-timeofflight-tof/)

> Détecter en 3D, la position à 360° et la hauteur de ce qui entoure un robot, sur une portée de moins de 3 mètres sans avoir à faire aucun réglage compliqué. L’objectif est de fiabiliser la détection des robots avec une installation simplifiée pour tout le monde et de le rendre compatible Lego Mindstorm ([ev3dev](http://ev3dev.org/)).

![image](https://user-images.githubusercontent.com/6328976/227621413-11b96f37-e601-4b59-af1c-d3507c9be2fd.png)

# Le but : Pour faire quoi ?

# Documentation Technique 

 * Teensy 4.1

[A larger, more detailed pinout chart can be found by KurtE github](https://github.com/KurtE/TeensyDocuments) 

![image](https://user-images.githubusercontent.com/6328976/227704660-5234fa62-b6d4-4dc8-b33c-9188c5b9d7c6.png)
![image](https://user-images.githubusercontent.com/6328976/227704666-7dfb05a7-bca8-4492-94cf-a95088182d65.png)


 * VL53L1X

[Long distance ranging Time-of-Flight sensor based on ST's FlightSense technology](https://www.st.com/en/imaging-and-photonics-solutions/vl53l1x.html#resource)

 * Balise reflecteurs en catadioptre microcubes réfléchissant

https://fr.wikipedia.org/wiki/Catadioptre


# Differentes dispositions, le pourquoi ?

# les drivers et librairies, lesquels ?



# Power

* VIN Pin

When USB power is not used, 5V power may be applied to the VIN pin. Because VIN & VUSB are connected, power should not be applied to VIN while a USB cable is used, to prevent the possibility of power flowing back into your computer. Alternately, a pair of pads on the bottom side may be cut apart, to separate VUSB from VIN, allowing power to be safely applied while USB is in use. (TODO: VUSB-VIN pads photo, right side)

# Pinout teensy 4.1

| Couleur | Desc | PIN Name | Num | **USB**  | Num | PIN Name | Desc | Couleur |
|----|----|----|---|---|----|---|----|----|
||| | GND | - | VIN | ALIMENTATION 5V EXT||
|Violet|FRONT | RX1 | 0 | - | GND ||||
|gris|FRONT | TX1 | 1 | - | 3V3 | 3V3 |ALIM VL53L1X + LCD + TOUCHSCREEN||
|blanc|FRONT | | 2 | - | 23 | A9 |FRONT|rouge|
|noir|FRONT || 3 | - | 22 | A8 |FRONT|orange|
|marron|FRONT || 4 | - | 21 | A7 RX5 |FRONT|jaune|
|violet|BACK|| 5 | - | 20 | A6 TX5 |FRONT|violet|
|jaune|BACK|| 6 | - | 19 | SCL |(I2C FRONT)|vert|
||T_CS|RX2| 7 | - | 18 | SDA |(I2C FRONT)|bleu|
|Jaune |LED_PANELS NEOMATRIX| TX2 | 8 | - | 17 | SDA1 |(I2C BACK)| bleu|
||LCD_D/C|| 9 | - | 16 | SCL1 |(I2C BACK)|vert|
||LCD_CS|CS| 10 | - | 15 | A1 RX3 |LED3  => RX CAM||
||LCD_SDI / T_DIN|MOSI| 11 | - | 14 | A0 TX3 |LED2 => TX CAM||
||LCD_SDO / T_DO|MISO| 12 | - | 13 | LED| LED1 => LCD_SCK / T_SCK||
||||3V3| - |GND||||
||TRANSMIT DATA|SCL2(SLAVE)|24| - |41|A17|NOT_USED||
||TRANSMIT DATA|SDA2(SLAVE)|25| - |40|A16|FRONT_COLLISION||
|orange|BACK||26| - |39|A15|FRONT_COLLISION||
|rouge|BACK||27| - |38|A14|FRONT_COLLISION||
|marron|BACK||28| - |37||FRONT_COLLISION||
|noir|BACK||29| - |36||BACK_COLLISION||
|blanc|BACK||30| - |35|TX8|BACK_COLLISION||
|gris|BACK||31| - |34|RX8|BACK_COLLISION||
|violet|BACK||32| SD_CARD |33||BACK_COLLISION||

* COLLISION

|XSHUT|SCL|SDA|GND|VIN|
|----|----|----|---|---|

* I2C SLAVE

|SCL|SDA|GND|VIN|
|----|----|---|---|
