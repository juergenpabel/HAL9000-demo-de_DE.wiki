Du hast vermutlich den "Hilfe" Menü-Eintrag auf deinem HAL9000 geöffnet und bist auf diese URL über den QRcode gekommen - das bedeutet, dass du einen voll-funktionsfähigen digitalen Sprachassistenten hast: Toll!

# Und jetzt?
Wenn du den HAL9000 über den [HAL9000-installer](https://github.com/juergenpabel/HAL9000-installer) installiert hast, dann hast du jetzt eine kleine Menge an vorkonfigurierten (hauptsächlich für Demo-Zwecke, siehe unten) Sprachkommandos. Ausser per Sprache (siehe nächster Abschnitt) kannst du auch über Drehknöpfe mit dem HAL9000 interagieren (soweit dein HAL9000 welche verbaut hat), um Aktionen über ein kleines Menü auf dem Display zu starten.  
Wenn der HAL9000 in keiner aktiven Sprach-Interaktion ist, wird er erstmal das 'idle' Menü anzeigen - es wird dann einfach nur die Uhrzeit angezeigt (in roter Schrift, wenn die Uhrzeit nicht synchronisiert ist...und daher falsch sein könnte). Wenn der HAL9000 in einer aktiven Sprach-Interaktion ist, wird er dir dieses auf dem Display anzeigen - es wird ein waberndes rotes "Auge" angezeigt.

Jetzt aber von Anfang an (einer Sprach-basierten Interaktion)...

# Sprach-Aktivierung ("wake-word" in Englisch)
Das Wake-Word ist "OK, HAL". Die installierte Wake-Word-Software (openwakeword) hat eine sehr gut false-positive Quote, aber das bringt dann eine nur-ganz-brauchbare false-negative Quote mit sich - es kann also sein, dass du das Wake-Word ab und zu wiederholt sagen musst. Alternativ kann die Sprach-Interaktion auch über das Menü gestartet werden: es sollte der zweite Menü-Eintrag sein ("Sprachkommando"), wenn du mit dem Kontroll-Drehknopf (das sollte der physisch linke Drehknopf sein). Durch die Aktivierung der Sprach-Interaktion wird von der 'idle'-Anzeige (Uhrzeit) auf eine Anzeige mit animierten wabernden roten "Auge" gewechselt.

# Sprachkommandos
>> ****Wichtig****:  Das TTS-Sprachmodell wird aktuell (noch bei Bedarf) geladen, wenn die erste Sprach-Interaktion gestartet wird - auf einem Pi Zero dauert dieses ca 10-15 Sekunden; aktuell gibt es keine visuelle Rückmeldung zu diesem (Zwischen-)Status. Es ist vermutlich am einfachsten den Ladevorgang einfach abzuwarten und auf die Timeout-Fehlermeldung vom HAL9000 zu warten ("Es tut mir leid, das habe ich nicht verstanden") - und danach einfach eine neue Sprach-Interaktion zu starten. Diese Verzögerung erfolgt nur bei der allerersten Sprach-Interaktion nach dem System-Start und wird (in absehbarer Zeit) durch einen automatisch beim Start im Hintergrund erfolgten Ladevorgang des TTS-Sprachmodells ersetzt werden (und damit nicht mehr relevant).

Die vor-installierte Konfiguration (aus diesem Repository) kommt mit einigen Demo-Sprachkommandos. Mehrere Varianten sind üblicherweise vorhanden (und nachfolgend aufgeführt) - einige Varianten sind nur andersartige Formulierungen mit gleichen Zweck; andere enthalten leichte Schreibvarianzen (z.B. "runterfahren" vs. "runter fahren"), da die Text-to-Speech (TTS) software manchmal halt die eine oder andere Variante ausspuckt.

## Kommando-Gruppe: Datum/Uhrzeit
- **HAL soll die aktuelle Uhrzeit sagen**
  - Wie spät ist es?
  - Wieviel Uhr haben wir?
  - Wie viel Uhr haben wir?
- **HAL soll das aktuelle Datum sagen**
  - Welcher Tag ist heute?
  - Welchen Tag haben wir?
  - Welches Datum ist heute?
  - Welches Datum haben wir?

## Kommando-Gruppe: Erinnerung
- **Let HAL remind you in a number of minutes**
  - Erinnere mich in `<X>` Minuten
  - Mach eine erinnerung für in `<X>` Minuten

## Kommando-Gruppe: System runterfahren/neustarten
- **Linux runterfahren**
  - Schalt dich aus
  - Ausschalten
  - Runter fahren
  - Runterfahren
- **Linux neustarten**
  - Starte dich neu
  - Neustart

# Sprach-Kommandos ändern
**`<TODO>`**

tl;dr: 
- Option 1: Über die HTML "Konsole" (per HTTP auf Port 8080, erstes Modul in der ersten Reise) können einige Änderungen vorgenommen werden (Warnung: diese werden nicht gespeichert und gehen beim Neustart verloren).
- Option 2: per SSH auf das System, zum Applikationsbenutzer wechseln (`sudo -i -u hal9000`) und die Kommandokonfiguration von Kalliope in `~/HAL9000/kalliope` anpassen (siehe auch [kalliope's documentation](https://kalliope-project.github.io/kalliope/getting-started/)). Der podman container 'hal9000-kalliope' muss bei Änderungen aber neugestartet werden (Neustart des Linux-Systems oder `systemctl --user restart pod-hal9000.service` um die Container neu zu starten).