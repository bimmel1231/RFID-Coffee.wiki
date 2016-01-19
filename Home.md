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

## Activate i2c via

     sudo raspi-config 

than: 9 Advanced Options/A6 

## Activate SPI via

     sudo raspi-config 
 
than 9 Advanced Options/A7 
## Install Python dev tools and GPIO

    sudo apt-get install python-dev
    sudo apt-get install python-rpi.gpio

## Setup LCD
* LCD hook-up diagram: https://learn.adafruit.com/system/assets/assets/000/003/861/original/raspberry_pi_pilcdplate.png?1396802991
* Python code via:

    git clone https://github.com/adafruit/Adafruit_Python_CharLCD.git
    cd Adafruit_Python_CharLCD
    sudo python setup.py install
    cd examples
    sudo python char_lcd_plate.py
### Wiring

     5V LCD --> 5V DCPower RPI (Pin #02)

     3.3V LCD--> 3.3V RPI (Pin #01) _not clear why needed_

     SDA LCD --> GPIO02 (SDA1, I2C, Pin #03) 

     SCL LCD --> GPIO05 (SCL1, I2C, Pin #05)

## Setup PN532
install libusb:

    sudo apt-get install libusb-dev

Download stable libnfc via

    wget https://bintray.com/artifact/download/nfc-tools/sources/libnfc-1.7.1.tar.bz2
    chmod a+x libnfc-1.7.1.tar.bz2
    tar -xvjf libnfc-1.7.1.tar.bz2
    cd libnfc-1.7.1
    ./configure --prefix=/usr --sysconfdir=/etc --with-drivers=pn532_uart,pn532_spi,pn532_i2c
    sudo make install all 
    
Configuration:

    sudo nano /etc/nfc/libnfc.conf

change to:

    allow_intrusive_scan=true

create directory

    sudo mkdir /etc/nfc/devices.d/

create file: 

    sudo nano /etc/nfc/devices.d/device.conf

paste:

    name = "Adafruit PN532"
    connstring = pn532_spi:/dev/spidev0.0:50000

Now check if PN532 is available with:

    nfc-list

which should give

    NFC device: pn532_spi:/dev/spidev0.0 opened

### Wiring
     5V --> 5V DCPower (Pin #04)

     GND --> GROUND (Pin #09)

     MOSI/SDA/TX --> SPI_MOSI (Pin #19)

     MISO --> SPI_MISO (Pin #21)

     SCK --> SPI_CLK (Pin #23)

     SSEL/SCL/RX-->SPI_CEO_N (Pin #24)

# Used software
 Python 2.7
 Pandas via
   sudo apt-get install python-pandas