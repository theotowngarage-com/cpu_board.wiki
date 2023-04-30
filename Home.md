Welcome to the cpu_board wiki!

Here is a link to the high level drawio for the [multi-purpose register module](https://drive.google.com/file/d/1njdKnC4oqThf9Xs5aNEG1K8_4_6_Sckl/view?usp=drivesdk)


| IC's used |
| --------- |
LEDs - [Red](https://www.digikey.dk/en/products/detail/creeled-inc/JE2835AHR-N-0001A0000-N0000001/16671675) [Green](https://www.digikey.dk/en/products/detail/lumileds/L135-G525003500000/5877576) [Blue](https://www.digikey.dk/en/products/detail/creeled-inc/JE2835ARY-N-0002A0000-N0000001/16671678) [White](https://www.digikey.dk/en/products/detail/osram-opto-ams-osram/GW-QTLTS2-QM-H2H8-XX55-1-65-R33/14617396) - [Mouser LED search] - [RED 3216]
D Flip Flop - [74AHCT273N](https://www.ti.com/lit/ds/symlink/cd74hc273.pdf?HQS=TI-null-null-alldatasheets-df-pf-SEP-wwe) - [74AHCT273D,118](https://www.digikey.dk/en/products/detail/nexperia-usa-inc/74AHCT273D-118/1229688)
Bus transceiver - [74HC245N](https://assets.nexperia.com/documents/data-sheet/74HC_HCT245.pdf) - [SMD search](https://www.digikey.dk/en/products/filter/logic/buffers-drivers-receivers-transceivers/704?s=N4IgjCBcoCwdIDGUBmBDANgZwKYBoQB7KAbRACYAGcgVgE4B2EAXQIAcAXKEAZQ4CcAlgDsA5iAC%2BBcjCYJkkdNnxFSIODRoAOSi3ZdIvASPFSKDAGxRQCpbgLFIZTQ0sgCFsAGYvMd%2BAs6SkorAjBAyjA6fypyLQYvPRBObj4hMUkwui1o%2BVRMe1UnEF1mMwBaGmskfOUHNXIWCTMrBEEAE25ysEj-FMN-DgBPNhxuNCxkZqA) - [74HC245D](https://www.digikey.dk/en/products/detail/toshiba-semiconductor-and-storage/74HC245D/6109171)
D Latch - 74HC373 - [SMD search](https://www.digikey.dk/en/products/filter/logic/latches/708?s=N4IgjCBcoCwdIDGUBmBDANgZwKYBoQB7KAbRDgDYAGOEAXQIAcAXKEAZWYCcBLAOwDmIAL4EATDADsUUMkjps%2BIqRABmOJIoQGIFm069BI8ZplJUmXAWKQyAVjuTTBOxQCcYCiAKe3VKl7iVGIAHJKq9EyskBzc-EKi4G4hbmZyClbKtiBU9IkAtHZpForWKmJ5BPleCHLcAK5KNmQVBBF0BRG1UA1NKmC5HVUV3ZC9ZdlFHYk1oDwAJmz5AxBRbN4gzACejDhsaFjIwsJAA) - [SN74AHC573PWR](https://www.digikey.dk/en/products/detail/texas-instruments/SN74AHC573PWR/276748)
555 Timer - [TLC555CDR (SMD)](https://www.digikey.dk/en/products/detail/texas-instruments/TLC555CDR/276979)
3 to 8 Line Decoder - [74HC138](https://www.ti.com/lit/ds/schs147i/schs147i.pdf?ts=1629877987762&ref_url=https%253A%252F%252Fwww.google.com%252F) - SMD [74HC138D,653](https://www.digikey.dk/en/products/detail/nexperia-usa-inc/74HC138D-653/763001)
EEPROM [AT28C64B-15PU](https://www.mouser.dk/datasheet/2/268/doc0270-1108115.pdf)
EEPROM [AT28C256-15PU](https://ww1.microchip.com/downloads/en/DeviceDoc/doc0006.pdf) - SMD [AT28BV256-20JU-T](https://www.digikey.dk/en/products/detail/microchip-technology/AT28BV256-20JU-T/6834173)
AND - [74HC08](https://www.mouser.com/datasheet/2/308/74HC08.REV1-102589.pdf) - SMD [SN74LVC1G3208DCKR] and [74HC08D,653]
OR - [74HCT32](https://www.ti.com/lit/ds/symlink/sn74hct32.pdf?ts=1630481289619&ref_url=https%253A%252F%252Fwww.google.com%252F) - SMD [SN74LVC1G3208DCKR] & [SN74HCT32DR]
NOR - [74HC02](https://assets.nexperia.com/documents/data-sheet/74HC_HCT02.pdf) - SMD [SN74HC02DR] or [SN74LS51NSR]
NOT - [74HCT04](https://www.ti.com/lit/ds/symlink/sn74hct04.pdf) - SMD [SN74LS51NSR]
NAND - 74HC00 - SMD [SN74LS51NSR]
XOR - [74HC86](https://www.ti.com/lit/ds/symlink/sn54hc86.pdf?ts=1629882475986&ref_url=https%253A%252F%252Fwww.google.com%252F) - SMD [74HC86D,653](https://www.digikey.dk/en/products/detail/nexperia-usa-inc/74HC86D-653/763100)
XNOR - SMD [HEF4077BT](https://www.digikey.dk/en/products/detail/nexperia-usa-inc/HEF4077BT-653/1156430)
Presettable Counter - [74HC191E](https://assets.nexperia.com/documents/data-sheet/74HC191.pdf) - [SMD Search](https://www.digikey.dk/en/products/filter/counters-dividers/731?s=N4IgjCBcoEwCwHYqgMZQGYEMA2BnApgDQgD2UA2iAMxgCcCAbAAwgC6xADgC5QgDKXAE4BLAHYBzEAF9idABy1kINJCx4ipCiBasZIALQBWJSrUFiZSJRhs9%2BuCYw5zmq%2BDAtichreL6f0MpQQgCuGpbWIMRUtno2bnAABABGwlyJKCQholz4gmzEAaDCACa8%2Bh4QnDyQIFEgXACeHPi8mLhoUlJAA) - SMD [SN74HC191DR]
Counter - [74HC4040NE4](https://assets.nexperia.com/documents/data-sheet/74HC_HCT4040.pdf) - SMD [74VHC4040FT]
Adder - SMD [74HCT283](https://www.digikey.dk/en/products/detail/texas-instruments/CD74HCT283M96/1507782)
SRAM - [AS6C6264](https://www.mouser.dk/datasheet/2/12/Alliance%20Memory_64K_AS6C6264v2.0July2017-1144693.pdf) - SMD 256K [AS6C62256-55SINTR](https://www.digikey.dk/en/products/detail/alliance-memory-inc/AS6C62256-55SINTR/4498610)

[Mouser LED search]: https://www.mouser.dk/c/optoelectronics/led-lighting/led-emitters/standard-leds-smd/?q=led%200603&package%20%2F%20case=0603%20%281608%20Metric%29&vf%20-%20forward%20voltage=2%20V~~3.8%20V&rp=optoelectronics%2Fled-lighting%2Fled-emitters%2Fstandard-leds-smd%7C~Vf%20-%20Forward%20Voltage
[RED 3216]: https://www.mouser.dk/ProductDetail/Stanley-Electric/FKR1105W-TR?qs=byeeYqUIh0P%2FONMUV0vOqw%3D%3D
[SN74HC02DR]: https://www.digikey.dk/en/products/detail/texas-instruments/SN74HC02DR/276831
[74VHC4040FT]: https://www.digikey.dk/en/products/detail/toshiba-semiconductor-and-storage/74VHC4040FT/5155784
[SN74HC191DR]: https://www.digikey.dk/en/products/detail/texas-instruments/SN74HC191DR/562908
[SN74HCT32DR]: https://www.digikey.dk/da/products/detail/texas-instruments/SN74HCT32DR/562939
[74HC08D,653]: https://www.digikey.dk/da/products/detail/nexperia-usa-inc/74HC08D-653/762990
[CD4019BNSR]: https://www.digikey.dk/en/products/detail/texas-instruments/CD4019BNSR/1690847
[SN74LVC1G3208DCKR]: https://www.digikey.dk/en/products/detail/texas-instruments/SN74LVC1G3208DCKR/740519
[MC10EL05DR2G]: https://www.digikey.dk/en/products/detail/onsemi/MC10EL05DR2G/1477959
[SN74LS51NSR]: https://www.digikey.dk/en/products/detail/texas-instruments/SN74LS51NSR/1590663