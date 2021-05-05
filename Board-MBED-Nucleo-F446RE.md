# Documentation

* https://www.st.com/en/evaluation-tools/nucleo-f446re.html

* https://os.mbed.com/platforms/ST-Nucleo-F446RE/

# Compiler

 * [gcc-arm-none-eabi-9-2019-q4-major](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads/9-2019-q4-major)

# PINOUT

|PMX|NAME|CN7|CN7|CN6 (Arduino*)|NAME| NUCLEO-F446RE |NAME|CN5 \n (Arduino*)|CN10|CN10|NAME|PMX|
|--|--|--|--|--|--|-----|--|--|--|--|--|--|
|--|PC10|1|2|/|PC11|-----|PC9|/|1|2|PC8|--|
|--|PC12|3|4|/|PD2|-----|PB8 (*D15) |10|3|4|PC6|--|
|--|VDD|5|6|/|E5V|-----|PB9 (*D14) |9|5|6|PC5|--|
|--|BOOT0|7|8|/|GND|-----|AVDD (*AVDD ) |8|7|8|U5V|--|
|--|NC|9|10|1|NC|-----|GND (*GND) |7|9|10|NC|--|
|--|NC|11|12|2|IOREF|-----|PA5 (*D13) |6|11|12|PA12|USB D+ LOG|
|--|PA13|13|14|3|RESET|-----|PA6 (*D12) |5|13|14|PA11|USB D- LOG|

SDA => JAUNE / BLEU
SCL => BLANC / VERT


(CN10 14) PA11: USB D-
(CN10 12) PA12: USB D+(CN10 20) GND 

(CN5 4) PA7: TIMER 3 chan2 (codeur 1) AF2
(CN10 4) PC6: TIMER 3 chan1 (codeur 1) AF2

(D13 CN5 6) PA5 AF1: TIMER 2 chan1 (codeur 2) => esial par  PA0
(D14 CN5 9) PB9 AF1: TIMER 2 chan2 (codeur 2) => esial par  PA1 

(D10 CN5 3) PB6: I2C1 SCL (md22) 
(CN7 21)  PB7: I2C1 SDA (md22) 

E5V: du 5V pour alimenter la carte. 

SERIAL2 (celui par défaut en USB)

(D6 CN9 7) PB10: I2C2 SCL (Mag ENCODERS)
(D3 CN9 4) PB3: I2C2 SDA (Mag ENCODERS)

SERIAL4 (Serial CArte linux)
(A1 CN8 2) PA1 RX SERIAL4
(A0 CN8 1) PA0 TX SERIAL4

Resterait I2C3 disponible 
(D7 CN9 8) PA8  I2C3 SCL  AF4 
ou (CN10 1) PC9 I2C3 SDA  AF4
ou PB4 I2C3 SDAAF4 

LED D12 CN5 5 PA6 (a la place de D13 par default) ?? 
et éventuellement le shield qu'il faudra mettre à la masse... ).
 * un connecteur pour la MD22, i2c sda, i2c scl, masse et +5V.


