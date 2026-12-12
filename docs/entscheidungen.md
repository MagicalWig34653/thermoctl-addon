# Entscheidungen

- 2026-12-06 – Add-on 0.30.0 ohne neue Optionen, Ports oder Rechte. Grund: Die neuen Einstellungen der Anwendung (externe Zigbee2MQTT-Quelle, Gateway-Gesundheitsprüfung) sind in `docker/thermoctl_optionen.py` bewusst über das freie `env`-Feld erreichbar, nicht als eigene Felder (keine zweite Lösung).
- 2026-12-06 – Add-on-Version folgt dem thermoctl-Tag; vor dem Bump prüfen, dass `ghcr.io/magicalwig34653/thermoctl:<version>` gebaut ist (v0.30.0: Docker-Lauf grün).
- 2026-12-12 – Add-on 0.33.0 ohne neue Optionen, Ports oder Rechte, von Hand mit `tools/addon_nachziehen.py` (thermoctl) gezogen. Grund: `docker/` ist seit v0.30.0 unverändert, ADDON_TOKEN fehlt noch.
