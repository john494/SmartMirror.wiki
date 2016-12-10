## Materials

1. HDMI-CEC-ready television (read more about it [here](http://www.howtogeek.com/207186/how-to-enable-hdmi-cec-on-your-tv-and-why-you-should))
2. Raspberry Pi computer, [model 2](https://www.adafruit.com/products/2380) or [model 3](https://www.adafruit.com/products/3058) will work well here.
3. Raspberry Pi motion sensor module (check out this one on [Amazon](https://www.amazon.com/dp/B00M1H7KBW/ref=asc_df_B00M1H7KBW4658951?smid=A1FGA0O3ZR5NRK&tag=shopz0d-20&ascsubtag=shopzilla_mp_1214-20;14813168609710505000010080301008005&linkCode=df0&creative=395105&creativeASIN=B00M1H7KBW))
4. GPIO jumper wires, which can be found at https://www.adafruit.com/products/1949 
5. Piece of 1-way glass (cut to the size of your television)
6. HDMI cable
7. The SmartMirror application (PUT THE DOWNLOAD LINK HERE!!!).
8. Web server space.

##Preparing the Raspberry Pi

* Plug one end of the HDMI cable into the pi and the other end into the HDMI-CEC enabled TV.
* Plug the included SD card into the slot on the bottom of the raspberry pi, see image.

<img src="http://core0.staticworld.net/images/article/2014/08/raspberry-pi-b-microsd-photo-100409820-orig.jpg" width="300">

* Boot up the pi by plugging it into an outlet.
* Follow the onscreen prompts to install Raspbian.
* Now in order for the pi to be able to turn the TV on and off you will need to install libcec:
    * Open up a terminal window and type the following
```sh
apt-get update
apt-get install cmake liblockdev1-dev libudev-dev libxrandr-dev python-dev swig
cd
git clone https://github.com/Pulse-Eight/platform.git
mkdir platform/build
cd platform/build
cmake ..
make
sudo make install
cd
git clone https://github.com/Pulse-Eight/libcec.git
mkdir libcec/build
cd libcec/build
cmake -DRPI_INCLUDE_DIR=/opt/vc/include -DRPI_LIB_DIR=/opt/vc/lib ..
make -j4
sudo make install
sudo ldconfig
```

##Preparing the web server

1. Either purchase server space from an online retailer or setup your own web server
     * To setup the server go to 'apache web server's web page and follow their installation guide
     * If technical skills are in doubt then please buy server space.
2. Download the server files here ..... (github?)
3. Add all these files to the root directory of the web server
4. Use the http url to the web server root in the login screen in the phone app

