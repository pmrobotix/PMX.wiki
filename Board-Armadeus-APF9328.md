# Carte Armadeus APF9328 + devLight V2.1

![](http://www.armadeus.com/wiki/images/thumb/2/2f/APF-recto.jpg/300px-APF-recto.jpg)
![](https://9ea1ab18-a-62cb3a1a-s-sites.googlegroups.com/site/pmrobotix/home/wiki-img/ElecArmadeus_APF9328.jpg)

# L'alimentation dans le bons sens

  * For devLight V2 : Use +5Vdc to +7Vdc input voltage, [Pour ne pas se tromper...](http://www.armadeus.com/wiki/index.php?title=Development_boards_power_supply)
  * For all development boards: **+ is in the middle of the connector, - on the side**

![](http://www.armadeus.com/wiki/images/7/7a/DevFull_Power_Supply_Connector.jpg)
![](http://www.armadeus.com/wiki/images/c/cd/Power_Supply_Symbol.png)

# La carte APF9328 de chez [Armadeus Systems](http://www.armadeus.com) #

Le lien vers l'association qui en découle [Armadeus Project Wiki](http://www.armadeus.org)

## Les spécifications 

| **Processor** | **ADC** |
|:--------------|:--------|
|    MC9328L(i.MXL) ARM920T 200MHz (Freescale)| 8 channels 10bits 10MHz with internal fifo (can be removed on demand)|
| **RAM**       | **FPGA** |
|    8/16 Mo 32bits @ 100MHz|   Xilinx Spartan3 with 200k gates (50k FPGA or 400k FPGA optional)|
| **Flash**     | **Power supply** |
|    4/8/16 Mo 16bits @ 100MHz| +3.3V supply 5%. typical power consumption: 300mW (without the FPGA)|
| **Peripherals** |    Two power saving modes|
|    1 x RS232 (RX/TX)| **Environment** |
|    1 x RS232 TTL levels (RX, TX, CTS, RTS)| Cooling : None for temperature below 60°C**.**|
|    1 x I2C    | Operating temperature range: 0..60°C (without cooling)|
|    2 x SPI    | Storage temperature range: -10..70°C |
|    1 x SSI (High speed synchronous serial port)| Humidity 5-90%|
|    1 x USB 1.1 slave only with level converter| **Mechanical Overview** |
|    1 x Ethernet 10/100 Mbits (no RJ45 connector)| Dimensions: 71mm (2.8") x 39mm (1.55")|
|    1 x SD/MMC | **Ethernet**  |
|    1 x RTC (no battery)| 10/100Mbits (can be removed on demand)| **DAC**       |
|    1 x PWM 16bits resolution|  2 channels 10bits 400kHz (can be removed on demand)|
|    2 x Timer 32 bits with input capture/output compare|
|    1 x Watchdog. Adjustable timeout between 0.5s and 64s (0.5s step)|
|    LCD controller up to 640x512 (64K colors)|
|    CSI (CMOS sensor interface)|
|    97 total I/O pins multiplexed with most dedicated functions for pin efficiency (GPIO)|
|    JTAG (Debug (ICE) and test)|

## La documentation

  * [DataSheet DevLightv2](http://www.armadeus.com/_downloads/apf9328DevLight/)
  * [DataSheet APF9328](http://www.armadeus.com/_downloads/apf9328/documentation/dataSheet_APF9328.pdf)
  * [System Processor MC9328MX1 DataSheet: Technical Data](http://www.freescale.com/files/32bit/doc/data_sheet/MC9328MX1.pdf)
  * [System Processor MC9328MX1 DataSheet: Reference Manual](http://www.freescale.com/files/32bit/doc/ref_manual/MC9328MX1RM.pdf?fpsp=1&WT_TYPE=Reference%20Manuals&WT_VENDOR=FREESCALE&WT_FILE_FORMAT=pdf&WT_ASSET=Documentation)

## DevLightV2 - Config électronique
  * **Pour les DAC** : DAC\_REF: corresponds to REF (pin 6) on Max5821. It's the reference voltage (max value that will be achieved by outputs). This input should be connected to a voltage reference between 0 and 3,3V.
    * Connect DAC\_REF to 3,3V

  * **Pour les ADC** : Connect #EOC pin (End Of Conversion) and #CNVST pin (conversion start) to two i.MXL GPIOs. By default the driver is using:
    * PA13 (CSI\_HSYNC) for #EOC
    * and PA14 (CSI\_PIXCLK) for #CNVST

## Kernel

Le kernel actuel (uname -a) : Linux armadeus Linux-2.6.29.6

***

Cliquer ici pour retrouver la [dernière version du kernel installé et la configuration de la carte linux](DevEnv-Armadeus-Configuration)