---
title: "Utiliser la communication série sous Raspberry Pi"
---

# Utiliser la communication série sous Raspberry Pi

## Nom du périphérique pour le port série {#nom}

Afin de pouvoir utiliser le port série sur le Raspberry Pi vous trouver le nom du périphérique dans le système d'exploitation qui correspond au port série.

Branchez le Arduino au Raspberry Pi à l'aide du câble USB puis lancez cette commande :

**Terminal**

```
Terminaldmesg | grep "tty"
```

La dernières ligne devrait correspondre au port sur lequel vous venez de brancher Arduino Nano.

Dans cet exemple, il s'agit de `ttyACM0`. Sur un autre système, on pourrait retrouver quelque chose du genre `ttyUSB0` ou encore `COM3`.

**Résultat à l'écran**

```
Résultat à l'écranpi@raspberrypi:~ $ dmesg | grep "tty"
[ 0.000000] Kernel command line: coherent_pool=1M 8250.nr_uarts=1 snd_bcm2835.enable_compat_alsa=0 snd_bcm2835.enable_hdmi=1 video=HDMI-A-1:1600x900M@60 smsc95xx.macaddr=DC:A6:32:67:F4:9A vc_mem.mem_base=0x3ec00000 vc_mem.mem_size=0x40000000 console=ttyS0,115200 console=tty1 root=PARTUUID=fa153b53-02 rootfstype=ext4 fsck.repair=yes rootwait
[ 0.000902] printk: console [tty1] enabled
[ 1.556613] fe201000.serial: ttyAMA0 at MMIO 0xfe201000 (irq = 19, base_baud = 0) is a PL011 rev2
[ 1.569196] printk: console [ttyS0] disabled
[ 1.571327] fe215040.serial: ttyS0 at MMIO 0xfe215040 (irq = 20, base_baud = 62500000) is a 16550
[ 1.727610] printk: console [ttyS0] enabled
[ 4.773945] systemd[1]: Created slice system-getty.slice.
[ 4.798320] systemd[1]: Created slice system-serial\\x2dgetty.slice.
[ 79.131459] cdc_acm 1-1.3:1.0: ttyACM0: USB ACM device
```

Vous devrez utiliser cette chaîne dans votre programme lors du branchement au port série.

## Port série inactif

Si ne rien ne semble apparaître quand vous branchez l'Arduino, votre port série n'est peut-être pas activé.  
Vous pouvez l'activer à l'aide de *sudo raspi-config* - Interfaces Options - Serial Port - Login shell: No, Serial port: Yes)
