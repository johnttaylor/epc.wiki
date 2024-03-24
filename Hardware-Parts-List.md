# Minimum hardware required for the "pancake board"
* MCU eval board
  * [ST NUCLEO-F413ZH](https://www.st.com/en/evaluation-tools/nucleo-f413zh.html) OR [Adafruit Grand Central M4 Express](https://www.adafruit.com/grandcentral)
* LCD Display with buttons and RGB LED
  * [Pico Display Pack](https://shop.pimoroni.com/products/pico-display-pack?variant=32368664215635) from [Pimoroni](https://shop.pimoroni.com/)
  * __Note:__ the application will run - albeit with no UI - if no LCD is connected to the MCU
* Serial EEPROM (I2C)
  * [Sparkfun](https://www.sparkfun.com/) [64K EEPROM](https://www.sparkfun.com/products/18355)
  * __Note:__ The AJAX application will fail its POST test if no EEPROM is connected.
* Temperature sensor: 10K 3950 Ohm NTC Thermistor 
  * From [Amazon](https://www.amazon.com/KOKISO-Thermistor-Temperature-Precision-Conditioner/dp/B0B4WYJD86/ref=sr_1_4?crid=J9ZW4ZSC6IJV&dib=eyJ2IjoiMSJ9.TkOQsAxuFA2zhxs-Y6X22NXBgK9liYbwa8iLKYZ6fPGNrYJYXNHFdOGOuSSJcPKZb5XYHodOmehWua6QvyEiwIiDJZ3cFqrb82MfFWw2YIsRhUvRXW8il0-v2hzcskGX1S62-VpFk9ebwe3DiuYW8VLC6VsgWW7hUY9jZrBEeGw4b3NLF6M3G_6zmDnkOUzacBlOnOqLtCsmJ9lW4KRtpYuly3ajMPFdJRT8OSxzbweB5FI9XYF9Sodiqly9uGU-DfwxdEj034VRA5reY9EaAfbiAx4k36hDAXS4-tHcZIw.VA3rotdOtxUBFtg3eqNnUk7KzJncPHZMoIgMiXyLoJg&dib_tag=se&keywords=10K+3950+Ohm+NTC+Thermistor+Temperature&qid=1711292577&s=industrial&sprefix=%2Cindustrial%2C434&sr=1-4)
  * __Note:__ The application will run - albeit with an active _no-temperature-sensor_ alert - if no temperature sensor is connected.
* 10K Ohm resistor (for the [temperature circuit](https://github.com/johnttaylor/epc/wiki/Temperature-Circuit))

# Heating Element and Fan
Since the Heating and Fan control is open loop at the electrical level, not connecting a heater and fan does not prevent the application from running.
 * Any variable capacity heating element that is controllable via 3.3V PWM signal can be used.
 * Temperature safety feedback.  A single normally high 3.3V Digital IO feedback to the MCU.  The safety circuit should assert (pull low) the IO signal when the heating element exceeds its high temperature limit. Once the htemperature's is within 'safe' limits, the circuit should de-assert (pull high) the IO signal.
 * Any variable speed fan that is controllable via 3.3V PWM signal can be used.