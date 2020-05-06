# Carte Armadeus OPOS6UL + OPOS6UL-dev

![](http://www.opossom.com/english/contents/02__products/01__processor_boards/06__opos6ul/images/opos6ul.png)

 * [http://www.opossom.com/english/products-processor_boards-opos6ul.html]( http://www.opossom.com/english/products-processor_boards-opos6ul.html)


![](http://www.opossom.com/english/contents/02__products/02__development_boards/05__opos6ul_dev/images/opos6ul_dev.png)

 * [http://www.opossom.com/english/products-development_boards-opos6ul_dev.html](http://www.opossom.com/english/products-development_boards-opos6ul_dev.html)

 * [Datasheet](http://www.opossom.com/_downloads/opos6ul_dev/documentation/datasheet_opos6ul_Dev.pdf)

 * [Wiki Armadeus support](http://www.armadeus.org/wiki/index.php?title=Main_Page)

# Alimentation

**Input voltage: 12Vdc 0.5A max**

![](http://www.armadeus.com/wiki/images/7/7a/DevFull_Power_Supply_Connector.jpg)

# Pinouts PMX 

## Raspberry Extension (J3)


| **Pin iMX ball name** | **Raspberry PI name PinC** | PMX |  **Pin iMX ball name** | **Raspberry PI name PinC** | PMX |
|:--------------| PMX |:--------|:--------|:--------| PMX |
| 1 | +3V3 Power | PMX | 2 | +5V Power | PMX |
| 3 | UART5_RX_DATA GPIO2/SDA1 | PMX | 4|  +5V Power| PMX | 
| 5 | UART5_TX_DATA GPIO3/SCL1 | PMX | 6 | GND Power| PMX | 
| 7 | GPIO9 GPIO4/GPIO_GCLK | PMX | 8| UART2_TX_DATA GPIO14/TXD0| PMX | 
| 9 | GND Power | PMX | 10 | UART2_RX_DATA GPIO15/RXD0| PMX | 
| 11 | UART3_TX_DATA GPIO17/GPIO_GEN0 | PMX | 12 | GPIO8 GPIO18/GPIO_GEN1| PMX | 
| 13 | UART3_RX_DATA GPIO27/GPIO_GEN2 | PMX | 14 | GND Power| PMX |
| 15 | NAND_RE_B GPIO22/GPIO_GEN3 | PMX | 16 | UART1_CTS_B GPIO23/GPIO_GEN4| PMX | 
| 17 | +3V3 Power | PMX | 18 | UART1_RTS_B GPIO24/GPIO_GEN5| PMX | 
| 19 | NAND_DATA05 GPIO10/SPI_MOSI | PMX | 20 | GND Power| PMX |
| 21 | NAND_DATA06 GPIO9/SPI_MISO | PMX | 22 | NAND_WE_B GPIO25/GPIO_GEN6| PMX |
| 23 | NAND_DATA04 GPIO11/SPI_CLK | PMX | 24 | NAND_DATA07 GPIO8/SPI_CE0_N| PMX | 
| 25 | GND Power | PMX | 26 | NAND_DATA01 GPIO7/SPI_CE1_N| PMX |
| 27 | UART4_RX_DATA ID_SD | PMX | 28 | UART4_TX_DATA ID_SC| PMX | 
| 29 | TAMPER4 GPIO5 | PMX | 30 | GND Power| PMX | 
| 31 | TAMPER5 GPIO6 | PMX | 32 | TAMPER0 GPIO12| PMX | 
| 33 | TAMPER6 GPIO13 | PMX | 34 | GND Power| PMX | 
| 35 | TAMPER7 GPIO19 | PMX | 36 | TAMPER1 GPIO16| PMX | 
| 37 | TAMPER8 GPIO26 | PMX | 38 | TAMPER2 GPIO20| PMX | 
| 39 | GND Power | PMX | 40 | TAMPER3 GPIO21| PMX | 




# Compilation du noyau linux et Configuration de la carte
[Voir ici pour la compilation du noyau linux](DevEnv-OPOS6UL-Compilation)

[Voir ici pour la configuration](DevEnv-OPOS6UL-Configuration)