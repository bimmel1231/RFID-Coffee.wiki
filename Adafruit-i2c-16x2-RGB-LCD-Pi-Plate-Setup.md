# Setup LCD
LCD hook-up diagram: https://learn.adafruit.com/system/assets/assets/000/003/861/original/raspberry_pi_pilcdplate.png?1396802991
*******************************************
## Install Python code

     git clone https://github.com/adafruit/Adafruit_Python_CharLCD.git
     cd Adafruit_Python_CharLCD
     sudo python setup.py install

### Test the LCD

     cd examples
     sudo python char_lcd_plate.py

## Wiring

     5V LCD --> 5V DCPower RPI (Pin #02)

     3.3V LCD--> 3.3V RPI (Pin #01) _not clear why needed_

     SDA LCD --> GPIO02 (SDA1, I2C, Pin #03) 

     SCL LCD --> GPIO05 (SCL1, I2C, Pin #05)
