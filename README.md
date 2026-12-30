# Public Bookcase Monitor - device software

Team 9, IPIE WS 26/27, THM Friedberg

Firmware for a battery-powered LoRaWAN device that weighs a shelf of a
public bookcase and reports when books are taken or added.

- Board: Heltec WiFi LoRa 32 V3
- Build: open this folder in VS Code with PlatformIO and click Build
- Hardware: KiCad schematic in `hardware/schematic` (Rev A, based on wiring Rev E)

## Sensors and actuators
- Door: MC-38 reed switch (GPIO2)
- Weight: 10 kg load cell + HX711 (DT GPIO7, SCK GPIO6)
- Climate: AHT20 + BMP280 (I2C, SDA GPIO4, SCL GPIO5)
- Light: BH1750 / GY-302 (I2C)
- Display: 1.54" e-paper (SPI, GPIO39-42, 47, 48)
- LED strip: 5 V via IRLZ44N MOSFET (GPIO35)

## Folder structure
- `src/` - firmware
- `hardware/schematic/` - KiCad project + PDF

## Status
- [x] First board program compiles
- [x] KiCad schematic Rev A done (ERC: 0 errors)
- [ ] First board program runs on the board
- [ ] Door sensor, HX711, AHT20+BMP280, light sensor, LED, e-paper tested
- [ ] LoRaWAN message received in TTN# Public Bookcase Monitor - device software

Team 9, IPIE WS 26/27, THM Friedberg

Firmware for a battery-powered LoRaWAN device that weighs a shelf of a
public bookcase and reports when books are taken or added.

- Board: Heltec WiFi LoRa 32 V3
- Build: open this folder in VS Code with PlatformIO and click Build
- Hardware: KiCad schematic in `hardware/schematic` (Rev A, based on wiring Rev E)

## Sensors and actuators
- Door: MC-38 reed switch (GPIO2)
- Weight: 10 kg load cell + HX711 (DT GPIO7, SCK GPIO6)
- Climate: AHT20 + BMP280 (I2C, SDA GPIO4, SCL GPIO5)
- Light: BH1750 / GY-302 (I2C)
- Display: 1.54" e-paper (SPI, GPIO39-42, 47, 48)
- LED strip: 5 V via IRLZ44N MOSFET (GPIO35)

## Folder structure
- `src/` - firmware
- `hardware/schematic/` - KiCad project + PDF

## Status
- [x] First board program compiles
- [x] KiCad schematic Rev A done (ERC: 0 errors)
- [ ] First board program runs on the board
- [ ] Door sensor, HX711, AHT20+BMP280, light sensor, LED, e-paper tested
- [ ] LoRaWAN message received in TTN
