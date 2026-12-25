# Änderungen (Add-on)

Änderungen an der Add-on-Verpackung selbst -- nicht an thermoctl. Für die Anwendung
siehe das `CHANGELOG.md` im Hauptrepository (<https://github.com/MagicalWig34653/thermoctl>).

## Unveröffentlicht

- Erste Fassung des Add-ons: `config.yaml` für `thermoctl:0.6.1`, Architekturen
  `amd64`/`aarch64`, Ingress mit eigener Anmeldung, Optionen für Datenbank
  (SQLite/MariaDB), MQTT, Meross und Störungs-Webhook.

## 0.39.0

- Verweist auf `thermoctl:0.39.0`. In der Anwendung neu: erste Bausteine für Wasserzähler (Empfang über MQTT,
  Tages- und Monatsverbräuche), noch ohne Oberfläche, REST und MCP. Ein gespeicherter Frostschutz von 0 °C steht
  mit einem Hinweis auf der Raumseite, in REST und MCP.
- Behoben: 0 °C als Frostschutz wird abgelehnt; Notbetrieb, wenn auch der Ersatzfühler ausfällt; keine Raumtemperatur
  an Ventile, solange der Raum nach ihrer Messung regelt; ein unzulässiger Tastendruck verwirft keine Messwerte mehr.
- Beim Upgrade: Die Datenbank bekommt beim Start fünf neue Tabellen, bestehende Daten bleiben unverändert. Keine neuen
  Optionen, Ports oder Rechte. Wer 0 °C als Frostschutz einträgt, bekommt jetzt einen Hinweis statt einer Speicherung.

## 0.38.1

- Verweist auf `thermoctl:0.38.1`. In der Anwendung behoben: Bei einem Fehler sagt die Meross-Kachel, dass du die
  Kontoangaben im Abschnitt „Meross-Konto“ unter den Verbindungen änderst; vorher stand dort nur „hier“.
- Beim Upgrade: nichts zu tun. Keine neuen Optionen, Ports oder Rechte; am Schema ändert sich nichts (die leere
  Migration `6a1e4c9d7b35` läuft beim Start von selbst).

## 0.38.0

- Verweist auf `thermoctl:0.38.0`. In der Anwendung neu: Das Meross-Konto lässt sich unter „System & Betrieb →
  Verbindungen“ setzen, ändern und löschen, mit Uhrzeit und Ergebnis der letzten Anmeldung. Am Telefon lassen sich
  die Abschnitte der Übersicht als Liste umsortieren. Das Wandtablett zeigt im Notbetrieb keinen alten Messwert mehr.
- Beim Upgrade: nichts zu tun. Die Optionen `meross_email` und `meross_password` sind nur noch der Startwert: Sobald
  du auf der Seite etwas speicherst oder löschst, ändern sie nichts mehr. Keine neuen Optionen, Ports oder Rechte.
  Die Migration `d3a9f1c7b5e2` (drei optionale Spalten) läuft beim Start.

## 0.37.0

- Verweist auf `thermoctl:0.37.0`. In der Anwendung neu: Der Relaisverschleiß zeigt am Handy je Gerät eine Karte
  und beim Laden Platzhalter; Fehler beim Versand einer Meldung stehen auf Deutsch mit nächstem Schritt da,
  „Token entfernen“ fragt nach, und das Ziel heißt überall „Adresse“; am Handy beginnt der Datenfluss mit der Liste.
- Beim Upgrade: Die Variablen `THERMOCTL_DB_POOL_SIZE`, `_MAX_OVERFLOW`, `_POOL_TIMEOUT` und `_POOL_RECYCLE` gibt
  es nicht mehr (feste Werte 10, 20, 30 s, 1800 s). Wer eine davon im `env`-Feld gesetzt hat, kann sie entfernen;
  sie wird ohne Fehlermeldung ignoriert. Sonst ist nichts zu tun: keine neuen Optionen, am Schema ändert sich nichts.

## 0.36.0

- Verweist auf `thermoctl:0.36.0`. Aufräum- und Absicherungsfreigabe; an der Bedienung ändert sich nichts. In der
  Anwendung:
  - `/healthz` meldet die Version, unter der das Abbild getaggt ist (0.35.0 nannte sich dort noch 0.34.0).
  - Raumsuche und Zugriff auf die Einstellungszeile stehen je einmal in der Domäne; REST, Oberfläche, Wandtablett
    und MCP benutzen dieselbe Regel, Antworten und Fehlermeldungen bleiben, wie sie waren.
  - Leser für Altsystem-Daten und nur von Tests benutzte Funktionen sind entfernt.
- Beim Upgrade: nichts zu tun. Keine neuen Optionen, Ports oder Rechte. Eine leere Markierungsmigration
  (`f3a8c6d2b714`) läuft beim Start; am Datenbankschema ändert sich nichts.
- Die Versionsnummer in der Anwendung stimmt ab dieser Fassung mit dem Abbild überein (0.36.0).

## 0.35.0

- Verweist auf `thermoctl:0.35.0`. Neu in der Anwendung:
  - Empfänger der Störungsmeldungen unter „System & Betrieb → Meldungen“ einrichten, ändern und löschen.
  - Zigbee-Geräte werden an der IEEE-Adresse erkannt: Umbenennen behält Raum und Verlauf; neue Hardware unter dem
    Namen eines umbenannten Geräts bekommt einen eigenen Eintrag.
  - Gelöschte Räume werden auch nach Ausfall oder Neustart bei Home Assistant abgemeldet.
  - Ein MQTT-Befehl, der auf eine belegte Datenbank trifft, wird wiederholt statt verworfen.
- Beim Upgrade: keine neuen Optionen, Ports oder Rechte. Zwei ergänzende Datenbankmigrationen laufen beim Start
  (Meldungsempfänger, IEEE-Adresse).
- `notify_webhook` und `notify_webhook_token` sind nur noch der Startwert: Sobald in der Oberfläche gespeichert oder
  gelöscht wurde, gilt das dort Gespeicherte. Die Werte liegen dann in der Datenbank und in deren Backup.
- Die Anwendung zeigt als Versionsnummer noch 0.34.0 an; das Abbild ist 0.35.0.

## 0.34.0

- Verweist auf `thermoctl:0.34.0`. Neu in der Anwendung:
  - Gerätekarte am Handy: ganz im ersten Bildschirm, Suche und Legende hinter „Mehr“, größere Treffflächen am Touch.
  - Bediengeräte: ohne gespeicherten Kanal steht die Verwendung auf „Nicht belegt“; Speichern erst mit gewählter
    Verwendung.
  - Wochenplan am Handy: „Neue Zeit anlegen“ direkt unter dem Wochenraster.
  - Deaktivierte Primärknöpfe sind lesbar.
- Beim Upgrade: keine neuen Optionen, Ports oder Rechte. Die einzige Migration ist eine leere
  Markierungsmigration, am Schema ändert sich nichts.

## 0.33.0

- Verweist auf `thermoctl:0.33.0`. Neu in der Anwendung:

  - **Verlauf, Hilfe an „Geplanter Sollwert“:** Das „?“ erklärt den Wert jetzt auch bei Übersteuerung, Urlaub
    und „Aus“ richtig. In der Wohnungssicht heißt die Hilfe wie der Wert daneben („Zielwert“). Passen die
    Datenreihen nicht ins Fenster, führt „Weitere Datenreihen“ zu den übrigen.
  - **Regelvorgaben: „Erneut versuchen“ funktioniert wieder:** Schlug das Laden fehl, erschien das Formular
    nach dem erneuten Versuch gar nicht. Sonnenabsenkung, Außenfühler und Meldungen waren nicht betroffen.
  - **Kiosk ohne Verbindung:** Bei einer laufenden Übersteuerung steht der Tag jetzt immer dabei, damit ein
    stehengebliebener Stand von gestern nicht wie heute aussieht.
  - **Kiosk, Raumdialog ohne Verbindung:** Auch der geöffnete Raum zeigt jetzt „Keine Verbindung“ und sperrt das
    Bedienen. Hat der Ausfall vor heute begonnen, steht der Tag dabei.
  - **Handy: nichts springt mehr beim Laden (U34):** Auf den 11 Seiten, die am Handy über CLS 0,1 lagen, sind es
    jetzt weniger als 0,06. Die Fußzeile erscheint erst nach dem Laden, der Verlauf reserviert Platz fürs Diagramm.
  - **Schalter „Aus“ im hellen Modus erkennbar (U24):** Die ausgeschaltete Spur ist deutlich grau; im
    Kiosk-Dialog steht „Aus“ bzw. „Ein“ daneben.
  - **Verlauf, „Geplanter Sollwert“:** Die Datenreihe nennt alle Quellen statt nur den Wochenplan.
  - **Beim Upgrade:** Eine leere Markierungsmigration kennzeichnet diese Freigabe; am Schema ändert sich nichts.

- Keine neuen Add-on-Optionen, Ports oder Rechte. Upgrade-Hinweis: Die Datenbank bekommt beim
  Start nur eine leere Markierungsmigration, am Schema ändert sich nichts. Vor dem Update ein
  Add-on-Backup anlegen.

## 0.32.0

- Verweist auf `thermoctl:0.32.0`. Neu in der Anwendung:

  - **Panel und Kiosk in „Aus“ und Notbetrieb, Verhalten ändert sich:** Ein Raum in „Aus“ oder im Notbetrieb
    nimmt von außen (Kiosk, Wandgerät, MQTT) keinen Sollwert, keinen Boost und keine Modus-Temperatur mehr an;
    der Kiosk sagt, warum.
  - **Anmeldung und Raumseite:** Nach einem falschen Passwort steht der Cursor wieder im Passwortfeld. Die
    Raumseite hat schon beim Laden eine Überschrift, und das Menü markiert dort nicht mehr die Startseite.
  - **Fehler und Laden in Alltagssprache:** Unlesbare Antworten und Startfehler heißen nicht mehr wie
    Technikmeldungen, die Geräte-Seiten bieten „Erneut versuchen“, und nach einem Speichern mit unklarem Ausgang
    sagt die Oberfläche das und liest neu.
  - **Ruhigeres Laden:** Verlauf und Verbindungen springen beim Laden nicht mehr.
  - **Notbetrieb und leere Anlage:** Hinter „—“ steht keine Einheit mehr; ohne Räume behauptet die Oberfläche
    vor der Antwort nichts über fehlende Rechte.
  - **Barrierefreiheit:** Hilfe-Knöpfe stehen neben den Überschriften, gleich lautende Knöpfe nennen dem
    Screenreader ihr Ziel, Akzentfarben heben sich im Dunkeln deutlicher ab.
  - **Seiten laden auch bei belegter SQLite-Datei;** Datenbankarbeit im Hintergrund blockiert den Dienst nicht
    mehr. **Beim Upgrade:** SQLite-Dateien laufen jetzt einheitlich im WAL-Betrieb mit `synchronous=FULL`.
  - **Beim Upgrade:** Eine leere Markierungsmigration kennzeichnet diese Freigabe; am Schema ändert sich nichts.
  - **Anlagenbild am Handy:** Fühler, Raum und Aktor stehen bei schmaler Fläche untereinander statt
    rechts außer Sicht. Der Brückenstatus ist ein Hinweis statt einer Pille, und die gewählte
    Darstellung (Diagramm/Liste) trägt Haken und Rand.
  - **Wochenplan:** Kurze Zeitbereiche zeigen statt „N..“ die Temperatur („17°“); keine Beschriftung wird mehr
    abgeschnitten, der Tooltip nennt auch die Temperatur.
  - **Bediengeräte:** keine Typangaben wie „numeric“ mehr, Schrittweite mit Komma, mehr
    Gerätefelder mit Alltagsnamen.
    Der technische Feldname steht nur noch unter „Technische Details“; unbekannte Felder heißen
    „Weiteres Gerätefeld“; bei K steht „1 K = 1 °C Unterschied“.

- Keine neuen Add-on-Optionen, Ports oder Rechte. Upgrade-Hinweise:
  - **SQLite läuft jetzt im WAL-Betrieb** (`synchronous=FULL`). Neben der Datenbankdatei unter
    `/data` liegen dann `-wal`- und `-shm`-Dateien; sie gehören dazu. Wer die Datenbank von Hand
    kopiert, stoppt vorher das Add-on und nimmt alle drei Dateien mit.
  - In „Aus“ und im Notbetrieb werden Befehle von Kiosk, Wandgerät und MQTT abgewiesen –
    Automationen darauf prüfen.
  - Die Migration dieser Freigabe ist eine leere Markierung, am Schema ändert sich nichts.

## 0.31.0

- Verweist auf `thermoctl:0.31.0`. Neu in der Anwendung:

  - **Deutsch statt Rohwerte:** Die Abzeichen unter „Verbindungen“ heißen „Läuft“, „Eingerichtet“,
    „Ausgeschaltet“ oder „Nicht bereit“ statt `running`/`off`, und der Anlagenurlaub zeigt
    `12.12.2026` statt `2026-12-12`.
  - **Temperaturen je Modus:** Scheitert das Speichern teilweise, steht jetzt da, welcher Modus
    gespeichert wurde und welcher nicht; das ungültige Feld ist kräftiger umrandet. Serverfehler ohne
    Meldung heißen nirgends mehr „Internal Server Error“.

- Keine neuen Add-on-Optionen, Ports oder Rechte. Upgrade-Hinweis: Die Datenbank bekommt beim
  Start eine neue Spalte für den PI-Impulsschutz je Raum (Vorgabe aus, bestehende Räume regeln
  wie bisher).

## 0.30.0

- Verweist auf `thermoctl:0.30.0`. Neu in der Anwendung: externe Zigbee2MQTT-Quelle anbindbar,
  lokaler Gesundheitszustand `GET /api/v1/health` (Leserecht `health.read`), Datenpunkt sichern
  und gezielt wiederherstellen, Stellprobe aus der Ferne (ein Ausgang höchstens 5 Minuten),
  `thermoctl-mcp` für Mieter mit Vorauswahl und Widerruf beim Sperren, Kiosk-Dashboard mit
  Status in Klartext. Verbessert: gleiche Statuswörter auf Raumkarte und Kiosk, Räume-Liste und
  Zigbee-Netzkarte, Bedienung am Handy.
- Behoben: **Der Raum-Nummern-Fehler aus 0.27.0 (siehe Warnhinweis unter 0.29.0) ist behoben** –
  Raum-IDs werden nicht mehr wiederverwendet, Matter-Endpunkte gelöschter Räume werden entfernt.
  Außerdem: bestätigter Fensteralarm bleibt über Messlücken erhalten; ein externes „Aus“ beendet
  die Heizfrist; SONOFF SNZB-02UL richtig angedockt; stumme MariaDB beim Datenpunkt endet mit
  Fehler statt zu hängen.
- Keine neuen Add-on-Optionen, Ports oder Rechte. Die neuen Einstellungen der Anwendung
  (externe Zigbee2MQTT-Quelle, Gateway-Gesundheitsprüfung) lassen sich bei Bedarf über das
  freie Feld `env` setzen.

## 0.29.0

- Verweist auf `thermoctl:0.29.0`. Neu in der Anwendung: Die Matter-Bridge kann neben den
  Thermostaten einen virtuellen Fensterkontakt, Raum- und Außentemperatur, Boost,
  Sensorstörung, Fensteralarm und „Regelung unscharf“ anbieten; unter **System & Betrieb →
  Verbindungen → Matter** ist für alle Räume und je Raum wählbar, was erscheint. Ein
  erkannter Temperatursturz erscheint sofort als offenes Fenster. Bridge und Geräte melden
  Hersteller, Modell, Seriennummer und Version. Behoben: Matter „Heizen“ direkt nach „Aus“
  wurde verworfen; der Container konnte hängen, wenn Web- und MCP-Dienst gleichzeitig endeten.
- **Bekannter Fehler seit 0.27.0 (wird in einer Folgeversion behoben):** Mit SQLite (der
  Voreinstellung) bekommt ein neu angelegter Raum dieselbe Nummer wie der zuvor gelöschte Raum
  mit der höchsten Nummer. Matter-Geräte und Apple-Home-Automationen des gelöschten Raums
  wirken dann auf den neuen Raum und können ihn zum Beispiel auf „Aus“ schalten; der
  Frostschutz bleibt wirksam. Bis zur Behebung: nach dem Löschen eines Raums die Automationen
  des alten Raums in Apple Home entfernen, bevor ein neuer Raum angelegt wird.
- **Beim Upgrade zu wissen:**
  - Zwei Datenbankmigrationen laufen beim ersten Start. Eine bisherige Höchstdauer der
    Fenster-Erkennung von 90 Minuten oder höchstens 60 Minuten wird 120; laufende
    Temperatursturz-Episoden beginnen neu. Ein dadurch endender Fensteralarm wird im ersten
    Regelzyklus als Entwarnung gemeldet. Sind Außentemperatur oder Fensterkontakt dann
    unbekannt, kann der Alarm per MQTT und Matter auf „an“ stehen bleiben, bis ein späterer
    Fensteralarm endet.
  - **Ein Temperatursturz schaltet die Heizung nicht mehr sofort ab,** sondern erst nach der
    einstellbaren Abschaltverzögerung (ab Werk 60 Minuten).
  - Fensterkontakt und Außentemperatur erscheinen ab Werk in Apple Home; ausgeblendete Geräte
    verschwinden dort, die Raumzuordnung muss danach eventuell neu gesetzt werden. Bestehende
    Kopplungen bleiben erhalten.
  - Broker mit Zugriffsregeln: thermoctl muss `<präfix>/matter/config` schreiben, die Bridge
    es lesen dürfen.
  - Keine neuen Add-on-Optionen. Mit echtem Apple Home, Home Assistant und Google Home nicht
    geprüft.

## 0.28.0

- Verweist auf `thermoctl:0.28.0`. Neu in der Anwendung: Unter **System & Betrieb →
  Verbindungen** zeigt die Weboberfläche die Matter-Bridge mit Status, **QR-Code und
  Kopplungscode** und einer Anleitung. Mehrere Smart-Home-Systeme lassen sich
  nacheinander koppeln („Weiteres System koppeln“, 15-Minuten-Fenster mit eigenem Code),
  einzeln entfernen oder alle zurücksetzen.
- **Beim Upgrade zu wissen:** Keine neuen Optionen, keine Datenbankmigration. Ein- und
  ausgeschaltet wird die Bridge weiter mit `matter_bridge`. Den Code muss niemand mehr im
  Protokoll suchen; er steht dort weiterhin genau einmal beim ersten Start. Wer schon
  gekoppelt hat, muss nichts tun.

## 0.27.0

- Verweist auf `thermoctl:0.27.0`. Die experimentelle Matter-Bridge lässt sich
  mit `matter_bridge` aktivieren (Vorgabe aus). Bei aktiviertem MQTT werden alle
  thermoctl-Zonen beim Start übernommen. Optional ist `matter_port` wählbar.
- **Auch bei ausgeschalteter Bridge gilt das Host-Netz.** Port 8000 und im
  MCP-Portmodus `mcp_port` sind direkt am Host erreichbar. Die bisherige
  Netzwerkeinstellung zur Portfreigabe entfällt. Port 8000 muss frei sein, damit
  das Add-on starten und die Heizung regeln kann. Reverse Proxys verwenden die
  Host-Adresse. Der direkte Zugang bleibt HTTP, Ingress ist weiterhin verfügbar.
  Die Sicherheitsbewertung sinkt. Details und Kopplung in `DOCS.md`.

## 0.26.0

- Zeigt jetzt auf `thermoctl:0.26.0`.
- **Beim Upgrade zu wissen:**
  - **Vorher prüfen, wo die Fenster-Erkennung per Temperatursturz eingeschaltet ist** (je Raum, Vorgabe: aus). Sie rechnet neu, und wo sie an ist, **kann sie jetzt die Heizung dieses Raums abschalten**; die frühere Fassung hat an der Anlage nie ausgelöst. Nicht an einer echten Anlage abgenommen. Eine Erkennung ohne Wirkung auf die Heizung gibt es noch nicht.
  - **Vier Datenbankmigrationen** (`b5d1f8a3c264`, `c7e2a9f4d813`, `e3b7c1d9a452`, `a4d9c7e2b815`) laufen beim ersten Start automatisch; vorher sichern. Beim ersten Start kann es bei großem Protokoll etwas länger dauern. Eine Sturzschwelle, die noch auf 1,5 K steht, wird auf 0,8 K umgestellt. Keine neuen Add-on-Optionen, `config.yaml` bleibt bis auf die Version unverändert.
  - **Das Abbild ist größer:** Es enthält jetzt Node 22 für die Matter-Bridge.
  - **Matter-Bridge: im Add-on nicht vorgesehen.** Sie ist experimentell und standardmäßig aus. Dem Add-on fehlen Optionen, Host-Netz und der Matter-Port 5540; Apple Home oder Google Home würden sie nicht finden. Nicht über `env` einschalten.
- **Neu in der Anwendung:** befristete Übersteuerung über MQTT; I-Anteil anzeigen, zurücksetzen und setzen; Verlauf mit Standardraum; Schaltprotokoll am Handy. Behoben: Anmeldedrosselung, gleichzeitige Verwaltung, Zeitumstellung, Übersteuerungen, mobile Navigation. Einzelheiten im Hauptrepository.

## 0.25.0

- Zeigt jetzt auf `thermoctl:0.25.0`.
- **Beim Upgrade zu wissen:**
  - **Eine Datenbankmigration** (`a3e8c5d17b94`) läuft beim ersten Start automatisch: fünf neue Raumspalten für die PI-Erweiterungen, die Obergrenze für Kp steigt von 0,50 auf 3,00, dazu eine Spalte für die Vorsteuerung im Schattenprotokoll. Keine neuen Add-on-Optionen, `config.yaml` und Schema bleiben unverändert. Rückwärts wird ein Kp über 0,50 auf 0,50 gesetzt.
  - **Neue PI-Regeln sind standardmäßig aus:** Abbaufaktor bei Überschuss, Integraltrennung und Vorsteuerung ändern nichts, bis sie je Raum aktiviert werden. Das PI-Verhalten bleibt gegenüber 0.24.0 bitgleich, ebenso der Ein/Aus-Betrieb.
  - **Beta, nicht an der Anlage gemessen:** Die Wirksamkeit ist nur in Simulation und Replay gezeigt. Dort bleibt das Überschwingen nach Sonne bei +0,6 bis +0,7 K (Ziel ≤ +0,3 K) und die Zeit im Band ±0,2 K bei etwa 76 % auf der trägen Strecke (Ziel ≥ 80 %). Der Vorsteuerungswert c ist ein fester Raumparameter, ein lernender Wert fehlt. Praxisdaten folgen nach dem Update.
  - Enthält außerdem Sicherheitskorrekturen (Rechteprüfung, Zeitstempel in der Zukunft) und einheitliche Grenzen und Meldungen für Hysterese und Mindestzeiten in Raumeinstellungen und globalen Vorgaben; Einzelheiten im Hauptrepository.
- **Neu in der Anwendung:** Kp bis 3,00; Abbaufaktor bei Überschuss, Integraltrennung und Vorsteuerung mit der Außentemperatur (Raumtechnik, REST, MCP); die Vorsteuerung erscheint in den Entscheidungen.

## 0.24.0

- Zeigt jetzt auf `thermoctl:0.24.0`.
- **Beim Upgrade zu wissen:**
  - **Eine Datenbankmigration** (`f7c2a91d4e08`) läuft beim ersten Start automatisch: Die Hysterese-Spalten speichern vier statt zwei Nachkommastellen. Bestehende Werte bleiben unverändert. Keine neuen Add-on-Optionen, `config.yaml` und Schema bleiben unverändert. Rückwärts wird auf Hundertstel gerundet, aber nie auf 0.
  - **Raumhysterese:** Ein Eigenwert muss jetzt mindestens 0,0001 K betragen (vorher war auch 0 speicherbar). Ein Raum mit Eigenwert 0 lässt sich erst nach Eingabe eines gültigen Werts wieder speichern; gespeicherte Werte werden nicht verändert.
  - Enthält außerdem die bis dahin unveröffentlichten Änderungen der Anwendung (PI behält den Integralanteil bei Gates und Neustart, Verbindungsanzeige, Touch-Ziele, Raumseite); Einzelheiten im Hauptrepository.
- **Neu in der Anwendung:** Die Hysterese ist bis 0,0001 K einstellbar (Raumtechnik, Regelvorgaben, Hysterese beim Wiederanlauf), Schritte von 0,0001 K. Feinere Werte werden abgelehnt statt gerundet.

## 0.23.0

- Zeigt jetzt auf `thermoctl:0.23.0`.
- **Beim Upgrade zu wissen:**
  - **Eine Datenbankmigration** (`e9b4c27a1f60`) läuft beim ersten Start automatisch: eine neue Spalte `zone.fault_notifications_enabled` (Vorgabe an). Bestehende Räume ändern ihr Verhalten nicht. Keine neuen Add-on-Optionen, `config.yaml` und Schema bleiben unverändert. Rückwärts entfällt die Spalte wieder.
  - **MCP:** ein neues Werkzeug `set_fault_notifications` (damit 28); es schreibt ins Änderungsprotokoll und braucht `zone.manage`.
- **Neu in der Anwendung:** Ein Schalter je Raum für Ausfallbenachrichtigungen (Raumtechnik, REST, MCP). Ausgeschaltet entfällt nur die Benachrichtigung per Webhook für Störungen dieses Raums (Sensor, Notbetrieb, festhängender Messwert, Fenster-Alarm, Schaltbefehl); die Störung bleibt in der Oberfläche und im Schaltprotokoll sichtbar. Anlagenweite Meldungen und Mieter-Problemmeldungen sind unberührt. Im Zweifel wird zugestellt.

## 0.22.2

- Zeigt jetzt auf `thermoctl:0.22.2`.
- **Beim Upgrade zu wissen:**
  - **Keine Datenbankmigration**, keine neuen Add-on-Optionen; `config.yaml` und Schema bleiben unverändert.
  - **Die PI-Regelung verhält sich anders:** Der Integralanteil bleibt bei Moduswechsel (Tag/Nacht), Übersteuerung, Boost, Urlaub und bei einer Zeitlücke erhalten und wird nicht mehr auf 0 gesetzt. Wer PI nutzt (Beta), sieht im Schaltprotokoll `angehalten` statt `zurueckgesetzt` bei Zeitlücken und den Rücksetzgrund `sollwertkontext_wechsel` nicht mehr. Fenster, Frostschutz, Sensorausfall, Ventilschutz und Neustart setzen weiterhin zurück.
- **Behoben in der Anwendung:** Ein kurzer Internetausfall stoppte die Regelung für alle Zonen. Ein Netzfehler (DNS, Timeout) bei der Meross-Anmeldung brach den Regelzyklus ab, auch für Räume ohne Meross-Aktor; nach drei verpassten Zyklen setzte die PI-Regelung ihren Integralanteil zurück, und der Raum lag danach Stunden unter Soll. Jetzt läuft der Zyklus weiter, die Meross-Anmeldung wird nach einer Minute erneut versucht.

## 0.22.1

- Zeigt jetzt auf `thermoctl:0.22.1`.
- **Beim Upgrade zu wissen:**
  - **Eine Datenbankmigration** (`d4a8e1b73c52`) läuft beim ersten Start automatisch: zwei neue Indizes auf `shadow_decision`. Bei großer Historie (Hunderttausende Zeilen je Zone) kann das Anlegen einige Sekunden bis Minuten dauern; der Dienst startet danach normal. Rückwärts werden die Indizes wieder entfernt. Keine neuen Add-on-Optionen, `config.yaml` und Schema bleiben unverändert.
- **Behoben in der Anwendung:** Die Oberfläche war zeitweise sehr zäh (Aufrufe von 10 bis 14 s). Ursache war der Regelzyklus, der je Zone die gesamte Entscheidungshistorie las und dabei alle Anfragen blockierte; sie wächst täglich. Jetzt genügen wenige Indexzugriffe. Die Raumübersicht lädt außerdem deutlich weniger Abfragen und aggregiert in der Datenbank.

## 0.22.0

- Zeigt jetzt auf `thermoctl:0.22.0`.
- **Beim Upgrade zu wissen:**
  - **Eine Datenbankmigration** (`c7e2a4f91d38`) läuft beim ersten Start automatisch; bestehende Fühlerzuordnungen werden übernommen. Keine neuen Add-on-Optionen, `config.yaml` und Schema bleiben unverändert. **Die Rückwärtsmigration ist verlustbehaftet:** Wer auf eine ältere Fassung zurückgeht, behält je Zone nur den ersten Fühler.
  - **REST:** `POST|PUT /api/v1/zones` nimmt `temperature_source_device_ids` (Liste) statt `temperature_source_device_id` an. Das alte Feld ergibt `422`; Skripte und Automationen, die es senden, müssen angepasst werden. Fehlt die Liste oder ist sie `null`, bleiben die Fühler unverändert.
  - **Teilausfall löst keinen Notbetrieb aus:** Fällt ein Fühler aus, regelt der Raum mit den übrigen weiter; Notbetrieb erst ohne brauchbaren Fühler.
  - Die neuen Anwendungseinstellungen (`THERMOCTL_DB_POOL_*`, `THERMOCTL_LOOP_MONITOR_ENABLED`) sind im Add-on nicht als Optionen herausgeführt: Der Datenbankpool wirkt nur bei MariaDB (Vorgaben passen), der Schleifenmesser ist standardmäßig an.
- **Neu in der Anwendung:** Mehrere Temperaturfühler je Raum, die Raumtemperatur ist der Mittelwert der brauchbaren Fühler (Thermostate sind als Fühler nicht zugelassen; die Fenstererkennung per Temperatursturz bewertet jeden Fühler einzeln). Messbarkeit: Antwortzeiten im Log (`dauer_ms`), Warnung bei blockierter Ereignisschleife, Frontend-Timeout von 30 s. Behoben: Ein Zigbee2MQTT-Gerät mit überlangem Textwert führte bei MariaDB zu „Data too long“ und verwarf die ganze Nachricht.

## 0.21.1

- Zeigt jetzt auf `thermoctl:0.21.1`.
- **Beim Upgrade zu wissen:** keine Migration, keine neuen Add-on-Optionen, `config.yaml` und Schema bleiben unverändert. Die Sonnenabsenkung greift seltener: nur noch bei direkter Sonne, nicht mehr bei hellem diffusem Licht.
- **Behoben in der Anwendung:** Die Sonnenabsenkung wurde bei dichtem Nebel ausgelöst und heizte unnötig wenig. Sie entscheidet jetzt nach der Direktstrahlung statt nach der Globalstrahlung.

## 0.21.0

- Zeigt jetzt auf `thermoctl:0.21.0`.
- **Beim Upgrade zu wissen:**
  - **Zwei Datenbankmigrationen** beim ersten Start (Aufbewahrung des Schaltprotokolls, `audit.read` raumbezogen). Keine neuen Add-on-Optionen, `config.yaml` und Schema bleiben unverändert. Wer auf eine ältere Fassung zurückgeht, verliert dabei alle auf Räume beschränkten Vergaben von `audit.read`.
  - **Das Gruppenprofil sperrt nichts mehr:** Sichtbarkeit und Zugriff folgen allein den Rechten. Ein Konto mit Wohnungsprofil sieht Geräte, Betrieb, Berichte und Verwaltung, sobald es das passende Recht hat. Prüfen Sie vor dem Upgrade, ob Mietergruppen solche Rechte tragen.
  - **Das Schaltprotokoll hat eine Obergrenze:** höchstens 3 Jahre und etwa 2 GiB (Seite „Regelvorgaben“). Der erste Aufbewahrungslauf nach dem Upgrade kann bei einem großen Bestand länger dauern.
  - **REST:** `PUT /control/defaults` verlangt zwei neue Felder (`command_log_retention_days`, `command_log_max_mb`).
- **Neu in der Anwendung:** Vorschau der Oberfläche eines Kontos für Administratoren; `audit.read` lässt sich auf Räume beschränken; mehr Vorgänge im Audit (Token-Ausstellung, Bediengeräte, Einrichtung, Boost, Testmeldung); das letzte Konto mit `group.manage` ist geschützt; am eigenen Konto lässt sich nichts verwalten, und niemand vergibt mehr Rechte, als er selbst hat.

## 0.20.3

- Zeigt jetzt auf `thermoctl:0.20.3`.
- **Beim Upgrade zu wissen:**
  - **Keine Migration**, keine neuen Add-on-Optionen. `config.yaml` und Schema bleiben unverändert.
  - **Glow „Intensiv“:** Hinter dem Seitenkopf erschien ein Kasten; er ist weg.
  - Praxistest an der echten Anlage und unter Home-Assistant-Ingress steht weiter aus (siehe 0.18.0).

## 0.20.2

- Zeigt jetzt auf `thermoctl:0.20.2`.
- **Beim Upgrade zu wissen:**
  - **Keine Migration**, keine neuen Add-on-Optionen. `config.yaml` und Schema bleiben unverändert.
  - **Räume anlegen geht wieder über das Menü:** „Übersicht“ ist eine Gruppe mit „Übersicht“ und „Räume“. Seit 0.19.0
    war die Seite nur noch erreichbar, solange es noch keinen Raum gab.
  - **Seiten laden nach einem gescheiterten Nachladen von selbst neu** (einmal wiederholt, dann einmal neu geladen).
    Der Fehler „lädt erst beim zweiten Mal“ ließ sich nicht nachstellen; ob diese Abhilfe ihn an der Anlage beseitigt,
    ist offen.
  - Praxistest an der echten Anlage und unter Home-Assistant-Ingress steht weiter aus (siehe 0.18.0).

## 0.20.1

- Zeigt jetzt auf `thermoctl:0.20.1`.
- **Beim Upgrade zu wissen:**
  - **Keine Migration**, keine neuen Add-on-Optionen. `config.yaml` und Schema bleiben unverändert.
  - **Glow hat sechs Stufen** (Schieberegler im Darstellungsdialog, 0 ist aus) und leuchtet feiner; wer ihn vorher
    gewählt hatte, bekommt „Mittel“.
  - **Einheitliches Symbol:** Das Zifferblatt des Add-ons ist jetzt auch das Symbol der Anwendung, der iOS-Web-App,
    der Anmeldung und des Browser-Tabs. Wer die Web-App schon mit dem alten Symbol angelegt hat, entfernt sie einmal und
    fügt sie neu hinzu.
  - Außerdem: Raum bedienen auf schmalen Kacheln (Handy) behoben, Verlaufsüberschriften nur noch mit dem Raumnamen.
  - Praxistest an der echten Anlage und unter Home-Assistant-Ingress steht weiter aus (siehe 0.18.0).

## 0.20.0

- Zeigt jetzt auf `thermoctl:0.20.0`.
- **Beim Upgrade zu wissen:**
  - **Zwei Datenbankmigrationen** (neue Kachelart „Raum bedienen“, Tabellen für Übersichtsvorlagen). Sie laufen beim Start
    von selbst. `config.yaml` und Schema der Add-on-Optionen bleiben unverändert.
  - **Neu in der Anwendung:** Kachel „Raum bedienen“ auf der Übersicht, Vorlagen für die Übersicht neuer Personen und
    die Möglichkeit, die Übersicht beliebiger Personen zu bearbeiten (Personen & Rechte, Reiter „Übersichten“; Recht
    `user.manage`), 20 statt 6 Akzentfarben, sichtbarerer Glow.
  - **iOS:** Das Symbol der Web-App fehlte. Wer thermoctl schon ohne Symbol zum Home-Bildschirm hinzugefügt hat, entfernt
    die Web-App einmal und fügt sie neu hinzu.
  - Praxistest an der echten Anlage und unter Home-Assistant-Ingress steht weiter aus (siehe 0.18.0).

## 0.19.1

- Zeigt jetzt auf `thermoctl:0.19.1`.
- **Beim Upgrade zu wissen:**
  - **Keine Migration**, keine neuen Add-on-Optionen. `config.yaml` und Schema bleiben unverändert.
  - **Neue Begriffe in der Oberfläche:** „Primärrolle“ statt „Führung“ und „Standby“ statt „Reserve“ für die Rolle einer
    Instanz im Aktiv-Bereitschafts-Verbund. Die Schnittstelle bleibt unverändert; die Einstellungssuche findet die Seite
    auch unter den alten Begriffen.
  - **Der Glow ist kräftiger und hat drei Stufen** (Dezent, Kräftig, Intensiv); die Stufe wählt man im
    Darstellungsdialog.
  - Praxistest an der echten Anlage und unter Home-Assistant-Ingress steht weiter aus (siehe 0.18.0).

## 0.19.0

- Zeigt jetzt auf `thermoctl:0.19.0`.
- **Beim Upgrade zu wissen:**
  - **Eine Datenbankmigration** (Anordnung der Gerätekarte, Tabellen `map_layout*`). Sie läuft beim Start von
    selbst; ein Eingriff ist nicht nötig.
  - **Keine neuen Add-on-Optionen.** `config.yaml` und Schema bleiben unverändert.
  - **Die Anordnung der Gerätekarte liegt jetzt auf dem Server**, je Benutzer. Ein Administrator mit dem
    anlagenweiten Recht `device.manage` kann sie als Vorgabe für alle hinterlegen. Eine bisher nur im Browser
    gespeicherte Anordnung wird als Rückfall gelesen, aber nicht automatisch hochgeladen.
  - **Nach einem Start zeigt die Anlage „Führung wird ermittelt“ statt „Reserve“**, solange der Anspruch einer
    abgestürzten Vorgängerinstanz noch gültig ist (Standard fünf Minuten). In dieser Zeit schaltet die Instanz nichts,
    genau wie als Reserve; an der Schaltlogik hat sich nichts geändert.
  - Praxistest an der echten Anlage und unter Home-Assistant-Ingress steht weiter aus (siehe 0.18.0).
- Neu in der Anwendung: aufklappbare Navigation, Glow-Schalter im Darstellungsdialog, schnellere Seiten (Seiten werden
  erst beim Aufruf geladen, Dateien lange gecacht und komprimiert), Anordnung der Gerätekarte auf dem Server.

## 0.18.0

- Zeigt jetzt auf `thermoctl:0.18.0`.
- **Beim Upgrade zu wissen:**
  - **Eine Datenbankmigration** (Dashboard-Layouts je Benutzer). Sie läuft beim Start von
    selbst; ein Eingriff ist nicht nötig.
  - **Keine neuen Add-on-Optionen.** `config.yaml` und Schema bleiben unverändert.
  - **Die komplette Weboberfläche wurde ersetzt.** Es gibt nur noch eine gemeinsame
    Oberfläche; was sichtbar ist, folgt den Rechten der Person. Alte Lesezeichen leiten
    weiter (alle früheren GET-Pfade führen auf `/app`), alte Formular-POSTs gibt es nicht mehr.
  - **Der Kiosk-Link `/kiosk/{token}` bleibt gültig** und führt auf die neue Kioskansicht.
    Die braucht JavaScript; die alte Kioskseite lief auch ohne.
  - **Ingress bleibt nutzbar** (Asset-Pfade relativ, der Präfix wird zur Laufzeit eingesetzt).
  - **Noch nicht an der echten Anlage und unter Home-Assistant-Ingress erprobt** (auch
    Passkey-Anmeldung mit echtem Authenticator und Touchgeräte). Bitte nach dem Update einmal
    Anmeldung, Übersicht, Wochenplan und Kiosk durchgehen.
  - **Teilweise noch offen:** einen Schaltpunkt ohne Zeiger oder Touch neu anlegen (per Tastatur
    nur verschieben und kürzen) sowie drei Anzeigefelder der Notbetrieb-Aktortabelle. Die
    offenen Entscheidungen des Projektinhabers stehen im Hauptrepository in `docs/STATUS.md`.
  - Mieter-Konten können Wochenplan-Zeiten ihrer Räume bearbeiten, weil allein das Recht
    `schedule.manage` je Raum entscheidet, nicht mehr das Oberflächenprofil.
- Neu in der Anwendung:
  - **Neue Weboberfläche (Svelte 5)** mit gemeinsamer Shell, sieben Menübereichen und
    Einstellungssuche, persönlichem Dashboard, Wochenplan-Editor (Ziehen, Rückgängig),
    Verlauf mit Zoom und CSV-Export, Gerätekarte und Anlagenbild, eigener Kioskansicht,
    Akzentfarben und Hell/Dunkel sowie Passkey-Anmeldung.
  - Die alte Jinja/HTMX/Bootstrap-Oberfläche ist entfernt; REST-API, MCP und MQTT sind
    unverändert.

## 0.17.1

- Zeigt jetzt auf `thermoctl:0.17.1`.
- **Beim Upgrade zu wissen:** Keine Datenbankmigration, keine neuen Felder oder Optionen. Es
  ändert sich nur die Zuordnungskarte; die Regelung verhält sich unverändert.
- Neu in der Anwendung:
  - **Zuordnungskarte, Thermostatventile:** Die Betriebsart folgt aus den gezogenen Linien
    („thermoctl schaltet“, „Ventil regelt selbst“, „Nur Raumtemperatur melden“). Die Zone hat
    dafür die Ausgänge „Heizbefehl“, „Sollwert“ und „Raumtemperatur“. Die Karte zeichnet nur
    Linien, die die Regelung wirklich ausführt, und weist beim Zurückstufen darauf hin, dass der
    Sollwert am Gerät stehen bleibt.

## 0.17.0

- Zeigt jetzt auf `thermoctl:0.17.0`.
- **Beim Upgrade zu wissen:**
  - **Keine Datenbankmigration**, keine neuen Felder, keine neuen Optionen.
  - **Ein Gerät kann nur noch Aktor einer Zone sein** (eine Zone darf mehrere haben). Die Regel
    gilt für neue Zuordnungen; ein Ventil, das schon zwei Zonen dient, bleibt unverändert und
    lässt sich weiter bearbeiten und lösen.
  - Wer eine Seite ohne Anmeldung öffnet (zum Beispiel über ein Lesezeichen oder nach
    abgelaufener Sitzung), landet jetzt auf der Anmeldung und danach auf der gewünschten Seite.
  - Ein in der Karte oder auf der Zuordnungsseite gelöster Aktor bekommt keinen Ausschaltbefehl
    und behält seinen letzten Zustand (wie bisher).
- Neu in der Anwendung:
  - **Seite „Zuordnungskarte“** (`/devices/map`, Navigation „System“): Geräte und Zonen als
    frei verschiebbare Knoten; per Linie von Ausgang zu Eingang werden Temperatur,
    Fensterkontakt und Heizbefehl zugeordnet, mit Begründung bei Unpassendem. Linien lassen
    sich entfernen; ein Fühler oder Kontakt darf mehreren Zonen dienen.
  - **Anmeldung führt zur Zielseite zurück**, auch mit Passkey.

## 0.16.0

- Zeigt jetzt auf `thermoctl:0.16.0`.
- **Beim Upgrade zu wissen:**
  - Es läuft **eine Datenbankmigration**, beim Start von selbst (`d8e3a51c7f24`): Sie ersetzt
    „Ventil regelt selbst“ (Ja/Nein) je Thermostatventil durch eine Betriebsart. Bestehende
    Zuordnungen bleiben, was sie waren (Nein wird „thermoctl schaltet“, Ja wird „Ventil regelt
    selbst“). Vor dem Upgrade eine Sicherung der Datenbank anzulegen ist wie immer sinnvoll.
  - **Rückwärts verlustbehaftet:** Ein Downgrade macht „nur Istwert“ zu „Ventil regelt selbst“;
    thermoctl schreibt solchen Ventilen danach wieder einen Sollwert.
  - Keine neuen Felder, keine neuen Optionen; `mcp_mode` bleibt auf `off`.
- Neu in der Anwendung:
  - **Drei Betriebsarten je Thermostatventil** (Seite „Geräte“ der Zone): „thermoctl schaltet“
    (wie bisher), „Ventil regelt selbst“ (Soll- und Istwert, wie bisher) und neu **„nur
    Istwert“**: thermoctl schreibt dann ausschließlich die gemessene Raumtemperatur an das
    Ventil, nie einen Sollwert und kein Ein/Aus -- auch nicht bei offenem Fenster, als
    Frostschutz oder bei der Übergabe im Notbetrieb. Zeitplan, Übersteuerung und Boost wirken
    auf ein solches Ventil nicht. Jede Umstellung steht im Audit-Log; beim Gerätetausch gilt
    für die neue Zuordnung wieder „thermoctl schaltet“.
  - **Seite „Datenfluss“** (Analyse): ein Flussdiagramm je Zone, welcher Wert von welchem
    Gerät kommt und wohin er geschrieben würde. Ändert nichts an der Anlage; die Zeichnung
    wird ohne externe Anfragen im Browser erzeugt.

## 0.15.0

- Zeigt jetzt auf `thermoctl:0.15.0`.
- **Beim Upgrade zu wissen:**
  - Es läuft **eine Datenbankmigration**, beim Start von selbst: Sie legt zwei neue Tabellen
    an (`change_log`, `change_log_field`). Vor dem Upgrade eine Sicherung der Datenbank
    anzulegen ist wie immer sinnvoll.
  - Keine neuen Felder, keine neuen Optionen; `mcp_mode` bleibt auf `off`.
  - Die Protokollierung beginnt ab diesem Start; ältere Änderungen stehen nicht im
    Änderungsprotokoll.
- Neu in der Anwendung:
  - **MCP-Werkzeug `temperature_history`:** Temperaturverlauf einer Zone in Zeitfächern samt
    Zusammenfassung; das Schaltprotokoll der Zone gehört nur dazu, wenn das Token
    `audit.read` hat.
  - **Änderungsprotokoll mit Zurückrollen:** schreibende MCP-Werkzeuge protokollieren, wer
    (Nutzer und Token) was wann von wo nach wo geändert hat. Neue Werkzeuge `list_changes`
    und `revert_change`, dazu die Seite „Änderungsprotokoll“ unter Analyse mit Rücknahme nach
    Bestätigung. Ein Konflikt wird abgewiesen und lässt sich ausdrücklich erzwingen;
    `force_dry_run`, `cancel_override` und `cancel_vacation` sind nicht zurücknehmbar. Die
    Rücknahme verlangt die Rechte der Änderung, das Lesen `audit.read`. Einträge werden
    365 Tage aufbewahrt.
- Korrigiert: `set_control_parameters` schrieb die Token-Kennung nicht ins Audit-Log.

## 0.14.2

- Zeigt jetzt auf `thermoctl:0.14.2`.
- **Beim Upgrade zu wissen:** Nichts zu tun, keine Migration, keine neue Einstellung.
- Korrigiert: Die Zustimmungsseite der OAuth-Anmeldung wird als normaler Seitenwechsel
  abgeschickt, sodass die Weiterleitung zum Client (z. B. claude.ai) gelingt; vorher blieb die
  Zustimmung dort stecken. Bearer-Token waren nicht betroffen.

## 0.14.1

- Zeigt jetzt auf `thermoctl:0.14.1`. (Eine Add-on-Version 0.14.0 gab es nicht; dieser
  Abschnitt enthält alles, was seit 0.13.0 neu ist.)
- **Beim Upgrade zu wissen:**
  - Es laufen **zwei Datenbankmigrationen**, beim Start von selbst: Sie legen das neue Recht
    `control.disarm` an und vergeben es an alle Gruppen und Token mit anlagenweitem
    `control.arm`; außerdem entstehen die OAuth-Tabellen. Vor dem Upgrade eine Sicherung der
    Datenbank anzulegen ist wie immer sinnvoll. Ein Downgrade unter die zweite Migration
    löscht alle OAuth-Token.
  - **Verhaltenswechsel:** Das MCP-Werkzeug `force_dry_run` verlangt jetzt `control.disarm`
    statt `control.arm`.
  - **Neue Felder** `mcp_mode`, `mcp_path`, `mcp_port`, `public_url` und `mcp_public_url`
    für den MCP-Server über HTTP. Alle sind optional, `mcp_mode` steht auf `off`; ohne
    Zutun ändert sich nichts.
  - Neuer **optionaler Port 8001**, standardmäßig nicht veröffentlicht. Er tut nur etwas
    bei `mcp_mode` `port`, und der Container-Port muss zu `mcp_port` passen. Ingress reicht
    für externe MCP-Clients nicht; siehe „MCP-Server über HTTP“ in der DOCS.md.
- Neu in der Anwendung:
  - **MCP über HTTP** in zwei Betriebsarten (`path` unter der Weboberfläche oder `port` auf
    eigenem Port); das stdio-Verfahren bleibt unverändert.
  - **Anmeldung per Bearer-Token oder per OAuth** mit Zustimmungsseite; Zugriffs-Token gelten
    1 Stunde, Refresh-Token 30 Tage. OAuth-Token gelten nur am MCP-Endpunkt.
  - **Rechte-Vorauswahl „Read-only“ und „Read-write“** im Token-Formular und auf der
    Zustimmungsseite; neues Recht `control.disarm` (zurück in den Trockenlauf).
  - Die **Tokenliste zeigt Quelle und Client**; OAuth-Token lassen sich dort widerrufen.
  - Ablehnungsgründe stehen im Werkzeug-Ergebnis, Aufrufe und OAuth-Vorgänge im Log.
  - Schutz der offenen Endpunkte: begrenzte Registrierung (20 je Stunde und Quelladresse),
    tägliches Aufräumen, nicht einbettbare Zustimmungsseite.

## 0.13.0

- Zeigt jetzt auf `thermoctl:0.13.0`.
- Beim Upgrade nichts zu tun: keine Migration, keine neue Einstellung, keine neuen Optionen.
- Neu in der Anwendung:
  - **Werte am Mauszeiger** im Temperaturverlauf einer Zone (Maus, Touch, Pfeiltasten): Uhrzeit,
    Messwert, Sollwert vor der Sonnenabsenkung, wirksamer Sollwert, Sonnenabsenkung und
    Heizanforderung an dieser Stelle. In Lücken steht „keine Daten“, nichts wird interpoliert.
  - **Verläufe aller Zonen** (Analyse → Zonenverläufe, auch „Alle Verläufe“ auf der Zonenliste):
    ein Diagramm je Zone auf einer Seite. Man sieht nur Zonen, die man verwalten darf.
  - **Verlauf in der Wohnungssicht:** Bewohner sehen den Temperaturverlauf ihrer **eigenen**
    Räume in Alltagssprache. Ist die Anlage noch nicht scharf gestellt, steht dort derselbe
    Hinweis wie bei der Heizzeit.
- Korrigiert: Die Beschriftung „Zeitplan-Soll“ im Verlauf und im Schaltprotokoll heißt jetzt
  „Sollwert vor Sonnenabsenkung“ bzw. „Sollwert vor Absenkung“, weil der Wert auch einer
  Übersteuerung, dem Urlaub und der Betriebsart Aus folgt. Die Protokolltexte entstehen beim
  Lesen und gelten deshalb auch für ältere Einträge.

## 0.12.0

- Zeigt jetzt auf `thermoctl:0.12.0`.
- **Beim Upgrade zu wissen:** Es läuft **eine Datenbankmigration** (zwei neue Spalten an der
  Tabelle der Schattenentscheidungen und ein Index). Sie läuft beim Start von selbst und
  braucht auf großen Beständen (einige hunderttausend Zeilen) einige Sekunden. Vor dem Upgrade
  eine Sicherung der Datenbank anzulegen ist wie immer sinnvoll. Ein Downgrade auf 0.11.1 ist
  über die Migration zurück möglich; die beiden neuen Spalten gehen dabei verloren.
- Neu in der Anwendung:
  - Die **Sonnenabsenkung** steht jetzt als Eintrag im Schaltprotokoll (Beginn, Änderung,
    Ende). An der Regelung selbst ändert sich nichts. Absenkungen vor dem Upgrade erscheinen
    dort nicht.
  - **Temperaturverlauf je Zone** im Reiter Zonendaten (24 Stunden, 3 oder 7 Tage, mit
    Vollbild): Ist-Temperatur, Zeitplan-Soll, wirksamer Soll, Sonnenabsenkung und
    Heizanforderung.
  - **Glossar** unter `/glossar` mit 54 Fachbegriffen und kleinen Hilfe-Symbolen an
    erklärungsbedürftigen Stellen.
  - Korrigierte Hinweise zum Notbetrieb und zum Scharfschalten (der zweite Riegel gilt für
    MQTT und Meross).
- Keine neuen Optionen, keine geänderten Vorgaben.

## 0.11.1

- Zeigt jetzt auf `thermoctl:0.11.1`.
- **Wichtig, wenn du unter 0.11.0 Ausgleichswerte für Thermostate gesetzt hast:** Das
  Formular unter Zonen → Regelparameter zeigte sie nicht an, und ein Speichern der Seite
  (Berechtigung `device.manage`) löschte sie still. Das ist behoben: Der gespeicherte Wert
  steht im Feld, ein Speichern ohne Änderung lässt ihn stehen. **Wer die Seite unter 0.11.0
  gespeichert hat, muss die Ausgleichswerte einmal neu eintragen.** Ein leeres Feld entfernt
  den Wert weiterhin (die Zone rechnet dann wie mit 0 K), das steht jetzt als Hinweis am Feld.
- Der Notbetriebs-Hinweis nennt bei Zonen mit Thermostat und Fußbodenkreis beide
  Verhaltensweisen („Thermostat regelt selbst; Fußboden taktet 10/20 min").
- Entscheidungsgründe lesen sich einheitlich (Dezimalkomma, Leerzeichen vor der Einheit); bei
  der PI-Regelung heißt es „Abweichung" statt „Fehler", der Tastgrad steht gerundet in
  Prozent. Nur Text, die Regelung ist unverändert.
- Schaltprotokoll: Lange Ergebnis- und Begründungstexte laufen bei breiten Bildschirmen nicht
  mehr über ihre Spalte hinaus.
- Beim Upgrade nichts zu tun: keine Migration, keine neue Einstellung, keine neuen Optionen.

## 0.11.0

- Zeigt jetzt auf `thermoctl:0.11.0`.

### ⚠ Verhaltensänderung beim Upgrade

**Der Notbetrieb bei Sensorausfall wird für alle bestehenden Zonen automatisch
aktiviert; neu angelegte Zonen starten ebenfalls damit.** Bis 0.10.1 tat `thermoctl`
bei einem Sensorausfall nichts Eigenes, jetzt greift es ein:

- Fällt in einer Zone der Temperatursensor aus — und gibt es keine brauchbare
  Ersatzquelle über die Thermostat-Thermometer der Zone —, **takten Fußbodenkreise**
  (Vorgabe 10 Minuten an, 20 Minuten aus; nach der Außentemperatur-Kennlinie, sobald
  ein Außenwert vorliegt).
- **Heizkörper-Thermostate werden einmal** auf `manual` und den Notsollwert
  (Vorgabe 20 °C) gestellt und danach nicht mehr angesprochen. Sie regeln dann selbst.
- **Bei Rückkehr** des Sensors wird der vorherige `operating_mode` des Thermostats
  einmal zurückgeschrieben.
- **Meldung** bei Beginn und bei Entwarnung (Schalter `notify_sensor_faults`).

**Wer das für eine Zone nicht will:** unter „Parameter" der Zone
(Zonen → Regelparameter) „Notbetrieb für diese Zone aktivieren" ausschalten.

**Ein Downgrade** (Alembic `downgrade` unter `d4a81c6e5b29`) setzt den Notbetrieb für
**alle** Zonen auf aus; wer ihn vorher von Hand für einzelne Zonen eingeschaltet hatte,
muss ihn nach erneutem Upgrade selbst wieder setzen.

### Neu in der Anwendung

- Ersatzquelle mit Echo-Regel: Bei Ausfall des Raumfühlers gilt die kälteste
  Thermostat-Messung der Zone (Ausgleichswert je Thermostat einstellbar). Ein Messwert
  zählt erst 30 Minuten nach dem letzten Sendeversuch an das Thermostat.
- Betriebsseite mit Vergleich Ersatzquelle ↔ Wandfühler und vorgeschlagenem
  Ausgleichswert; Konfiguration über Oberfläche, REST und MCP.
- Eine Störungsmeldung und eine Entwarnung je Episode; nach einem Neustart zwischen
  Markierung und Versand wird einmal wiederholt.

### Korrekturen

- Downgrade-Migrationen vertragen vorhandene Betriebsdaten.
- Das Notbetriebs-Formular speichert ganz oder gar nicht; unvollständige
  Kennlinienzeilen werden abgewiesen.
- Beim Eintritt in den Notbetrieb und bei der Rückkehr zählt die reale
  Mindest-Ein-/Aus-Dauer des Relais.

Migrationen laufen beim Start automatisch (Kopf `e5b92d7f3a18`).

## 0.10.1

- Zeigt jetzt auf `thermoctl:0.10.1`.
- **Zonen → Regelparameter hat nur noch einen Speichern-Knopf.** Der Schalter
  „Fenster aus Temperatursturz erkennen“ stand bisher in einem eigenen Formular;
  wer ihn umlegte und den großen Knopf drückte, verlor die Änderung.
- Die Minus-/Plus-Knöpfe am Sollwert (Übersicht, Wohnungssicht, Kiosk) sitzen jetzt
  unabhängig von der Schrift des Endgeräts mittig; der Knopf auf der Übersicht ist
  auf 44 px Tippfläche gewachsen.
- **PI-Regelung (Beta), nur relevant für Zonen mit eingeschaltetem PI:**
  - Ein veralteter Raumfühler wurde übersehen, solange gleichzeitig die
    Mindestschaltdauer der Hysterese griff — PI regelte dann mit dem alten Messwert
    weiter. Jetzt fällt die Zone in diesem Fall wie jede andere auf die
    Sicherheitsregel zurück.
  - Eine Phase, die unter Hysterese begonnen hat, hält deren Mindestdauer auch dann,
    wenn PI währenddessen übernimmt (etwa nach Sensorrückkehr, Fenster zu, Ende des
    Aus-Modus).
  - Der Entscheidungsgrund nannte die Hysterese-Mindestdauer, obwohl PI schaltete.
- Beim Upgrade nichts zu tun: keine Migration, keine neue Einstellung, keine neuen
  Optionen.

## 0.10.0

- Zeigt jetzt auf `thermoctl:0.10.0`.
- **Neu: eine zweite, kompakte Kiosk-Ansicht für kleine Wandtabletts
  (480×480, z. B. Sonoff NSPanel Pro Gen2).** Neben der bisherigen,
  scrollenden Tafel-Darstellung gibt es jetzt ein festes 2-Spalten-Raster mit
  allen Zonen auf einen Blick und einen flächendeckenden Detailbereich je
  Zone. Umschaltbar über `?ansicht=panel`/`?ansicht=tafel`/`?ansicht=auto`
  (Vorgabe: automatisch nach Bildschirmbreite), gemerkt in einem eigenen
  Cookie (`thermoctl_kiosk_ansicht`) -- ohne Einfluss auf Token, Rechte oder
  Sitzung.
- Ein zweiter, schneller Tipp auf "Sollwert anheben" am Kiosk-Wandtablett
  konnte bisher wirkungslos verschwinden. Der Knopf sperrt sich jetzt
  sichtbar für die Dauer der eigenen Anfrage.
- Auf „Bediengeräte" gingen gespeicherte Kanaleinstellungen (Kanalart,
  Quellgerät, Zone, fester Text/feste Zahl) beim nächsten Laden verloren
  oder zeigten einen falschen Wert an -- behoben. Eine feste Zahl mit
  mehreren Nachkommastellen wird jetzt ungerundet angezeigt.
- `/tokens` und `/kiosk-tokens` stürzten mit Serverfehler ab, wenn die
  Gültigkeitsdauer keine Zahl war -- zeigen jetzt eine Fehlermeldung im
  Formular.
- Die mobile Navigation der Anlagensicht öffnete außerhalb des Sichtbereichs,
  wenn die Seite zuvor gescrollt war. Der Kopfzeilen-Knopf „Navigation" ist
  entfernt; „Mehr" ist jetzt der einzige mobile Zugang und öffnet die
  Seitenleiste als feste Schublade über dem Inhalt, unabhängig von der
  Scrollposition.
- Mehrere behobene Zeilenumbrüche mitten im Wort und zu enge Spalten in
  Tabellen (Schaltprotokoll, Benutzer, Geräte, Zonen, Schnittstellen,
  Einstellungen, Gruppen, Tokens, Kiosk-Tokens, Audit-Protokoll,
  Bediengeräte, Geräte-Zuordnung) bei 1280 px und 390 px.
- Zwei Knöpfe am Kiosk-Wandtablett ("Nächste Schaltung vorziehen",
  "Übersteuerung aufheben") kamen auf 42 statt 44 px Mindestgröße für ein
  Tippziel -- betraf jeden Knopf im Programm, nicht nur diese zwei.
- Die README und zwei neue Anleitungen (`docs/bedienung.md` für den
  Betreiber, `docs/wohnung.md` zum Weitergeben an Bewohner) zeigen jetzt
  Bildschirmfotos der Oberfläche.
- Beim Upgrade nichts zu tun: keine neue Migration, keine neue Einstellung,
  keine Änderung an Rechten oder Gruppen. An der Verpackung selbst ändert
  sich nichts: keine neuen Optionen. Neu ist ein Cookie
  (`thermoctl_kiosk_ansicht`), das ohne Zutun beim ersten Wechsel der
  Kiosk-Ansicht entsteht.

## 0.9.5

- Zeigt jetzt auf `thermoctl:0.9.5`. An der Anwendung ändert sich gegenüber 0.9.4
  nichts — die neue Nummer gibt es nur, weil Home Assistant eine geänderte
  `config.yaml` erst mit einer neuen Version übernimmt.
- **Der Eintrag in der Seitenleiste ist jetzt für alle Home-Assistant-Nutzer
  sichtbar, nicht nur für Administratoren** (`panel_admin: false`). Bisher galt die
  Vorgabe des Supervisors, und wer in Home Assistant kein Administrator war, sah
  thermoctl gar nicht. Wer was darf, entscheidet weiterhin allein thermoctls eigene
  Anmeldung — Home Assistant zeigt nur den Weg dorthin. Wer den Eintrag bewusst nur
  Administratoren zeigen will, kann das in Home Assistant nicht je Nutzer
  einstellen; das Add-on müsste dann `panel_admin: true` tragen.
- Beim Upgrade sonst nichts zu tun: keine neue Migration, keine neue Einstellung, keine
  Änderung an Rechten oder Gruppen. Keine neuen Optionen.

## 0.9.4

- Zeigt jetzt auf `thermoctl:0.9.4`. **Wer Meross-Steckdosen schaltet, sollte
  aktualisieren.**
- Behoben: thermoctl sperrte sich selbst aus der Meross-Cloud aus und kam ohne Zutun
  nicht wieder heraus. Ein gescheiterter Schaltbefehl verwarf die Sitzung, der nächste
  Regelzyklus meldete sich neu an, die Cloud lehnte wegen zu häufiger Anmeldungen ab —
  und von vorn, alle 32 Sekunden. Jetzt wartet eine abgelehnte Anmeldung, verdoppelnd
  von einer Minute bis höchstens dreißig.
- Geräteabgleich und Schaltweg teilen sich jetzt eine Sitzung: von rund 28 auf rund 4
  Anmeldungen am Tag.
- Der Grund einer abgelehnten Anmeldung steht jetzt im Schaltprotokoll, nicht nur im
  Add-on-Protokoll. Er trägt nur, was die Cloud selbst gemeldet hat — nie Konto oder
  Passwort.
- Behoben: im Schaltprotokoll brachen Wörter mitten durch.
- **Steckt die Anlage gerade in der Sperre, löst sich das nach dem Update von selbst.**
  Die Wartezeit lässt die Sperre ablaufen, statt sie weiter zu erneuern.
- Beim Upgrade sonst nichts zu tun: keine neue Migration, keine neue Einstellung, keine
  Änderung an Rechten oder Gruppen. An der Verpackung ändert sich nichts: keine neuen
  Optionen.

## 0.9.3

- Zeigt jetzt auf `thermoctl:0.9.3`. Nachtrag zu 0.9.2: dieselbe Ursache, die zweite
  Stelle. **Wer die Betriebsseite benutzt, sollte aktualisieren.**
- Behoben: Die Betriebsseite las noch immer die gesamte Entscheidungshistorie aller
  Räume, die die Übersicht in 0.9.2 schon losgeworden war. Gemessen an zehn Räumen mit
  dreißig Tagen Historie: 5,1 Sekunden für diese eine Abfrage, jetzt 0,14 Sekunden.
  Die Abfrage steht jetzt nur noch an einer Stelle, damit sich das nicht ein drittes
  Mal wiederholt.
- Die Regelung selbst ist unberührt: schneller abgefragt, nicht anders entschieden.
- Beim Upgrade ist nichts zu tun: keine neue Migration, keine neue Einstellung, keine
  Änderung an Rechten oder Gruppen.
- An der Verpackung selbst ändert sich nichts: keine neuen Optionen.

## 0.9.2

- Zeigt jetzt auf `thermoctl:0.9.2`. Nachtrag zu 0.9.1: dieselbe Beschwerde über die
  träge Oberfläche, aber die zweite und größere Hälfte der Ursache. **Wer die Anlage
  länger als ein paar Wochen betreibt, sollte aktualisieren** — der Fehler wurde mit
  jedem Betriebstag schlimmer.
- Behoben: Die Übersicht las bei jedem Aufruf die gesamte Entscheidungshistorie aller
  Räume, nur um je Raum den neuesten Eintrag zu behalten. Die Aufbewahrung steht
  vorgabemäßig auf 365 Tage, und die Regelung schreibt je Raum und Zyklus einen
  Eintrag — nach Monaten Betrieb sind das Hunderttausende. Gemessen an zehn Räumen mit
  dreißig Tagen Historie: 5,1 Sekunden vorher, 0,14 Sekunden nachher.
- Die Regelung selbst ist unberührt: schneller abgefragt, nicht anders entschieden.
- Beim Upgrade ist nichts zu tun: keine neue Migration, keine neue Einstellung, keine
  Änderung an Rechten oder Gruppen.
- An der Verpackung selbst ändert sich nichts: keine neuen Optionen.

## 0.9.1

- Zeigt jetzt auf `thermoctl:0.9.1`. Reine Fehlerbehebung, am selben Tag wie 0.9.0.
  **Wer 0.9.0 einsetzt oder im Browser offen hatte, sollte aktualisieren:** veraltetes
  CSS aus dem Browser-Zwischenspeicher traf genau diese Fassung, weil `StaticFiles`
  bislang ohne `Cache-Control` auslieferte und Browser heuristisch cachten.
- Behoben: veraltetes CSS nach einem Update (jede Asset-URL trägt jetzt eine aus
  Versionsnummer und Dateiinhalt gebildete Kennung, `/static` liefert dazu passende
  Cache-Vorgaben, und ein Tab mit noch offener Seite erzwingt bei veralteter Kennung
  eine echte Navigation statt eines Teil-Updates); zähes Laden der Oberfläche
  (Seitenskripte laden nur noch, wenn die jeweilige Seite sie wirklich braucht);
  404-Fehler auf fehlende Source-Maps der mitgelieferten Bibliotheken; eine
  Geräteliste, die wie Zonenkacheln vom Dashboard aussah, dazu eine Seitenleiste und
  eine Kopfleiste, die nicht sauber mitwuchsen.
- Beim Upgrade ist nichts zu tun: keine neue Migration, keine neue Einstellung, keine
  Änderung an Rechten oder Gruppen. Der erste Aufruf nach dem Update lädt die
  Oberfläche einmal vollständig neu, weil sich mit der Versionsnummer auch die
  Kennung aller Asset-URLs ändert — das ist gewollt und genau die Behebung.
- An der Verpackung selbst ändert sich nichts: keine neuen Optionen.

## 0.9.0

- Zeigt jetzt auf `thermoctl:0.9.0`.
- Neu darin: zwei getrennte Weboberflächen für Anlage und Wohnung, gewählt über das
  UI-Profil der Gruppe, mit Zuhause, Zeitplan und Heizzeit in der Wohnungssicht.
- Zur nächsten Schaltzeit springen zieht die nächste Zeitplanphase vor, ohne den
  Wochenplan zu ändern.
- Abwesenheit senkt die eigenen Räume für einen gewählten Zeitraum ab.
- Problemmeldungen nutzen den bereits vorhandenen Störungs-Webhook.
- Ein persönlicher Bereich bündelt Passwort, Passkeys und Sitzungen für beide
  Oberflächen.
- **Beim Upgrade wird keine bestehende Gruppe umklassifiziert:** Jede behält die
  Anlagenoberfläche, auch eine, die „Mieter“ heißt, denn ein Gruppenname bestimmt
  weder Oberfläche noch Rechte. Wer eine Mietergruppe will, setzt das UI-Profil
  ausdrücklich in der Gruppenverwaltung von thermoctl. Auch das neue Recht
  `report.create` bekommt keine bestehende Gruppe automatisch, weil eine Meldung
  nach außen nicht allein aus einem Leserecht folgen darf.
- An der Verpackung selbst hat sich nichts geändert: keine neuen Optionen. Die neuen
  Einstellungen werden in der Weboberfläche gepflegt, nicht in der Add-on-Konfiguration.

## 0.8.2

- Zeigt jetzt auf `thermoctl:0.8.2`. Fehlerbehebung: In 0.8.1 blieb der beim Start
  gesetzte Riegel dauerhaft zu, die Anlage schaltete deshalb nichts und die Oberfläche
  meldete unverändert „Scharf, Neustart fehlt". **Wer 0.8.1 einsetzt, sollte
  aktualisieren.**
- An der Verpackung selbst hat sich nichts geändert: keine neuen Optionen.

## 0.8.1

- Zeigt jetzt auf `thermoctl:0.8.1`. Neu darin: Urlaubsbetrieb, Frostschutz schlägt ein
  offenes Fenster, Zonen an EIN/AUS-Ventilen schalten beim Lüften nicht mehr ab,
  Außentemperatur als wählbare Gerätequelle mit Alarm für ein vergessenes Fenster, und
  eine Fenstererkennung über den Temperatursturz (Vorgabe aus).
- An der Verpackung selbst hat sich nichts geändert: keine neuen Optionen. Die neuen
  Einstellungen werden in der Weboberfläche gepflegt, nicht in der Add-on-Konfiguration.

## 0.6.2

Die erste Fassung, die als Add-on wirklich läuft. Zuvor las das Abbild die
Konfiguration des Add-ons gar nicht, und der Ingress-Pfad blieb leer.

- Alle Optionen sind jetzt flache Felder statt verschachtelter Gruppen — daran war
  das Speichern der Konfiguration mehrfach gescheitert.
- Neues Feld **`env`**: der Inhalt einer `.env`, eine Zuweisung je Zeile. Damit lässt
  sich jede Einstellung setzen, auch eine ohne eigenes Formularfeld.
- MQTT-**Client-ID** und **CA-Zertifikat** sind einstellbar — nötig an einem Broker,
  dessen Rechteregeln an der Client-ID hängen.
- Das Abbild gibt es jetzt für `amd64` **und** `arm64`, läuft also auch auf einem
  Raspberry Pi.

## 0.6.3

- **Störungsmeldungen lassen sich einzeln abschalten** — Sensorstörung, Brücke oder
  Broker weg, und neu: Schaltbefehl gescheitert. Alle drei sind ab Werk an.
- **Ein Testknopf für den Webhook** in den Einstellungen: Er schickt eine echte, als
  Test gekennzeichnete Meldung und zeigt sofort, was zurückkam. Daneben steht, wann
  zuletzt zugestellt wurde und ob es ankam.
- Das Kiosk-Dashboard nennt jetzt ebenfalls den Quelltext (AGPL-3.0).

## 0.6.4

- **Behoben: Das Add-on startete nicht.** Es kam an die eigene Konfiguration nicht
  heran — der Supervisor legt sie als `root` ab, das Abbild lief als unprivilegierter
  Benutzer. Der Dienst selbst läuft weiterhin unprivilegiert.

## 0.7.0

- **Eine per Boost ausgelöste Übersteuerung lässt sich jetzt aufheben.** Das Kiosk
  hat dafür einen eigenen Knopf, sichtbar solange eine läuft, und Home Assistant
  bekommt einen Knopf samt Anzeige, ob überhaupt eine Übersteuerung aktiv ist.
  **Bereits ausgestellte Kiosk-Token zeigen den Knopf nicht** — sie brauchen dafür
  eine erneute Ausstellung.
- **Störungsmeldungen sind einzeln abschaltbar** und lassen sich mit einem Testknopf
  prüfen, ohne auf einen echten Sensorausfall zu warten.
- **Eine dezente Ladeanzeige** zeigt an, dass eine Anfrage unterwegs ist — spürbar
  hinter dem Ingress-Proxy, der jede Anfrage einen Umweg nehmen lässt.
- Das Kiosk nennt den Quelltext (AGPL-3.0), wie es Paragraf 13 verlangt.

## 0.7.1

- **Ein eigener Reverse Proxy kann jetzt direkt auf thermoctl zeigen**, zusätzlich zum
  Zugang über die Home-Assistant-Seitenleiste. Dafür ist der Container-Port `8000`
  freigegeben; unter *Konfiguration → Netzwerk* lässt er sich ändern oder leersetzen,
  dann bleibt es beim Ingress.
  **Dieser Weg geht an der Anmeldung von Home Assistant vorbei.** Die eigene Anmeldung
  von thermoctl gilt weiterhin, die Verbindung ist aber unverschlüsseltes HTTP, solange
  kein Proxy davor TLS beendet.
- **Passkeys** hängen an einem einzigen Hostnamen: Ist thermoctl über zwei verschiedene
  Namen erreichbar, funktionieren sie nur unter dem konfigurierten. Die Anmeldung mit
  Passwort geht unter beiden.
- Behoben: Die Testmeldung an den Webhook schrieb „Keine Stoerung liegt vor".

## 0.7.2

- **Passkeys und der MCP-Token haben jetzt eigene Felder.** Bisher waren sie nur über
  das freie `env`-Feld erreichbar.
- **Wichtig zu Passkeys hinter der Seitenleiste:** Als *Relying-Party-Id* gehört der
  Hostname hinein, unter dem **Home Assistant** erreichbar ist — nicht der von
  thermoctl. Der Browser sieht die Adresse von Home Assistant, und nur gegen die prüft
  WebAuthn. Ist Home Assistant ausschliesslich über eine blosse IP-Adresse erreichbar,
  können Passkeys dort nicht funktionieren; die Anmeldung mit Passwort bleibt.
- Der MCP-Token ist ein gewöhnliches API-Token. Ihn einzutragen startet **keinen**
  MCP-Server — der läuft als eigener Einstiegspunkt, nicht in diesem Add-on.

## 0.7.3

- **Die Schnittstellen-Seite liefert die Homebridge-Konfiguration je Zone**, fertig zum
  Kopieren — mit den echten Topics und dem konfigurierten MQTT-Präfix. Zugangsdaten
  stehen nie darin: Homebridge braucht einen eigenen Broker-Zugang mit engen Rechten.

## 0.7.4

- **Behoben: Homebridge nahm die Betriebsart nicht an.** Ein Wechsel von Aus auf Auto
  bewirkte nichts, und ein fehlender Messwert kam als 0 °C an. Beides lag an der
  Konfiguration, die thermoctl ausgibt — **wer sie schon eingerichtet hat, holt sich den
  Block auf der Schnittstellen-Seite neu und ersetzt den alten.**
- An thermoctls eigenen Topics ändert sich nichts; Home Assistant ist nicht betroffen.
