https://raspberrypi.stackexchange.com/questions/14433/record-audio-from-rtl-sdr-using-usb-dongle

capture the raw data:

rtl_sdr -f 137.620e6 -s 2048000 -g 29 -p 22 NOAA15.bin

and then convert to wav:

sox -t raw -b 16 -e signed-integer -r 11025 -B -c1 NOAA15.bin NOAA15.wav

then use the apt decoder to get the image:

atpdec -i rabct NOAA15.wav