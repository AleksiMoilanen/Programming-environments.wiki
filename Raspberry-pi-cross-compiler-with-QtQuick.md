## Raspberry pi - päivitys

`sudo rpi-update`

`reboot`
***
## Raspberry pi - source listan päivitys

`sudo nano /etc/apt/sources.list`

**Ota kommentointi pois riviltä: **deb-src****

***
## Raspberry pi - vaadittujen kirjastojen asennus

`sudo apt-get update`

`sudo apt-get build-dep qt4-x11`

`sudo apt-get build-dep libqt5gui5`

`sudo apt-get install libudev-dev libinput-dev libts-dev libxcb-xinerama0-dev libxcb-xinerama0`


***
## Raspberry pi - Qt kansion tekeminen
`sudo mkdir /usr/local/qt5pi`

`sudo chown pi:pi /usr/local/qt5pi`
***

## Raspberry pi - EGL kirjastojen korjaus

`sudo mv /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0_backup`

`sudo mv /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0 /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0_backup`

`sudo ln -s /opt/vc/lib/libEGL.so /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0`

`sudo ln -s /opt/vc/lib/libGLESv2.so /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0`

`sudo ln -s /opt/vc/lib/libbrcmEGL.so /opt/vc/lib/libEGL.so`

`sudo ln -s /opt/vc/lib/libbrcmGLESv2.so /opt/vc/lib/libGLESv2.so`

`sudo ln -s /opt/vc/lib/libEGL.so /opt/vc/lib/libEGL.so.1`

`sudo ln -s /opt/vc/lib/libGLESv2.so /opt/vc/lib/libGLESv2.so.2`

***

### PC - raspi kansion luonti sekä raspberry toolsin lataus

`mkdir ~/raspi`

`cd ~/raspi`

`git clone https://github.com/raspberrypi/tools`

***
## PC - Raspberry Pi:n sysroot kansion synkronointi - Huom! Aina kun ladataan uusi lib (kuten WiringPi) niin ajetaan seuraavat komennot  

`mkdir sysroot sysroot/usr sysroot/opt`

`rsync -avz pi@raspberrypi.local:/lib sysroot`

`rsync -avz pi@raspberrypi.local:/usr/include sysroot/usr`

`rsync -avz pi@raspberrypi.local:/usr/lib sysroot/usr`

`rsync -avz pi@raspberrypi.local:/opt/vc sysroot/opt`

*** 
`wget https://raw.githubusercontent.com/Kukkimonsuta/rpi-buildqt/master/scripts/utils/sysroot-relativelinks.py`

`chmod +x sysroot-relativelinks.py`

`./sysroot-relativelinks.py sysroot`

***
## PC - QtBase tiedostojen lataus ja buildaus Qt versiolla < 5.8 (~/raspi/modules)

`git clone git://code.qt.io/qt/qtbase.git -b <qt-version>`

`cd qtbase`

`./configure -release -opengl es2 -device linux-rpi3-g++ -device-option CROSS_COMPILE=~/raspi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-'' -sysroot ~/raspi/sysroot -opensource -confirm-license -make libs -prefix /usr/local/qt5pi -extprefix ~/raspi/qt5pi -hostprefix ~/raspi/qt5 -no-use-gold-linker -v`

`make -j3`

`make install`


## PC - QtBase tiedostojen lataus ja buildaus Qt versiolla > 5.8 (~/raspi/modules)

`git clone git://code.qt.io/qt/qtbase.git -b <qt-version>`

`cd qtbase`

**Korvaa tiedosto _~/qtbase/mkspecs/devices/linux-rasp-pi3-g++/qmake.conf_ tiedostolla: [qmake.conf](https://github.com/AleksiMoilanen/Programming-environments/blob/master/Raspberry%20pi%20-%20Qt%20Cross%20compiler/qmake.conf)**

`./configure -release -opengl es2 -device linux-rasp-pi3-g++ -device-option CROSS_COMPILE=~/raspi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf- -sysroot ~/raspi/sysroot -opensource -confirm-license -make libs -prefix /usr/local/qt5pi -extprefix ~/raspi/qt5pi -hostprefix ~/raspi/qt5 -no-use-gold-linker -v -no-gbm`

`make -j3`

`make install`

***
## PC - QtQuick Moduulien lataus ja buildaus (~/rapsi/modules)

`git clone git://code.qt.io/qt/qtdeclarative.git -b <qt-version>`

`cd qtdeclarative/`

`~/raspi/qt5/bin/qmake`

`make -j3`

`make install`


`git clone git://code.qt.io/qt/qtquickcontrols.git -b <qt-version>`

`cd qtquickcontrols/`

`~/raspi/qt5/bin/qmake`

`make -j3`

`make install`


`git clone git://code.qt.io/qt/qtquickcontrols2.git -b <qt-version>`

`cd qtquickcontrols2/`

`~/raspi/qt5/bin/qmake`

`make -j3`

`make install`

***
## PC - Qt tiedostojen synkronointi Raspille - Huom! Aina kun asennetaan uusia moduuleja suoritetaan seuraavat komennot: (~/raspi)

`rsync -avz qt5pi pi@raspberrypi.local:/usr/local`

***
## PC - Muiden moduulien buildaus

`git clone git://code.qt.io/qt/<qt-module>.git -b <qt-version>`

`cd <qt-module>`

`~/raspi/qt5/bin/qmake`

`make`

`make install`

`rsync -avz qt5pi pi@raspberrypi.local:/usr/local`

Moduulit: https://code.qt.io/cgit/

***

## ERROR - QtFontDatabase: Cannot find font directory /usr/local/qt5pi/lib/fonts

`ln -snf /usr/share/fonts/truetype/dejavu /usr/local/qt5pi/lib/fonts`