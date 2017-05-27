## Components required
* MFRC522/RC522 reader module
* Arduino Nano (you can use any Arduino compatible board, but the casing expects Nano)
* Piezzo beeper (optional)

## Hardware connection

| Signal    | MFRC522  | Uno / 101   | Mega    | Nano v3 |Leonardo / Micro | Pro Micro |
|-----------|----------|-------------|---------|---------|-----------------|-----------|
| RST/Reset | RST      | 9           | 5       | D9      | RESET / ICSP-5  | RST       |
| SPI SS    | SDA      | 10          | 53      | D10     | 10              | 10        |
| SPI MOSI  | MOSI     | 11 / ICSP-4 | 51      | D11     | ICSP-4          | 16        |
| SPI MISO  | MISO     | 12 / ICSP-1 | 50      | D12     | ICSP-1          | 14        |
| SPI SCK   | SCK      | 13 / ICSP-3 | 52      | D13     | ICSP-3          | 15        |

| Signal      | Arduino (all models) |
|-------------|----------------------|
| MFRC522 3V3 | 3V3                  |
| MFRC522 GND | GND                  |
| Buzzer +    | D3                   |
| Buzzer -    | GND                  |

