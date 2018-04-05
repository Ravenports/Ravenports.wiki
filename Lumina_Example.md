# Setting up lumina desktop

## 1. Install packages

```
pkg install lumina-single-standard xorg-single-standard
```

(alternatively, xorg-single-minimal could be used for the latter)

## 2. Configure startx

Edit ~/.xinitrc
```
exec /raven/bin/start-lumina-desktop
```

## 3. Configure RC system

Edit /etc/rc.conf to ensure these entries are set:
```
moused_enable="YES"
mixer_enable="YES"
```

