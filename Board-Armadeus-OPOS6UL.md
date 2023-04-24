# Carte Armadeus OPOS6UL + OPOS6UL-dev

![](http://www.opossom.com/english/contents/02__products/01__processor_boards/06__opos6ul/images/opos6ul.png)

 * [http://www.opossom.com/english/products-processor_boards-opos6ul.html]( http://www.opossom.com/english/products-processor_boards-opos6ul.html)


![](http://www.opossom.com/english/contents/02__products/02__development_boards/05__opos6ul_dev/images/opos6ul_dev.png)

 * [http://www.opossom.com/english/products-development_boards-opos6ul_dev.html](http://www.opossom.com/english/products-development_boards-opos6ul_dev.html)

 * [Datasheet](http://www.opossom.com/_downloads/opos6ul_dev/documentation/datasheet_opos6ul_Dev.pdf)

 * [Wiki Armadeus support](http://www.armadeus.org/wiki/index.php?title=Main_Page)

# Alimentation

**Input voltage: 7V-12V dc 0.5A max**

![](http://www.armadeus.com/wiki/images/7/7a/DevFull_Power_Supply_Connector.jpg)

# Communication serial

 * Drivers Windows 10 et linux [FTDI 2.12.28](http://www.ftdichip.com/)

 * Connexion avec [kermit](http://www.armadeus.org/wiki/index.php?title=Kermit)

To avoid using sudo or root, add your user (here mylogin) in dialout group:
```
$ sudo adduser mylogin dialout
```

Edit/Create .kermrc file in your $HOME/ directory (ex: /home/james/.kermrc) and fill it with:
```
#set line /dev/ttyS0
set line /dev/ttyUSB0
set speed 115200
set carrier-watch off
set handshake none
set flow-control none
robust
set file type bin
set file name lit
set rec pack 1000
set send pack 1000
set window 5
set transmit linefeed on
```
# Pinouts PMX 

## Raspberry Pi Extension (J3) compatible connector

See [wiki OPOS6ULDev Connectors](http://www.armadeus.org/wiki/index.php?title=OPOS6ULDev#Connectors)

| **iMX ball pin**|**Raspberry PI pin**| **PMX pin** |**iMX ball pin**|**Raspberry PI pin**|**PMX pin**|
|----|---|---|----|---|---|
| 1 | +3V3 Power | I2C2_3V3 | 2 | +5V Power | -|
| 3 | UART5_RX_DATA GPIO2/SDA1 | I2C2_SDA (Bus1) | 4|  +5V Power| -| 
| 5 | UART5_TX_DATA GPIO3/SCL1 | I2C2_SCL (Bus1) | 6 | GND Power| I2C2_GND / UART2_GND | 
| 7 | GPIO9 GPIO4/GPIO_GCLK | -| 8| UART2_TX_DATA GPIO14/TXD0| UART2_TX /dev/ttymxc1 | 
| 9 | GND Power | SPI_GND | 10 | UART2_RX_DATA GPIO15/RXD0| UART2_RX /dev/ttymxc1 | 
| 11 | UART3_TX_DATA GPIO17/GPIO_GEN0 |   | 12 | GPIO8 GPIO18/GPIO_GEN1| -| 
| 13 | UART3_RX_DATA GPIO27/GPIO_GEN2 |   | 14 | GND Power| UART1_GND |
| 15 | NAND_RE_B GPIO22/GPIO_GEN3 | -| 16 | UART1_CTS_B GPIO23/GPIO_GEN4| UART1 | 
| 17 | +3V3 Power | I2C1_3V3 SPI_3V3 | 18 | UART1_RTS_B GPIO24/GPIO_GEN5| UART1 | 
| 19 | NAND_DATA05 GPIO10/SPI_MOSI | SPI_MOSI | 20 | GND Power| -|
| 21 | NAND_DATA06 GPIO9/SPI_MISO | SPI_MISO| 22 | NAND_WE_B GPIO25/GPIO_GEN6| -|
| 23 | NAND_DATA04 GPIO11/SPI_CLK | SPI_CLK| 24 | NAND_DATA07 GPIO8/SPI_CE0_N| -| 
| 25 | GND Power | I2C1_GND| 26 | NAND_DATA01 GPIO7/SPI_CE1_N| -|
| 27 | UART4_RX_DATA ID_SD | I2C1_SDA (Bus0)| 28 | UART4_TX_DATA ID_SC| I2C1_SCL (Bus0)| 
| 29 | TAMPER4 GPIO5 GPIO5_IO04| LED5 n°132| 30 | GND Power| -| 
| 31 | TAMPER5 GPIO6 GPIO5_IO05 | LED4 n°133| 32 | TAMPER0 GPIO12 GPIO5_IO00| GPIO n°128 | 
| 33 | TAMPER6 GPIO13 GPIO5_IO06 | LED3 n°134| 34 | GND Power| -| 
| 35 | TAMPER7 GPIO19 GPIO5_IO07 | LED2 n°135 | 36 | TAMPER1 GPIO16 GPIO5_IO01| LED6 n°131| 
| 37 | TAMPER8 GPIO26 GPIO5_IO08 | LED1 n°136| 38 | TAMPER2 GPIO20 GPIO5_IO02| LED7 n°130| 
| 39 | GND Power | LED-GND | 40 | TAMPER3 GPIO21 GPIO5_IO03 | LED8 n°129| 


## OPOS6UL dev Connector (J21)


|Pin |Description |Type |Pin |Description |Type|
|----|---|---|----|---|---|
|1 |DOTCLK |GPIO3_IO00 n°64|2 |+3V3 Power | |
|3 |Not connected | | 4 |+5V Power | |
|5 |Not connected | | 6 | |GPIO4_10 n°106|
|7 |Not connected | | 8 |LCD_ENABLE |GPIO3_IO01 n°65|
|9 |Not connected | | 10 |LCD_HSYNC |GPIO3_IO02 n°66|
|11 |GND Power| | 12 |LCD_VSYNC |GPIO3_IO03 n°67|
|13 |LCD_D1 |I2C3_SCL (Bus2) GPIO3_IO06 |14 |GND Power| |
|15 |LCD_D3 |I2C4_SCL (Bus3) GPIO3_IO08 |16 |LCD_D2 |I2C4_SDA (Bus3) GPIO3_IO07|
|17 |LCD_D5 |GPIO3_IO10 n°74 |18 |LCD_D4 |GPIO3_IO09 n°73|
|19 |LCD_D7 |GPIO3_IO12 n°76|20 |LCD_D6 |GPIO3_IO11 n°75|
|21 |LCD_D9 |GPIO3_IO14 n°78|22 |LCD_D8 |GPIO3_IO13 n°77|
|23 |LCD_D11 |GPIO3_IO16 n°80|24 |LCD_D10 |GPIO3_IO15 n°79|
|25 |LCD_D14 |GPIO3_IO19 n°83|26 |LCD_D13 |GPIO3_IO18 n°82|
|27 |LCD_D16 |GPIO3_IO21 n°85|28 |LCD_D15 |GPIO3_IO20 n°84|
|29 |LCD_D17 |GPIO3_IO22 n°86|30 |GND Power| |
|31 |LCD_D0| I2C3_SDA (Bus2) GPIO3_IO05 |32 |LCD_D12 |GPIO3_IO17 n°81|
|33 |GND Power| |34 |GND Power| |
|35 |NC | | 36 |NC| | |
|37 |Touch X+ |Analog ADC4 |38 |Touch Y+ |Analog ADC2|
|39 |Touch X- |Analog ADC3 |40 |Touch Y- |Analog ADC1|

# Compilation du noyau linux et Configuration de la carte
[Voir ici pour la compilation du noyau linux](DevEnv-OPOS6UL-Compilation)

[Voir ici pour flasher la carte à partir du BIOS](DevEnv-OPOS6UL-BIOS)

[Voir ici pour la configuration de la debian](DevEnv-OPOS6UL-Configuration)