https://raspberrypi.stackexchange.com/questions/14433/record-audio-from-rtl-sdr-using-usb-dongle

capture the raw data:

rtl_sdr -f 137.620e6 -s 2048000 -g 29 -p 22 NOAA15.bin

and then convert to wav:

sox -t raw -b 16 -e signed-integer -r 11025 -B -c1 NOAA15.bin NOAA15.wav

then use the apt decoder to get the image:

atpdec -i rabct NOAA15.wav


Toto je nějaká další používá věc, která chodí:
rtl_sdr -f 433.875e6 -s 2048000 -g 29 -p 22 signal_vysilany.bin
sox -t raw -b 16 -e signed-integer -r 11025 -B -c1 signal_vysilany.bin c:/temp/signal_vysilany.wav
set PATH=c:\Program Files (x86)\sox-14-4-2\sox.exe;%PATH%
rtl_fm -f 433875000 -s 2048000 -g 29 -p 22 - | sox -t raw -e signed -c 1 -b 16 -r 11025 - signal_vysilany.wav