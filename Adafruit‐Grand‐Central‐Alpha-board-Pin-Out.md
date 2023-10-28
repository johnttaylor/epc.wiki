# Work in progress ....

## ICSP Header (SPI header near the MCU)
| Header Pin# | MCU Pin | Arduino/BSP Symbol |Type | Function |
| :---------: | :-----: | :---------: | :--: | :------: |
| 1 | PD11 | PIN_SPI_MISO | in | Not-Used |
| 2 | PD09 | PIN_SPI_SCK | out | SCLK for the LCD Controller|
| 3 | RESET | --- | in | Not-Used |
| 4 | --- | --- | PWR| 5V |
| 5 | PD08 | PIN_SPI_MOSI | out | MOSI for the LCD Controller |
| 6 | --- | --- | GND | Ground |

## IOH Header (Digital Pins 13-8)
| Header Pin# | MCU Pin | Arduino/BSP Symbol |Type | Function |
| :---------: | :-----: | :---------: | :--: | :------: |
| SCL | PB21 | PIN_WIRE_SCL | out | SCLK I2C |
| SDA | PB20| PIN_WIRE_SDA | bi-directional | DATA I2C |
| AREF | PA03 | --- | Analog Reference | Not-Used |
| GND | --- | ---| GND | Ground |
| 13 | PB01 | PIN_BUTTON_A | in | Input Button A |
| 12 | PB00 | PIN_BUTTON_B | in | Input Button B |
| 11 | PB23 | PIN_BUTTON_X | in | Input Button X |
| 10 | PB22 | PIN_BUTTON_Y | in | Input Button Y |
| 9 | PB02 | --- | ---| Not-Used |
| 8 | PB18 | PIN_CS_LCD | out| CS to the LCD Controller |

## IOL Header (Digital Pins 7-0)
| Header Pin# | MCU Pin | Arduino/BSP Symbol |Type | Function |
| :---------: | :-----: | :---------: | :--: | :------: |
| 7 | PD21 | PIN_RESET_LCD | out | Reset LCD Controller |
| 6 | PD20 | PIN_DC_LCD | out | DC for the LCD Controller |
| 5 | PC21 | PIN_PWM_LED_RED | out | PWM RGB-LED: RED |
| 4 | PC20 | PIN_PWM_LED_GREEN | out | PWM RGB-LED: GREEN |
| 3 | PC19 | PIN_PWM_LED_BLUE | out | PWM RGB-LED: BLUE |
| 2 | PC18 | PIN_PWM_LCD_BACKLIGHT | out | PWM LCD Backlight |
