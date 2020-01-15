# GNOME Keyring

## Install

Terminal öffnen und ausführen:

```
cd /usr/share/doc/git/contrib/credential/gnome-keyring
sudo apt install libgnome-keyring-dev
sudo make
git config --global credential.helper /usr/share/doc/git/contrib/credential/gnome-keyring/git-credential-gnome-keyring
```

In ~/.gitconfig eintragen:

```
[credential]
helper = /usr/share/doc/git/contrib/credential/gnome-keyring/git-credential-gnome-keyring
```

##  Verwendung

Anwendung "Hilfsprogramme" - "Passwörter und Verschlüsselung" aufrufen.