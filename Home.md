Welcome to the RFID-Coffee wiki!


# Used hardware

1. Raspberry Pi 2 Model B V1.1
2. Adafruit i2c 16x2 RGB LCD Pi Plate
3. Adafruit PN532 RFID

# Preparation
     sudo apt-get update
     sudo apt-get upgrade
     sudo apt-get install python-smbus
     sudo apt-get install i2c-tools
activate i2c via
     sudo raspi-config
or manually...
for details see: https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c 

    sudo apt-get install python-dev
    sudo apt-get install python-rpi.gpio
## Setup LCD
* LCD hook-up diagram: https://learn.adafruit.com/system/assets/assets/000/003/861/original/raspberry_pi_pilcdplate.png?1396802991
* Python code: https://github.com/adafruit/Adafruit_Python_CharLCD
### Wiring

     5V LCD --> 5V DCPower RPI (Pin #02)

     3.3V LCD--> 3.3V RPI (Pin #01) _not clear why needed_

     SDA LCD --> GPIO02 (SDA1, I2C, Pin #03) 

     SCL LCD --> GPIO05 (SCL1, I2C, Pin #05)

## Setup PN532
* Libnfc from: http://nfc-tools.org/index.php?title=Libnfc#Debian_.2F_Ubuntu
### Wiring
     5V --> 5V DCPower (Pin #04)

     GND --> GROUND (Pin #09)

     MOSI/SDA/TX --> SPI_MOSI (Pin #19)

     MISO --> SPI_MISO (Pin #21)

     SCK --> SPI_CLK (Pin #23)

     SSEL/SCL/RX-->SPI_CEO_N (Pin #24)

# Used software
 Python 2.7