rtl_sdr -f 868.620e6 -s 2048000 -g 29 -p 22 868_A.bin

pak převod na wav:
sox -t raw -b 16 -e signed-integer -r 11025 -B -c1 868_A.bin C:/temp/868_A.wav

a odpočet bitů v Audacity

Arduino vysílač signálu podle tohoto:
https://ilias.giechaskiel.com/posts/rtl_433/index.html



rtl_sdr -f 433.875e6 -s 2048000 -g 29 -p 22 signal_vysilany.bin
sox -t raw -b 16 -e signed-integer -r 11025 -B -c1 signal_vysilany.bin c:/temp/signal_vysilany.wav
set PATH=c:\Program Files (x86)\sox-14-4-2\sox.exe;%PATH%
rtl_fm -f 433875000 -s 2048000 -g 29 -p 22 - | sox -t raw -e signed -c 1 -b 16 -r 11025 - signal_vysilany.wav
