# Keine Verbindung zum Host

## Context
Der Mikrokontroller (mit dem Display) kann keine Datenverbindung zum Host (Linux) herstellen. Die Firmware auf dem Mikrokontroller wartet nach dem Startvorgang (Animationen werden angezeigt) 10 Sekunden und zeigt dann diese Fehlermeldung, wenn keine Datenverbindung aufgebaut wurde.

## Mögliche Ursachen
Am wahrscheinlichsten ist, dass die 'frontend' Komponente auf dem Host (Linux) nicht läuft; oder: sie läuft, kann aber nicht auf das Linux Gerät `/dev/ttyHAL9000` zugreifen (um darüber die Datenverbindung mit dem Mikrokontroller zu erstellen).

## Analyse
1. Anmelden (SSH?) auf dem Linux system: `ssh <IP-ADDRESSE>`
2. Wechsel zum "Applikations-"Benutzer (hal9000): `sudo -i -u hal9000`
3. Prüfen, ob die Applikations-Container laufen: `podman ps --all --format "table {{.ID}} {{.Names}} {{.Status}}"`

Die Ausgabe sollte in etwa so aussehen:
> `CONTAINER ID  NAMES              STATUS`  
> `fd01fd665a47  hal9000-infra      Up About an hour ago`  
> `a23f4ce870b8  hal9000-mosquitto  Up About an hour ago`  
> `929bf3e2a5a6  hal9000-kalliope   Up About an hour ago`  
> `0886ffa9fe3e  hal9000-frontend   Up About an hour ago`  
> `1c1c8e27c9fe  hal9000-brain      Up About an hour ago`  
> `71f202d11b7b  hal9000-console    Created`  

Falls die Ausgabe dem vorherigen Beispiel weitestgehend entspricht (alle "Up"...außer ggf. 'hal9000-console', die wird erst bei Aufruf der Web-Oberfläche gestartet), dann liegt die Ursache vermutlich beim Linux Gerät `/dev/ttyHAL9000`. Bitte prüfen, ob der Applikationsbenutzer 'hal9000' Lese- und Schreibberechtigungen für das Gerät besitzt (üblicherweise über die Linux Gruppe 'dialout').

Falls die Ausgabe aber einige aber nicht alle der oben angezeigten Container aufweist (insbesondere 'hal9000-frontend'), dann gibt es ein Problem mit dem Starten der Container. Falls die Ausgabe keinen der oben angezeigten Container aufweist, dann gibt es ein Problem mit der SystemD Benutzer-Instanz (des Benutzers 'hal9000'); am wahrscheinlichsten ist, dass die 'linger' Option des Applikationsbenutzers 'hal9000' nicht aktiv ist.