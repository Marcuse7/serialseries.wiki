# MySQL Workbench

## Install

Im Ubuntu-Store nach "MySQL Workbench" suchen und installieren.
Ich empfehle, unter Ubuntu zusätzlich auch die Keychain (alias Keyring) zu verwenden, siehe [[Keychain Keyring]].

## Verbindung

### Local

1. Menü Database | Manage Server Connecions aufrufen
1. Links unten auf "New" klicken
1. Bei "Connection Name" `Local instance 3306` eingeben
1. Hostname: localhost   Port: 3306
1. Username: root
1. Auf "Test Connection" klicken

### Google

1. Menü Database | Manage Server Connecions aufrufen
1. Links unten auf "New" klicken
1. Bei "Connection Name" `Google` eingeben
1. Im Tab "Connection" den Untertab "Parameters" wählen.
1. Hostname: 35.246.239.48   Port: 3306
1. Username: root
1. Password: 
1. Default Schema: serialseries
1. Zum Untertab "SSL" wechseln.
1. Use SSL: Require
1. SSL Key File: client-key.pem
1. SSL CERT File: client-cert.pem
1. SSL CA File: server-ca.pem
1. Auf "Test Connection" klicken

