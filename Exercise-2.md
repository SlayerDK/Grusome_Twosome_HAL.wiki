# Exercise 2
[ase-fHat scematic](https://redweb.ece.au.dk/devs/projects/raspberry-zero/repository/hardware/revisions/master/raw/datasheets/ase_fhat_schematic.pdf)

Vi laver en gpio mappe for gpio-pin 12(switch1). vha echo command, ses nedenfor.
Hvor efter vi sikrer os at den er sat til indput (1), vha. cat command nedenfor.
Vi kan læse switch tilstand ved at læse value filen, dette gøre også nedenfor.

```Bash
root@raspberrypi0-wifi:~# echo <gpio nummer> > /sys/class/gpio/export

root@raspberrypi0-wifi:~#  cat /sys/class/gpio/gpio<gpio nummer>/direction

root@raspberrypi0-wifi:~#  cat /sys/class/gpio/gpio<gpio nummer>/value
```

Vi gør nu alt det sammen men for pin 20(LED1).
