rtl_sdr -f 868.620e6 -s 2048000 -g 29 -p 22 868_A.bin

pak převod na wav:
sox -t raw -b 16 -e signed-integer -r 11025 -B -c1 868_A.bin C:/temp/868_A.wav

a odpočet bitů v Audacity

Arduino vysílač signálu podle tohoto:
https://ilias.giechaskiel.com/posts/rtl_433/index.html


