# Work in progress ....

## ICSP Header (SPI header near the MCU)
| Header Pin# | MCU Pin | Arduino Symbol |Type | Function |
| :---------: | :-----: | :---------: | :--: | :------: |
| 1 | PD11 | PIN_SPI_MISO | in | Not-Used |
| 2 | PD09| PIN_SPI_SCK | out | SCLK for the LCD Controller|
| 3 | --- | --- | --- | Not-Used |
| 4 | --- | --- | PWR| 5V |
| 5 | PD08 | PIN_SPI_MOSI | out | MOSI for the LCD Controller |
| 6 | --- | --- | GND | Ground |

## IOH Header (Digital Pins 13-8)
| Header Pin# | MCU Pin | Arduino Symbol |Type | Function |
| :---------: | :-----: | :---------: | :--: | :------: |
| SCL | PB21 | PIN_WIRE_SCL | out | SCLK I2C |
| SDA | PB20| PIN_WIRE_SDA | bi-directional | DATA I2C |
| AREF | PA03 | --- | Analog Reference | Not-Used |
| GND | --- | ---| GND | Ground |
| 2 | PF13| in | Input Button A |
| 4 | PE9 | in | Input Button B |
| 6 | PF11 | in | Input Button X |
| 9 | PF14 | in | Input Button Y |
| 4 | --- | out | 3.3V |
| 5| ---| out | 5V |

## IOL Header (Digital Pins 7-0)
| Header Pin# | MCU Pin | Arduino Symbol |Type | Function |
| :---------: | :-----: | :---------: | :--: | :------: |
| 7 | PD21| out | Reset LCD Controller |
| 6 | PD20 | out | DC for the LCD Controller |
| 5 | PC21 | out | PWM RGB-LED: REG|
| 4 | PC20 | out | PWM RGB-LED: GREEN |
| 3 | PC19 | out | PWM RGB-LED: BLUE |
| 2 | PC18 | out | PWM Backlight LCD Controller |
