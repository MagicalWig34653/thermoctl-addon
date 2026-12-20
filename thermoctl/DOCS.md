# thermoctl

Sensorbasierte Raumregelung mit Zeitplänen, konfigurierbar über eine eigene
Weboberfläche — dazu ansprechbar über REST-API und MCP-Server. Der Quelltext steht
unter der [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) und liegt vollständig
unter <https://github.com/MagicalWig34653/thermoctl>.

## So sieht es aus

Eine gemeinsame Oberfläche für Bewohner und Verwaltung: Welche Bereiche und Aktionen
sichtbar sind, folgt den Rechten der Person. Die Übersicht am Rechner, mit Navigation links —

![Übersicht der neuen Oberfläche am Rechner mit Navigation links, Statuskarten, Kennzahlen und Anlagenstatus](https://raw.githubusercontent.com/MagicalWig34653/thermoctl/main/docs/bilder/anlage-startseite.png)

— und dieselbe Übersicht auf dem Telefon:

![Übersicht auf dem Handy mit Hinweis zum Notbetrieb und Kennzahlen zu Räumen, Heizanforderung und Auffälligkeiten](https://raw.githubusercontent.com/MagicalWig34653/thermoctl/main/docs/bilder/wohnung-startseite-mobil.png)

Dazu eine Kioskansicht für ein Wandtablet, hinter einem eigenen, widerrufbaren Token:

![Kioskansicht mit Raumkacheln, je mit Ist-Temperatur, Sollwert und Plus-/Minus-Tasten sowie Umschaltern für Ansicht](https://raw.githubusercontent.com/MagicalWig34653/thermoctl/main/docs/bilder/kiosk-dashboard.png)

Für kleine Wandtablets (480×480, z. B. Sonoff NSPanel Pro Gen2) gibt es zusätzlich eine
kompakte Panel-Ansicht: alle Zonen als Raster, ein Antippen öffnet die Zone im Detail.
Umschaltbar über `?ansicht=panel`, `?ansicht=tafel` oder `?ansicht=auto` (Vorgabe).

Eine ausführliche Bedienungsanleitung mit weiteren Bildern steht
in [`docs/bedienung.md`](https://github.com/MagicalWig34653/thermoctl/blob/main/docs/bedienung.md)
des Hauptrepositories.

## Wichtig, bevor Sie anfangen

**thermoctl steuert eine echte Heizung.** Es ist keine Simulation und kein Spielzeug —
Fehler in der Konfiguration können dazu führen, dass Räume nicht beheizt werden oder
Ventile falsch schalten. Lesen Sie diese Seite vollständig, bevor Sie das Add-on
scharf schalten.

**Trockenlauf ist die Vorgabe.** Nach der Installation entscheidet thermoctl zunächst,
ohne tatsächlich zu schalten — es protokolliert nur, was es täte. Das gibt Ihnen
Gelegenheit, die Regelentscheidungen gegen Ihr bisheriges System zu vergleichen, bevor
irgendetwas an einem echten Ventil oder einer echten Steckdose passiert. **Das
Scharfschalten braucht einen Neustart des Add-ons**, nachdem Sie die entsprechende
Einstellung in der Weboberfläche geändert haben — es genügt nicht, den Schalter in der
Oberfläche umzulegen und weiterzumachen.

**thermoctl hat eine eigene Anmeldung, unabhängig von Ihrer Home-Assistant-Anmeldung.**
Auch mit eingeschaltetem Ingress ersetzt Ingress diese Anmeldung nicht — Sie melden
sich also zweimal an: einmal bei Home Assistant, um über die Seitenleiste ins Add-on zu
gelangen, und ein zweites Mal bei thermoctl selbst, mit einem eigenen Benutzerkonto.
Das erste Konto legen Sie beim ersten Öffnen der Oberfläche an. Der Eintrag in der
Seitenleiste erscheint seit 0.9.5 jedem Home-Assistant-Nutzer, nicht nur
Administratoren — ohne thermoctl-Konto kommt aber niemand über die Anmeldeseite hinaus.

![Anmeldeseite von thermoctl mit den Feldern Benutzername und Passwort und der Schaltfläche Anmelden](https://raw.githubusercontent.com/MagicalWig34653/thermoctl/main/docs/bilder/oeffentlich-anmeldung.png)

Es gibt eine gemeinsame Oberfläche; Bereiche und Aktionen folgen allein den Rechten der
Person. Das Gruppenfeld „UI-Profil“ (Anlage oder Wohnung) gibt es weiterhin, es steuert aber
seit 0.21.0 nur noch die Darstellung (Wortwahl, Wohnungsstart) und sperrt nichts: Ein Konto mit
Wohnungsprofil sieht Geräte, Betrieb, Berichte und Verwaltung, sobald es das passende Recht
hat. Wer das nicht will, entzieht das Recht. Beim Upgrade behalten alle bestehenden Gruppen das
Anlagenprofil, auch eine Gruppe namens „Mieter“. Für eine Mietergruppe setzen Sie das
UI-Profil in der Gruppenverwaltung von thermoctl ausdrücklich auf Wohnung. Das Recht
`report.create` für Problemmeldungen müssen Sie ebenfalls ausdrücklich vergeben — keine
bestehende Gruppe erhält es beim Upgrade automatisch.

## Installation

1. Fügen Sie dieses Repository unter *Einstellungen → Add-ons → Add-on-Store → ⋮ →
   Repositories* hinzu.
2. Installieren Sie das Add-on **thermoctl** aus der Liste.
3. Öffnen Sie den Reiter *Konfiguration* und tragen Sie mindestens einen
   Sicherheitsschlüssel (`secret_key`, mindestens 32 Zeichen — erzeugen lässt sich
   einer z. B. mit `python3 -c "import secrets; print(secrets.token_urlsafe(48))"` in
   einem beliebigen Terminal) ein.
4. Starten Sie das Add-on und öffnen Sie es über die Seitenleiste. Legen Sie beim
   ersten Aufruf das erste thermoctl-Benutzerkonto an.
5. Richten Sie Räume, Geräte und Zeitpläne in der thermoctl-Oberfläche ein, während das
   Add-on noch im Trockenlauf arbeitet.
6. Vergleichen Sie die protokollierten Regelentscheidungen mit Ihrem bisherigen System.
   Erst wenn Sie zufrieden sind: Trockenlauf in der Konfiguration abschalten und das
   Add-on **neu starten** — erst der Neustart schaltet scharf.

## Netzwerk ab 0.27.0

Das Add-on verwendet das Host-Netz für mDNS und IPv6, **auch bei ausgeschalteter
Matter-Bridge**. Ingress über die Home-Assistant-Seitenleiste bleibt verfügbar.
Mit den Vorgaben ist Port **8000** auf allen IPv4-Adressen des Home-Assistant-Hosts
erreichbar. Im MCP-Portmodus gilt das auch für `mcp_port` (Vorgabe 8001). Die
bisherige Einstellung unter *Konfiguration → Netzwerk* zum Ändern oder Abschalten
der Portfreigabe entfällt. **Ist Port 8000 bereits belegt, startet das Add-on
nicht erfolgreich und thermoctl regelt die Heizung nicht.** Prüfen Sie den Port
vor dem Upgrade.

Ein eigener Reverse Proxy muss die Adresse des Home-Assistant-Hosts als Ziel
nutzen. Der bisherige interne Name des thermoctl-Add-ons ist dafür ungeeignet.
Die direkte Verbindung zum Add-on verwendet unverschlüsseltes HTTP. Die Anmeldung
von thermoctl bleibt Pflicht. Die Sicherheitsbewertung in Home Assistant sinkt
durch das Host-Netz. [Sicherheitsbewertung von Home Assistant](https://contributors.home-assistant.io/apps/reference/security-rating/)

## Konfiguration

### Datenbank

Vorgabe ist SQLite in einer Datei unter `/data` — dem Datenverzeichnis des Add-ons, das
Neustarts und Updates übersteht. Für die meisten Haushalte reicht das vollständig.

Wer ohnehin einen MariaDB-Server betreibt (z. B. ein eigenes MariaDB-Add-on oder einen
externen Server), kann `database_type` auf `mariadb` stellen und Host, Port, Benutzer,
Passwort und Datenbankname eintragen. Die Datenbank muss vorher existieren.

### MQTT (Zigbee2MQTT)

Optional, und standardmäßig abgeschaltet. Sobald `mqtt_enabled` an ist, nimmt thermoctl
über den angegebenen Broker nicht nur Sensordaten entgegen, sondern auch Befehle für
alle Zonen — tragen Sie deshalb einen eigenen Broker-Zugang mit eng begrenzten Rechten
für thermoctl ein, nicht Ihren allgemeinen Home-Assistant-Zugang.

Dieses Add-on übernimmt die Zugangsdaten eines im selben Home Assistant laufenden
MQTT-Broker-Add-ons derzeit **nicht automatisch** — tragen Sie Host, Port, Benutzername
und Passwort selbst ein, auch wenn Sie bereits ein MQTT-Add-on installiert haben.
Für das offizielle Mosquitto-Add-on bleibt `core-mosquitto` als Brokername nutzbar.

### Matter-Bridge (experimentell)

1. Schalten Sie `mqtt_enabled` ein, tragen Sie die Broker-Daten ein und legen Sie
   mindestens eine Zone in thermoctl an.
2. Aktivieren Sie `matter_bridge` (Vorgabe aus) und starten Sie das Add-on neu.
3. Öffnen Sie in thermoctl **System & Betrieb → Verbindungen**. Dort stehen der
   **QR-Code** und der **Kopplungscode** samt Anleitung (ab 0.28.0; nur für Konten,
   die Einstellungen verwalten dürfen). Scannen Sie den Code in Apple Home und wählen
   Sie bei der Zertifizierungswarnung **„Trotzdem hinzufügen“**. Beim ersten Start
   steht der Code zusätzlich genau einmal im Add-on-Protokoll.
4. Für ein weiteres System (etwa Home Assistant oder Google Home) wählen Sie auf
   derselben Seite **„Weiteres System koppeln“**: Das öffnet für 15 Minuten ein
   Kopplungsfenster mit eigenem Code. Dort lassen sich gekoppelte Systeme auch einzeln
   entfernen oder alle zurücksetzen.

Die Bridge stellt standardmäßig alle Zonen als Thermostate bereit, dazu ab 0.29.0 die
Außentemperatur und für Räume mit Temperatursturz-Erkennung ohne echten Kontakt einen
virtuellen Fensterkontakt. Unter **System & Betrieb → Verbindungen → Matter** wählen Sie
für alle Räume und je Raum, welche Funktionen erscheinen (auch Raumtemperatur, Boost,
Sensorstörung, Fensteralarm und „Regelung unscharf“); die Wahl wirkt ohne Neustart und
ohne neues Koppeln. thermoctl veröffentlicht sie auf `<präfix>/matter/config` — prüft Ihr
Broker Zugriffsrechte, muss thermoctl dorthin schreiben und die Bridge es lesen dürfen.
Starten Sie das
Add-on nach Änderungen an den Zonen neu. Gekoppelte Controller können Sollwerte
befristet übersteuern und zwischen **Aus** und **Heizen** wechseln. Heizen setzt
die Betriebsart wieder auf Automatik. Das Sollwertrad ändert die im Zeitplan
hinterlegten Temperaturen nicht.

Matter braucht IPv6 und mDNS (UDP **5353**). Bridge und Controller müssen sich im
selben Netz bzw. VLAN befinden. Matter verwendet **5540** über TCP und UDP.
Ist der Port schon durch einen anderen Matter-Dienst belegt, wählen Sie mit
`matter_port` einen freien Port.

Die Bridge läuft im selben Container und unter demselben Benutzer wie thermoctl.
Ein kompromittierter Bridge-Prozess könnte deshalb `/data` lesen. Standardmäßig
verwendet die Bridge den MQTT-Zugang von thermoctl. Für einen eigenen Zugang setzen
Sie `MATTER_BRIDGE_MQTT_USERNAME` und `MATTER_BRIDGE_MQTT_PASSWORD` im freien Feld
`env`. Wer dort eine eigene `MATTER_BRIDGE_CONFIG` angibt, trägt Broker und Zonen in
dieser Datei selbst ein: Das Add-on leitet dann beides nicht ab, `matter_port` gilt
weiterhin. Der Ordner `/data/matter-bridge` enthält die Kopplungsschlüssel und gehört
zum Add-on-Backup. Bei der Deinstallation wird er gelöscht.

Die Bridge verwendet eine Matter-Test-Hersteller-ID. Sie ist nicht zertifiziert
und wurde bisher mit keinem echten Apple-Home-System geprüft.

### Meross (Steckdosen als Ventile)

Optional. Ohne E-Mail-Adresse und Passwort bleibt der Meross-Adapter unkonfiguriert und
tut nichts.

**Ab 0.38.0** richtest du das Konto in thermoctl selbst ein: „System & Betrieb → Verbindungen
→ Zum Meross-Konto“. Die Add-on-Optionen `meross_email` und `meross_password` sind dann nur
noch der **Startwert**: Sie gelten, bis auf dieser Seite etwas gespeichert oder gelöscht
wurde. Danach ändern die Optionen nichts mehr. Bis einschließlich 0.37.0 sind die
Add-on-Optionen der einzige Weg.

### Störungsbenachrichtigung

Optional. Ohne eingetragene Webhook-Adresse geht eine Störungsmeldung nur ins
Add-on-Protokoll, nicht nach außen.

**Ab 0.35.0** richtest du den Empfänger in thermoctl selbst
ein: „System & Betrieb → Meldungen“, Adresse (und falls nötig Token) speichern, dann
„Testmeldung senden“. Die Add-on-Optionen `notify_webhook` und `notify_webhook_token`
sind dann nur noch der **Startwert**: Sie gelten, bis auf dieser Seite etwas gespeichert
oder gelöscht wurde. Danach ändert die Option nichts mehr. Bis einschließlich 0.34.0 sind
die Add-on-Optionen der einzige Weg.

### Notbetrieb bei Sensorausfall

Seit 0.11.0 ist der Notbetrieb für jede Zone automatisch aktiv: Ein Raum kann seit 0.22.0
mehrere Temperaturfühler haben; die Raumtemperatur ist der Mittelwert der brauchbaren Fühler.
Fällt nur ein Fühler aus, regelt der Raum mit den übrigen weiter, ohne Notbetrieb. Fällt
dagegen der letzte brauchbare Fühler aus und gibt es keine brauchbare Ersatzquelle, takten Fußbodenkreise, und Heizkörper-Thermostate
werden einmal auf `manual` mit Notsollwert gestellt. Einstellbar unter „Regelvorgaben“
(anlagenweit) und „Zonen → Regelparameter“ (je Zone, dort auch abschaltbar). Meldungen
laufen über den Störungs-Webhook, abschaltbar mit `notify_sensor_faults`.

### MCP-Server über HTTP

Optional, standardmäßig **aus** (`mcp_mode` steht auf `off`) — ohne Einstellung ändert
sich nichts. Werkzeuge und Rechte sind dieselben wie im stdio-Betrieb; die Anmeldung
erfolgt per Bearer-Token (unter `/tokens`) oder per OAuth. Die Felder:

| Feld | Bedeutung |
|---|---|
| `mcp_mode` | `off` (Vorgabe), `path` oder `port` |
| `mcp_path` | nur `path`: Pfad des Endpunkts unter der Weboberfläche; leer heißt `/mcp` |
| `mcp_port` | nur `port`: Port des zweiten Prozesses; Vorgabe `8001` |
| `public_url` | öffentliche Adresse der Weboberfläche, Pflicht bei `path` und `port` |
| `mcp_public_url` | öffentliche Adresse des MCP-Ports, Pflicht bei `port`; bei `path` optional |

**Wichtig: Ingress taugt dafür nicht.** Ingress verlangt eine Home-Assistant-Anmeldung, die
ein externer MCP-Client nicht leisten kann. Der Zugang geht über die Ports am
Home-Assistant-Host, mit einem eigenen Reverse Proxy, der TLS beendet. Die
eingetragenen Adressen müssen die **öffentlichen** (`https`) sein, unter denen der Proxy
antwortet; `http` ist nur für `localhost` zulässig. Der Proxy muss den `Host`-Header
unverändert weitergeben und die Pfade unter `/.well-known/` durchlassen.

**Betriebsart `path`:** MCP liegt unter einem Pfad der Weboberfläche und nutzt den
vorhandenen Port 8000. Eintragen:

- `mcp_mode`: `path`
- `public_url`: `https://<adresse-unter-der-die-weboberfläche-öffentlich-erreichbar-ist>`
- `mcp_path`: nur nötig, wenn nicht `/mcp` gelten soll, z. B. `/<eigener-pfad>`

Der MCP-Endpunkt ist dann `<public_url><mcp_path>`.

**Betriebsart `port`:** MCP läuft als zweiter Prozess auf eigenem Port. Eintragen:

- `mcp_mode`: `port`
- `mcp_port`: `8001`
- `public_url`: `https://<adresse-unter-der-die-weboberfläche-öffentlich-erreichbar-ist>`
- `mcp_public_url`: `https://<öffentliche-adresse-des-mcp-ports>`

Der Prozess lauscht direkt am Host auf `mcp_port`. Die Zustimmungsseite von OAuth
bleibt in der Weboberfläche (`public_url`).

Eine unvollständige oder unzulässige Angabe verhindert den Start des Add-ons mit einer
Meldung im Protokoll, die das betroffene Feld nennt. Die Einstellungen im Einzelnen:
`docs/mcp.md` und `docs/self-hosting.md` (Abschnitt 8c) im
[Anwendungsprojekt](https://github.com/MagicalWig34653/thermoctl).

## Grenzen dieser Fassung

- Passkeys/WebAuthn lassen sich über `passkey_rp_id`, `passkey_rp_name` und
  `passkey_origin` einstellen; hinter Ingress ist der Hostname von Home Assistant
  maßgeblich, weil der Browser dessen Adresse sieht.
- Der MCP-Server im **stdio**-Betrieb läuft nicht als Teil dieses Add-ons, sondern
  außerhalb (dafür das Feld `mcp_token`). Der **HTTP**-Betrieb ist im Add-on möglich,
  siehe „MCP-Server über HTTP“.

## Support

Fehler und Fragen bitte als Issue im Quelltext-Repository:
<https://github.com/MagicalWig34653/thermoctl/issues>.

## Wenn ein Feld fehlt

Nicht jede Einstellung von thermoctl hat ein eigenes Feld in dieser Oberfläche. Für
alles Übrige gibt es **`env`**: Dort hinein kommt der Inhalt einer `.env`, so wie man
sie auch neben `docker compose` legen würde — eine Zuweisung je Zeile:

```
THERMOCTL_MEROSS_EMAIL=ich@example.org
THERMOCTL_NOTIFY_WEBHOOK=https://beispiel.invalid/haken
# Zeilen mit Rautenzeichen werden übersprungen
```

Diese Zuweisungen gelten **nach** den Feldern darüber und dürfen sie überschreiben.
Welche Namen es gibt, steht in der `.env.example` des
[Anwendungsprojekts](https://github.com/MagicalWig34653/thermoctl).

**Achtung:** Was Sie hier eintragen, steht im Klartext in der Add-on-Konfiguration —
genau wie die übrigen Felder auch. Ein Passwort gehört trotzdem lieber in das dafür
vorgesehene Feld, wo der Supervisor es wenigstens in der Anzeige verdeckt.
