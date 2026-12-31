# Gameserver-Manager

Gameserver erstellen, starten und verwalten. Das Programm hat ein eigenes Windows-Fenster und läuft nur auf deinem PC.

## Starten

1. Lege `Gameserver-Manager.exe` in einen eigenen Ordner **ohne Umlaute im Pfad**, zum Beispiel `C:\Gameserver`. SteamCMD kommt mit Umlauten nicht zurecht. Nimm eine Festplatte mit genug Platz: CS2 braucht rund 70 GB.
2. Doppelklick auf die exe. Das Fenster öffnet sich von selbst.
3. Windows warnt beim ersten Start vielleicht vor einem unbekannten Herausgeber, weil die exe nicht signiert ist: „Weitere Informationen“, dann „Trotzdem ausführen“.
4. Startet ein Server zum ersten Mal, fragt die Windows-Firewall. Erlaube den Zugriff in privaten Netzwerken, wenn andere im selben WLAN mitspielen sollen. Beitritte aus dem Internet können je nach Netzwerkprofil auch die Erlaubnis für öffentliche Netzwerke brauchen.

Das Fenster zu schließen beendet nichts, die Server laufen weiter. Über das Symbol neben der Uhr öffnest du es wieder. Zum Beenden klickst du auf „Programm beenden“. Dann werden alle Server sauber gestoppt.

## Auf eine neue Version wechseln

**Von Hand (geht immer):** Stoppe deine Server, klicke im alten Programm auf „Programm beenden“ und ersetze dann nur die exe. Der Ordner `data` bleibt, wo er ist: Server, Welten und Backups sind weiter da.

**Ab 1.4 von selbst:** Unter „Einstellungen“ > „Updates“ stellst du ein, wo das Programm nach neuen Versionen sucht: in einem Ordner auf deinem PC oder in einem GitHub-Projekt. Es nimmt nur Versionen mit gültiger Signatur an und installiert nichts ohne deinen Klick. Startet eine neue Version nicht, kommt die alte von selbst zurück. Im Notfall kopierst du `data\selfupdate\previous\Gameserver-Manager-<Version>.exe` über die exe.

## Spielebibliothek

213 Titel in 10 Genres und 25 Minecraft-Modpacks. Bei jedem steht, woran du bist:

- **Hier installierbar:** Das Programm lädt den Server selbst.
- **Mit eigenen Dateien:** Du brauchst das gekaufte Spiel oder einen Server aus deinem Steam (Bibliothek > Werkzeuge). Wähle den Ordner aus, das Programm kopiert ihn. Dein Steam-Passwort fragt es nie ab.
- **Nur Linux belegt** und **Hier nicht möglich:** Der Grund steht dabei.

Die Angaben stammen aus LinuxGSM, den Pterodactyl-Eggs und von den Herstellern. „Auf Windows noch nicht bestätigt“ heißt: Mach zuerst einen kurzen Test, bevor du richtig losspielst. Einige Spiele brauchen einen kostenlosen Schlüssel vom Hersteller (zum Beispiel FiveM, BeamMP, Eco, Aska), das Formular sagt dir, woher. Alte Server (Legacy) haben oft offene Sicherheitslücken: Spiele sie am besten nur im eigenen Netzwerk.

## Minecraft-Modpacks

Wähle bei Minecraft die Variante „Modpack“. Packs von Modrinth, FTB und einigen anderen lädt das Programm selbst. Bei CurseForge-Packs lädst du das **Server-Pack** auf der verlinkten Seite herunter und wählst die Datei aus. Der erste Start dauert oft mehrere Minuten.

## Plugins und Mods

Jeder Minecraft-Server hat oben den Reiter „Plugins“ (Paper, Purpur) oder „Mods“ (Fabric, Forge, NeoForge, Quilt und Modpacks). Das originale Minecraft kann beides nicht laden, wähle dafür unter „Einstellungen“ eine andere Variante.

- **Suchen:** Du findest nur, was zu deinem Server und deiner Minecraft-Version passt. Plugins kommen von Modrinth oder SpigotMC, Mods von Modrinth. Bezahlte Plugins und solche, die auf einer anderen Seite liegen, öffnen nur ihre Seite. Lade sie dort und lege die Datei in den Ordner `plugins`.
- **Installieren, aktualisieren, entfernen:** Du siehst vorher genau, was passiert. Was ein Plugin oder Mod noch braucht, kommt mit, wenn Modrinth es nennt. Fehlt danach etwas, steht es dabei. Läuft der Server, wird er dafür gestoppt und wieder gestartet.
- **Backup:** Vor jeder Änderung sichert das Programm Welt, Plugins, Mods und Einstellungen. Die letzten 5 dieser Backups bleiben, dazu alle, die du schützt.
- **Warnungen:** Falscher Servertyp, falsche Version, fehlende oder doppelte Dateien und Konflikte stehen direkt beim Eintrag, auch bei Dateien, die du selbst in den Ordner gelegt hast.
- **Verlauf:** Hier steht, was wann installiert, aktualisiert oder entfernt wurde.

Plugins und Mods sind Programme, die auf deinem PC laufen. Installiere nur, was du kennst. Bei SpigotMC lässt sich nicht prüfen, ob eine Datei unverändert ankommt, bei Modrinth schon. Vom Handy aus geht das alles absichtlich nicht.

## Import, Export und Rückgängig

„Neuer Server“ > „Vorhandenen Server importieren“ übernimmt Einstellungen, Welten, Mods und Plugins aus einem anderen Ordner. Du siehst vorher, was sich ändert. Am Original wird nichts geändert, und jeder Import lässt sich rückgängig machen. Exporte liegen in `data\exports`, Passwörter sind nur drin, wenn du es ankreuzt.

## Spiel-Updates

Alle 6 Stunden sucht das Programm nach Updates und zeigt sie an. Installiert wird erst nach deinem Klick oder, wenn du es im Zeitplan einschaltest, beim geplanten Neustart. Davor macht es ein Backup. Ist genug Platz frei (1,2-mal die Größe des Spiels plus 5 GB), hebt es auch die alten Dateien auf. Startet der Server nach dem Update nicht, holt es den alten Stand zurück.

## Ansicht einstellen

Die „Einstellungen“ haben fünf Reiter: „Aussehen“, „Programm“, „Backups“, „Discord-Bot“ und „Updates“. Unter „Aussehen“ stellst du die Größe von Schrift und Knöpfen ein, welche Seite nach dem Start kommt und was du links in der Leiste und oben bei jedem Server siehst. Was du ausschaltest, verschwindet nur aus der Ansicht und arbeitet weiter. Das alles gilt sofort und nur für das Windows-Fenster, nicht für den Browser.

## Farben, Messtakt und Firewall

Unter „Einstellungen“ > „Aussehen“ stellst du eigene Farben ein und speicherst sie als Preset. Erkennst du nichts mehr, klicke unten links auf den grünen Punkt. Im Browser hängst du dafür `/?farben=standard` an die Adresse an. Solange das Fenster offen ist, wird die Hardware alle 5 Sekunden gemessen und die Spieler alle 30 Sekunden. Beides stellst du unter „Programm“ ein. Ist das Fenster zu, misst das Programm seltener. Unter „Verbinden“ beim Server schlägt das Programm eine Regel für die Windows-Firewall vor. Angelegt wird sie erst nach deinem Klick und der Windows-Frage. Entferne sie, bevor du den Server löschst.

Der große Schriftzug oben hat unter „Einstellungen“ > „Aussehen“ eine eigene Farbe. Die Symbole in der Taskleiste und neben der Uhr färben sich mit. Ist das Programm an die Taskleiste angeheftet, zeigt Windows dort unter Umständen weiter das grüne Symbol der exe.

## Mit Windows starten

Unter „Einstellungen“ > „Programm“ schaltest du „Mit Windows starten“ ein. Nach dem Anmelden läuft das Programm dann mit dem Symbol neben der Uhr. Welche Server mitstarten, stellst du beim Server unter „Einstellungen“ > „Erweitert“ mit „Mit Windows mitstarten“ ein. Verschiebst du den Ordner des Programms, schalte es danach noch einmal ein.

## Spieler verwalten

Beim Server gibt es den Reiter „Spieler“. Bei Minecraft wirfst du dort Spieler raus, sperrst und entsperrst sie und trägst ein, wer eingeladen ist. Das geht, solange der Server läuft. Damit nur eingeladene Spieler beitreten dürfen, schaltest du unter „Einstellungen“ „Nur eingeladene Spieler“ ein und startest den Server neu.

Bei Terraria kannst du Spieler rauswerfen und sperren, solange sie online sind. Entsperren geht immer. Terraria merkt sich die Internetadresse: Bekommt jemand eine neue, kann er wieder beitreten.

Bei Minecraft machst du dort auch jemanden zum Admin. Admins dürfen im Spiel alle Befehle benutzen. Bei allen Spielen, die Namen melden, zeigt der Reiter außerdem, wer wie lange gespielt hat und wann er zuletzt da war.

Beim Sperren wählst du, wie lange die Sperre gilt, und kannst einen Grund dazuschreiben. Minecraft zeigt ihn auch dem Spieler. Eine Sperre auf Zeit hebt das Programm von selbst auf, bei Minecraft, sobald der Server danach läuft.

Auf der Seite „Spieler“ stehen alle, die auf einem deiner Server gespielt haben. Zu jedem kannst du dir eine Notiz machen, die nur du siehst. Beim Server zeigt „Wann gespielt wird“, an welchen Tagen und zu welcher Uhrzeit am meisten los ist, dazu den Rekord der meisten Spieler gleichzeitig.

## Gruppen und kleines Fenster

Beim Server unter „Einstellungen“ > „Erweitert“ trägst du eine Gruppe ein, zum Beispiel „Mit Freunden“. Server mit derselben Gruppe stehen in der Liste zusammen.

Die Reihenfolge änderst du mit der Maus: Zieh einen Server auf der Übersicht oder links in der Leiste an seinen neuen Platz. Der Strich zeigt, wo er landet, Escape bricht ab. Server bleiben dabei in ihrer Gruppe. Mit der Tastatur geht es über „Reihenfolge ändern“.

Schaltest du unter „Einstellungen“ > „Aussehen“ das kleine Fenster ein, erscheint oben rechts ein Knopf dafür. Das Fenster schrumpft dann auf Status und Spieler und bleibt über anderen Fenstern. „Großes Fenster“ bringt es zurück. Im Browser gibt es das nicht.

## Server duplizieren, Symbol und eigene Knöpfe

Beim Server unter „Einstellungen“ legst du mit „Duplizieren“ einen zweiten Server mit derselben Welt und denselben Einstellungen an. Er bekommt einen eigenen Port. Bei Minecraft wählst du dort auch das Bild, das in der Serverliste des Spiels erscheint. Unter der Konsole legst du eigene Knöpfe an, die einen Befehl mit einem Klick senden.

## Nachrichten in Discord

Auf der Seite „Discord“ verbindest du einen Kanal. Leg dafür in Discord beim Kanal unter „Integrationen“ einen Webhook an und trag seine Adresse ein. Mit „Testnachricht senden“ prüfst du, ob es klappt. Darunter wählst du, was gemeldet wird, wie die Nachrichten aussehen und welche Server im Kanal auftauchen. Die Vorschau zeigt es gleich. Gib die Adresse nicht weiter, sonst können andere in den Kanal schreiben. Deine IP-Adresse steht nie in den Nachrichten.

### Bot in Discord

Mit dem Bot sehen deine Freunde in Discord, welche Server laufen und wer wie lange gespielt hat. So richtest du ihn ein:

1. Öffne auf der Seite „Discord“ das Entwicklerportal, melde dich an und klicke auf „New Application“.
2. Klicke links auf „Bot“, dann auf „Reset Token“, und kopiere den Token.
3. Schalte auf derselben Seite „Public Bot“ aus und speichere, solange nur du den Bot auf Discord-Server holst. Lehnt Discord das ab, stelle links unter „Installation“ den „Install Link“ zuerst auf „None“.
4. Trag den Token im Programm unter „Bot“ ein und speichere.
5. Steht dort „Online“, klicke auf „Bot auf einen Discord-Server holen“ und wähle deinen Server aus.
6. Klicke unter „Wo der Bot antwortet“ auf „Neu laden“, schalte den Discord-Server frei und speichere. Vorher antwortet der Bot dort nicht.

**Mehrere Discord-Server:** Mit demselben Knopf holst du den Bot auf jeden weiteren Discord-Server, den du verwalten darfst. Soll ein Freund ihn auf seinen eigenen holen, schalte im Entwicklerportal „Public Bot“ ein und schick ihm den Link („Link kopieren“). Klicke danach auf der Seite „Discord“ unter „Wo der Bot antwortet“ auf „Neu laden“, schalte seinen Server frei und speichere. Auf allen anderen verrät der Bot nichts. Nur die Spielerzahl unter seinem Namen sieht man auch dort, die schaltest du unter „Einstellungen“ > „Discord-Bot“ aus. Nachrichten wie „Server ist online“ kommen weiter nur in den einen Kanal, dessen Webhook du eingetragen hast.

Der Bot antwortet, solange das Programm läuft. Er liest keine Nachrichten mit und braucht keinen offenen Port. Gib den Token nicht weiter.

| Befehl | Was er macht |
|---|---|
| `/status` | zeigt, welche Server laufen und wer gerade spielt |
| `/adresse` | zeigt die Adressen der Server, die du unter „Freunde einladen“ freigegeben hast. Die Antwort sieht nur, wer fragt |
| `/spielzeit` | zeigt, wer wie lange gespielt hat, auch für einen einzelnen Spieler |
| `/start` und `/neustart` | starten einen Server oder starten ihn neu |

`/start` und `/neustart` gehen erst, wenn du auf der Seite „Discord“ eine Rolle dafür auswählst, für jeden Discord-Server eine eigene. Nur wer diese Rolle dort hat, darf sie benutzen. Die anderen Befehle kann dort jeder benutzen, auch `/adresse`.

Dazu kommen ein Wochenbericht am Montag, Glückwünsche bei 10, 50 und 100 Stunden Spielzeit, die Spielerzahl unter dem Namen des Bots und eine Statusnachricht, die sich selbst aktualisiert. Bericht und Glückwünsche kommen in den Kanal für Nachrichten, den Kanal für die Statusnachricht trägst du auf der Seite „Discord“ ein.

Unter „Einstellungen“ > „Discord-Bot“ schaltest du jede dieser Funktionen einzeln aus. Welche Server der Bot kennt, stellst du auf der Seite „Discord“ unter „Welche Server“ ein oder beim Server unter „Einstellungen“ > „Erweitert“.

## Vom Handy aus steuern

Mit der Android-App startest und stoppst du Server, siehst Spieler und Spielzeiten, wirfst Spieler raus oder sperrst sie, liest die Konsole, schickst Befehle und erstellst Backups. Mit „Voller Zugriff“ geht fast alles andere auch. Für das iPhone gibt es keine App.

1. Kopiere die Datei `.apk` auf das Handy und öffne sie. Android fragt, ob du Apps aus dieser Quelle erlaubst, weil sie nicht aus dem Play Store kommt.
2. Öffne am PC links die Seite „Handy“ und schalte den Zugang ein. Fragt Windows nach der Firewall, erlaube private Netzwerke.
3. Klicke auf „QR-Code anzeigen“ und scanne ihn mit der App. Er gilt 5 Minuten und nur für ein Handy.

**Voller Zugriff:** Schalte ihn am PC auf der Seite „Handy“ beim jeweiligen Handy ein. In der App erscheint dann „Alle Funktionen öffnen“: Server anlegen und löschen, Einstellungen, Konfigurationsdateien, Zeitplan und auch das Update des Programms am PC („Einstellungen“ > „Programm-Update“). Gespeicherte Passwörter und den Token des Bots zeigt die App nicht. Eine Ausnahme: Im Einladungstext für Freunde steht das Passwort des Servers. Konfigurationsdateien, in denen Passwörter stehen könnten, zeigt die App nur als einzelne Werte und nicht als Text. Was nur am PC Sinn ergibt, fehlt auf dem Handy, zum Beispiel Import, Export, Ordner öffnen und „Programm beenden“.

**Von unterwegs:** Dafür brauchst du Tailscale, für private Nutzung kostenlos. Installiere es auf dem PC (tailscale.com) und auf dem Handy (Play Store) und melde dich auf beiden mit demselben Konto an. Am Router änderst du nichts. Öffne die App danach einmal zu Hause, dann kennt sie den Weg. Unterwegs muss Tailscale auf dem Handy eingeschaltet sein und der PC laufen.

**Neue Versionen der App** bringt das Programm am PC mit. Gibt es eine, zeigt die App „App aktualisieren“, und Android fragt noch einmal nach. Von Version 1.0.0 der App musst du einmal von Hand wechseln: die neue `.apk` öffnen, die Verbindung bleibt.

**Backups aufs Handy:** Schalte am PC auf der Seite „Handy“ „Backups aufs Handy“ ein und in der App „Automatisch holen“. Das Handy holt dann im WLAN etwa jede Stunde das neueste Backup jedes Servers, prüft die Länge und behält die letzten 3. Sie liegen im Ordner `Download/Gameserver-Backups`, dort bleiben sie auch ohne die App. In Backups stehen Passwörter aus den Dateien des Servers, gib sie also nicht weiter.

Die App braucht Android 10 oder neuer. Zum Verbinden müssen Handy und PC im selben WLAN sein. Findet die App den PC nicht, ist dein Netzwerk in Windows vielleicht als „öffentlich“ eingestellt, oder der PC hat eine neue Adresse bekommen. Dann entferne das Handy und scanne einen neuen Code. Verlierst du ein Handy, klicke auf der Seite „Handy“ auf „Entfernen“, dann kommt es nicht mehr an deine Server.

## Wenn etwas nicht stimmt

Stürzt ein Server ab, antwortet er nicht mehr oder klappt ein Backup nicht, erscheint unten rechts eine Meldung von Windows. Das schaltest du unter „Einstellungen“ > „Programm“ aus. Beim Server unter „Einstellungen“ > „Erweitert“ kannst du einschalten, dass er neu startet, wenn er etwa 5 Minuten nicht mehr antwortet. Die Spieler werden vorher gewarnt. Dort stellst du auch ein, ob der Server oder dein eigenes Spiel Vorrang hat.

Nach einem Absturz steht beim Server unter „Überblick“ ein Absturzbericht mit den letzten Zeilen der Konsole. „Bericht kopieren“ legt ihn in die Zwischenablage. Für mehr erstellst du unter „Einstellungen“ > „Programm“ eine „Datei für die Fehlersuche“. Passwörter und Token aus den Einstellungen sind nicht dabei. Namen und Adressen von Spielern können darin stehen, sieh sie dir vor dem Weitergeben an.

Unter „Überwachung“ steht bei den Laufwerken, wann sie voraussichtlich voll sind, sobald es an fünf Tagen Werte gibt. „Server im Vergleich“ zeigt alle Server nebeneinander. Unter „Einstellungen“ > „Programm“ warnt dich Windows auf Wunsch, wenn die CPU zu heiß wird.

## Fehler melden und Verbesserungen vorschlagen

Oben links im Fenster öffnet „Feedback“ ein kleines Formular (im Browser und auf einem Handy mit vollem Zugriff steht es im Menü). Wähle „Fehler melden“ oder „Verbesserung vorschlagen“, schreib eine kurze Überschrift und eine Beschreibung und klicke auf „Senden“. Einen Kontakt für Rückfragen gibst du nur an, wenn du möchtest.

Die Nachricht geht über Discord an den Entwickler des Programms. Ein Discord-Konto brauchst du nicht. Ohne deinen Klick auf „Senden“ wird nichts verschickt. Bei einem Fehler kannst du technische Angaben anhängen: Version, RAM, freier Platz sowie Spiel und Zustand deiner Server. Du siehst vorher genau, was mitgeht. Namen, Adressen und das Protokoll sind nicht dabei.

## Boxen anordnen

Auf der Übersicht, in der Überwachung und auf der ersten Seite jedes Servers klickst du auf „Boxen anordnen“. Dann ziehst du die Boxen an ihren Platz, änderst unten rechts die Größe oder blendest sie aus. „Standard“ stellt alles wieder her. Die Anordnung gilt für alle Server und liegt in `data\ui.json`.

## Config-Dateien

Unter „Dateien“ änderst du die Dateien des Servers, als Formular mit Erklärungen oder als Text. Vor jedem Speichern wird die alte Fassung aufgehoben (20 pro Datei). Änderungen gelten nach dem nächsten Neustart des Servers.

## Automatische Backups und Neustarts

Beides stellst du beim Server unter „Zeitplan“ ein. Es läuft nur, solange das Programm offen und der PC wach ist. Automatisch gelöscht werden nur Backups, die das Programm selbst erstellt hat. Bei Spielen mit Datenbank-Welten (Conan Exiles, Soulmask, Minecraft Bedrock, Vintage Story) gehen Backups nur bei gestopptem Server: Nimm dort den automatischen Neustart mit Backup.

Auf der Übersicht sichert „Alle sichern“ alle Server nacheinander. Mit „Notiz“ schreibst du zu einem Backup, wofür es ist, und schützt es vor dem Löschen. Lief ein Server und gibt es kein Backup aus den letzten 7 Tagen, erinnert dich das Programm.

### Was der Server noch von selbst macht

Weiter unten im „Zeitplan“ schaltest du einzeln ein, was du brauchst. Zuerst ist alles aus.

- **Nach Zeitplan starten und stoppen:** zu festen Uhrzeiten, auf Wunsch nur an bestimmten Tagen. Vor dem Stoppen werden die Spieler gewarnt.
- **Leeren Server stoppen:** nach 5 bis 720 Minuten ohne Spieler. Das geht nur bei Spielen, die melden, wie viele gerade spielen.
- **Neustart warten lassen:** Der geplante Neustart verschiebt sich, solange jemand spielt, höchstens um 3 Stunden. Der Schalter steht bei „Automatische Neustarts“.
- **Spieler begrüßen und Ansagen:** Nachrichten im Chat, wenn das Spiel das kann.
- **Befehle nach Zeitplan:** bis zu fünf Befehle für die Konsole.

Unter „Einstellungen“ > „Programm“ > „Dieser PC“ hältst du den PC wach, solange ein Server läuft, lässt Server beim Start mit Windows nacheinander starten oder den PC herunterfahren, wenn der Zeitplan den letzten Server gestoppt hat. Heruntergefahren wird nur, wenn seit 10 Minuten niemand Maus oder Tastatur benutzt hat. Zwei Minuten vorher kommt eine Meldung, eine Bewegung der Maus bricht ab.

Diese Schalter gibt es nur im Windows-Fenster, nicht im Browser.

### Zweiter Ort für Backups

Geht die Festplatte kaputt, sind Welt und Backups zusammen weg. Trag deshalb unter „Einstellungen“ > „Backups“ einen Ordner auf einem anderen Laufwerk ein, zum Beispiel `D:\Gameserver-Backups`. Jedes neue Backup wird dorthin kopiert und geprüft, jeder Server hat dort einen eigenen Ordner. Klappt das nicht, steht es beim Server, das normale Backup gilt trotzdem. Fehlt hier ein Backup, das es dort noch gibt, holst du es beim Server unter „Backups“ mit „Zurückholen“ zurück. Für einen neu angelegten Server kopierst du die ZIP von Hand in seinen Backup-Ordner, den öffnest du mit „Ordner öffnen“.

Wenn du „Kopien verschlüsseln“ einschaltest, kann nur jemand mit dem Passwort die Kopien am zweiten Ort öffnen. Schreib dir das Passwort auf: Ohne es sind die Kopien verloren. Auf einem anderen PC machst du daraus mit „Verschlüsselte Kopie öffnen“ wieder ein normales Backup.

### Backup prüfen, ausdünnen, als Server öffnen

Beim Backup unter „Mehr“ liest „Jetzt prüfen“ das ganze Backup und merkt, ob etwas beschädigt ist. „Als neuen Server öffnen“ legt einen zweiten Server mit der Welt aus dem Backup an, der erste bleibt, wie er ist.

Im Zeitplan bewahrt „Ältere ausdünnen statt löschen“ zusätzlich je ein automatisches Backup der letzten 7 Tage, 4 Wochen und 12 Monate auf. Unter „Einstellungen“ > „Backups“ steht, wie viel Platz die Backups jedes Servers belegen.

### Einstellungen des Programms

Nach jedem Backup eines Servers sichert das Programm auch die Serverliste, Zeitpläne, Farben und Einstellungen. Unter „Einstellungen“ > „Backups“ holst du sie zurück, das gilt ab dem nächsten Start. Bot-Token und Webhook-Adressen sind nicht dabei, die trägst du auf einem neuen PC selbst ein. Passwörter und Schlüssel der Server kommen nur an den zweiten Ort, wenn du die Kopien verschlüsselst.

## Eigenen Spielstand benutzen

Beim Server gibt es den Knopf „Spielstand-Ordner öffnen“. Er öffnet genau den Ordner, in dem das Spiel seine Welt speichert, und sagt dir, was hineingehört. Stoppe den Server vorher und mach ein Backup.

## Terraria

Der Terraria-Server braucht „Microsoft XNA Framework 4.0“. Fehlt es, sagt das Programm beim Starten Bescheid und nennt die Adresse bei Microsoft. In Version 1.4 kamen Befehle und „Stoppen“ bei Terraria nicht an, seit 1.5 funktioniert beides.

## CPU-Temperatur

Windows gibt sie nicht von sich aus weiter. Unter „Überwachung“ kannst du das kostenlose Programm LibreHardwareMonitor einrichten. Es braucht bei jedem Start Administratorrechte und fragt beim ersten Mal auf Englisch, ob es den Treiber PawnIO installieren darf. Entfernen geht an derselben Stelle.

## Vor dem ersten richtigen Spiel

Bei einigen Spielen ist nicht bestätigt, dass der Server beim Stoppen speichert. Das Programm zeigt dort eine Warnung: Mach dann erst einen kurzen Test.

## Freunde von außen

Unter „Freunde einladen“ steht die Adresse für deine Freunde. Dort wählst du aus, welche Server von außen erreichbar sind, und kannst die Ports automatisch im Router öffnen lassen (UPnP). Sonst gibst du die angezeigten Ports selbst frei, aber nur diese.

Deine Internetadresse kann sich ändern. Damit deine Freunde immer dieselbe benutzen, legst du auf duckdns.org kostenlos einen Namen an. Trag ihn auf der Seite „Freunde einladen“ unter „Feste Adresse mit eigenem Namen“ zusammen mit deinem Token ein. Solange ein Server freigegeben ist, prüft das Programm alle 15 Minuten, ob der Name noch stimmt. Die Ports müssen trotzdem offen sein.

Bei jedem Server kopierst du dort mit „Einladung kopieren“ einen fertigen Text für deine Freunde, mit Adresse, Passwort und einer kurzen Anleitung. Schick ihn nur Leuten, die mitspielen dürfen. „QR-Code“ zeigt die Adresse zum Abfotografieren. Startet ein freigegebener Server ohne Passwort oder Whitelist, warnt dich das Programm.

## Wo liegt was?

Alles liegt im Ordner `data` neben der exe: Server, Backups, Java und SteamCMD. Ausnahmen: LibreHardwareMonitor liegt in `%LOCALAPPDATA%\GameserverManager`, und Satisfactory speichert seine Welt in `%LOCALAPPDATA%\FactoryGame`. Darf das Programm dort nicht schreiben, benutzt es `%LOCALAPPDATA%\GameserverManager`. Probleme stehen in `data\log.txt`.

## Selbst bauen

Gebraucht wird nur Go 1.27 (Symbol und Dateieigenschaften erzeugt `go run ./tools/resources`): `./build.sh`, oder unter Windows

    go build -trimpath -ldflags "-s -w -H=windowsgui" -o dist/Gameserver-Manager.exe .

Tests: `go test ./...`. Aufbau und Regeln stehen in `docs/DESIGN.md`.

Die Schrift oben im Fenster ist Chakra Petch (Copyright 2018 The Chakra Petch Project Authors), frei nach der SIL Open Font License 1.1. Der Lizenztext steht im Quellcode unter `internal/winui/font/OFL.txt` und auf https://openfontlicense.org.
