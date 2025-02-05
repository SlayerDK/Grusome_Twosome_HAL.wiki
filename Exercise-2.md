# Exercise 2 - Kernel Interface (Rpi)
[ase-fHat scematic](https://redweb.ece.au.dk/devs/projects/raspberry-zero/repository/hardware/revisions/master/raw/datasheets/ase_fhat_schematic.pdf)


[ase-fHat scematic](https://redweb.ece.au.dk/devs/projects/raspberry-zero/repository/hardware/revisions/master/raw/datasheets/ase_fhat_schematic.pdf)

a)

Vi laver en gpio mappe for gpio-pin 12(switch1). vha echo command, ses nedenfor.
Hvor efter vi sikrer os at den er sat til indput (1), vha. cat command nedenfor.
Vi kan læse switch tilstand ved at læse value filen, dette gøre også nedenfor.

```Bash
root@raspberrypi0-wifi:~# echo <gpio nummer> > /sys/class/gpio/export

root@raspberrypi0-wifi:~#  cat /sys/class/gpio/gpio<gpio nummer>/direction

root@raspberrypi0-wifi:~#  cat /sys/class/gpio/gpio<gpio nummer>/value
```

b) Læs nu portens tilstand ved at læse attributten _value_. Læs flere gange og tryk-/slip knappen og observér at værdien ændrer sig.

Når knappen ikke er aktiveret læser value 0. Når knappen aktiveres læser den 0.

c) Gør tilsvarende for en LED af eget valg. Dokumentér gerne din test med et billede på din wiki.
Skriver:
```console
echo 26 > /sys/class/gpio/export
```
Så der kommer en gpio26 folder i /gpio/ ovenfor.
Så skal man ændre direction til out 
```echo out > direction```
Herefter
```echo 1 > value```

Som tænder LED0 WUW
![Billede af LED](https://github.com/SlayerDK/Grusome_Twosome_HAL/blob/main/LED_RPi.JPG?raw=true)

Spørgsmål til reflektion: _Hvad gør hhv cat og echo programmerne? Hvilke C I/O funktioner kalder de mon underliggende? Hvordan kan de tilgå den indbyggede GPIO driver og dermed hardware?_
cat læser
echo skriver (hvis intet output er specificeret, skriver den bare tilbage til terminalen.)

d)
```C
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <string.h>

int main(int argc, char *argv[])
{
        int fd = open("/sys/class/gpio/gpio26/value", O_RDWR | O_CREAT, S_IRUSR | S_IWUSR);
        if (fd < 0)
                printf("Error in opening file");

        while(1)
        {
                write(fd, "1", 1);
                sleep(1);
                write(fd, "0", 1);
                sleep(1);
        }
        return 0;
}

```


e)
```C
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <string.h>

int main(int argc, char *argv[])
{

        int fd = open("/dev/i2c-1", O_RDONLY); //temp sensor er på bus nr. 2
        if (fd < 0)
                printf("Error in opening file");

        int err = ioctl(fd, 0x0703, 0x48);
        if(err < 0)
                printf("FEJL");
        char temp[2];
        while(1)
        {
                int bytesRead = read(fd, temp, 2);
                //printf("%i", bytesRead);
                printf("%d\n", (unsigned char)temp[0]);
                sleep(1);
        }
        return 0;
}

```
read temp alla chrille:
```C
#include <errno.h>
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <string.h>
#include <sys/ioctl.h>

int main(){
    char buffer[2];

    int fd, err;
    fd = open("/dev/i2c-1", O_RDONLY);
    err = ioctl(fd, 0x0703, 0x48); // i2cdev sys call (0x0703) to set I2C addr 0x48
    while(1){
        read(fd, buffer, sizeof(buffer));
        printf("temp: %d\n", (unsigned char)buffer[0]);
        sleep(1);
    }

}
```


Spørgsmål til reflektion: _Hvorfor mon vi bliver nødt til at anvende et ioctl kald til at angive den specifikke I2C adresse? Hvordan finder jeg ud af om der faktisk bliver responderet af et i2c device på den givne adresse? Hvorfor er det nødvendigt at angive datalen, selvom vi godt ved længden af arrayet som vi sender med?_

