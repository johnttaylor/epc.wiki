# Work in progress ....

## SPI Header (near the MCU)
| Header Pin# | MCU Pin | Arduino Pin |Type | Function |
| :---------: | :-----: | :---------: | :--: | :------: |
| 1 | PD11 | MISO| in | Not-Used |
| 2 | PD09| SCK | out | SCLK for the LCD Controller|
| 3 | --- | --- | --- | Not-Used |
| 4 | --- | --- | out | 5V |
| 5 | PD08 | MOSI | out | MOSI for the LCD Controller |
| 6 | --- | --- | GND | Ground |

## ?? Header
| Header Pin# | MCU Pin | Type | Function |
| :---------: | :-----: | :--: | :------: |
| 2 | PB8 | out | PWM LCD Backlight |
| 4 | PB9 | out | PWM RGB-LED: RED |
| 6 | --- | --- | not-used |
| 8 | GND | GND | Ground |
| 10 | PA5 | out | SCLK for the LCD Controller|
| 12 | PA6 | out | CS for the LCD Controller|
| 14 | PA7 | in| MOSI for the LCD Controller |
| 16| PD14| out | PWM RGB-LED: GREEN |
| 18 | PD15 | out | PWM RGB-LED: BLUE |
| 20 | PF12| out | DC for the LCD Controller |
| 2 | PF13| in | Input Button A |
| 4 | PE9 | in | Input Button B |
| 6 | PF11 | in | Input Button X |
| 9 | PF14 | in | Input Button Y |
| 10 | ---| --- | not-used |
| 12 | PF13| out | Reset LCD Controller |
| 4 | --- | out | 3.3V |
| 5| ---| out | 5V |
| 19 | PF1 | out | SCLK I2C |
| 21 | PF0| bi-directional | DATA I2C |
| 23| GND | GND | Ground |