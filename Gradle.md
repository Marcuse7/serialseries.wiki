# Gradle

## Install
Die Gradle-Version auf Ubuntu 18.04 ist leider sehr veraltet, daher muss man sie aktualisieren. Im Terminal bitte diese Befehle ausführen:

```
sudo add-apt-repository ppa:cwchien/gradle
sudo apt-get update
sudo apt upgrade gradle
```

Danach sollte die Version mindestens 6.0.1 lauten. Man kann das mit

```
gradle -v
```

prüfen.