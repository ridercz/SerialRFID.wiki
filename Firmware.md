The firmware (`ReaderFirmware` project) is a standard Arduino sketch, using the [RFID library](https://github.com/miguelbalboa/rfid) and loosely based on one of examples for that library. The project is designed for [Visual Micro Arduino IDE for Visual Studio](http://www.visualmicro.com/), but can be open with vanilla Arduino IDE easily.

## Beeper
The sketch expects piezzo beeper on pin 3. You can change the pin number on the `#define BUZZER_PIN 3` line. If you don't want to connect beeper, remove this line.

The device will beep on three occassions:
* After initialization is completed (3-5 seconds after connection), it plays short 3-tone melody.
* When card is successfully read, it beeps 1200 Hz for 200 ms.
* When card reading fails, it beeps 500 Hz for 500 ms.