# Spring Tool Suite 4

## Laden

Auf Seite https://spring.io/tools gehen und die Linux-Version laden. In den "Persönlichen Ordner" (~) entpacken.

## MenuLibre installieren

Im Terminal `sudo apt-get install menulibre` ausführen.

## Start-Icon erstellen

Eine Textdatei `~/.local/share/applications/STS.desktop` erzeugen und folgende Zeilen einfügen:

``` 
[Desktop Entry]
Version=1.1
Type=Application
Name=Spring Tool Suite 4
Comment=SpringSource Tool Suite
Icon=~/sts-4.5.1.RELEASE/icon.xpm
Exec=SpringToolSuite4 %U
Actions=
Categories=Development;IDE;Java;
Keywords=Java;Eclipse;Spring;IDE;Development;
StartupNotify=true
StartupWMClass=Spring Tool Suite 4
```

 