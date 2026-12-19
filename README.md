# AT24C256

An Arduino library for the AT24C256 I2C EEPROM, usable with other EEPROM ICs of the same family (same I2C protocol, page-write chunking).

## Features

- Read/write a single byte
- Read/write a block of data (`void*` buffer) of arbitrary length
- Automatically splits writes/reads into page-sized chunks (`EEPROM_PAGE_SIZE`, default 16 bytes) to respect the EEPROM's page boundaries

## Installation

1. Copy the `src/` folder into your Arduino `libraries/AT24C256` directory, or add this repository as a library in the Arduino IDE/PlatformIO.
2. `#include "at24c256.h"` in your sketch.

## Wiring

Connect the EEPROM's `SDA`/`SCL` pins to your board's I2C bus (with pull-up resistors), and set `A0`/`A1`/`A2` to configure the device's I2C address.

## API

```cpp
AT24C256(int deviceAddress);
```
Creates the driver and initializes the I2C bus (`Wire.begin()`). `deviceAddress` is the 7-bit I2C address of the EEPROM.

```cpp
void writeByte(uint16_t memoryAddress, byte data);
void readByte(uint16_t memoryAddress, byte *data);
```
Write/read a single byte at `memoryAddress`.

```cpp
void writeData(uint16_t memoryAddress, void *data, int len);
void readData(uint16_t memoryAddress, void *data, int len);
```
Write/read `len` bytes starting at `memoryAddress`, chunked automatically to fit the EEPROM's page size.

## Example

```cpp
#include <Wire.h>
#include "at24c256.h"

AT24C256 eeprom(0x50); // default AT24C256 I2C address

void setup() {
  Serial.begin(9600);

  eeprom.writeByte(0, 42);
  byte value;
  eeprom.readByte(0, &value);
  Serial.println(value); // 42

  char message[] = "Hello EEPROM";
  eeprom.writeData(10, message, sizeof(message));
  char buffer[sizeof(message)];
  eeprom.readData(10, buffer, sizeof(buffer));
  Serial.println(buffer); // Hello EEPROM
}

void loop() {}
```

## License

MIT License, see [LICENSE](LICENSE).
