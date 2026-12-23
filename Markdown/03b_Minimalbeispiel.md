---
title: "03b · Minimalbeispiel – die erste Datei"
document_id: "FOXBOX-DOC-03B"
project: "FOXBOX"
authors:
  - "Lisa & Fox"
  - "Reinhard Wedemeyer"
publisher: "FLYINGFOX CREATIONS"
website: "https://flyingfox.space"
version: "1.6.1"
date: "2026-12-23"
language: "de"
document_type: "technical_reference"
reference_platform: "Synology DSM"
audience: ["AI", "Human"]
copyright: "© 2026 Reinhard Wedemeyer"
status: "released"
---

# 03b · Minimalbeispiel – die erste Datei

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Ziel und Abgrenzung

Dieses Beispiel nutzt das öffentliche Upstream-Projekt vocweb/synology-mcp-server für einen ersten Drive-basierten Arbeitsplatz. Es ist eine eigenständige, konkret ausführbare Compose-Vorlage nach Anpassung an die Zielumgebung, kein vollständiger FOXBOX-Klon. Die Upstream-Konfigurationsvariablen, das Dockerfile und der stdio-Startweg wurden am 19.12.2026 mit der öffentlich zugänglichen Projektdokumentation abgeglichen. Der tatsächliche Container-Build und ein NAS-Ende-zu-Ende-Test wurden für diese Vorlage noch nicht durchgeführt. Keine Kompatibilität mit ungeprüften DSM-, Client- oder CPU-Versionen versprechen.

### Voraussetzungen

Phase 0 aus Kapitel 00 und die Drive-Grundinstallation aus Kapitel 03 sind abgeschlossen. Ein geeigneter Rechner mit Docker und Compose kann die NAS über das private Netz und einen gültigen TLS-Hostnamen erreichen. Dieser optionale Zwischentest betreibt den MCP-Prozess auf dem Entwicklungsrechner, der auf die Synology zugreift; auf der NAS laufen zunächst nur die DSM-Fachdienste. Er ist nicht der dauerhafte NAS-Arbeitsplatz aus dem Buch.

### Wähle den Anschlussweg nach KI-Client

- Lokaler stdio-fähiger Client: beispielsweise Claude Desktop mit einer unterstützten lokalen MCP-Konfiguration. Prüfe die konkrete Konfigurationsmethode und die Freigaben anhand der Herstellerdokumentation.
- ChatGPT im Web oder in der App: ChatGPT startet lokale stdio-Prozesse nicht direkt. Überspringe den lokalen Client-Schritt 3, wenn kein geeigneter Testclient vorhanden ist. Entwickle stattdessen den auf der NAS betriebenen MCP-Dienst mit einer kompatiblen, authentifizierten Transportbrücke gemäß 03c und 05/05a. Nutze den Secure MCP Tunnel, sofern im tatsächlichen Konto verfügbar, und prüfe die Werkzeuge in ChatGPT selbst. Keine eingehende Freigabe von DSM oder eines ungeschützten MCP-Endpunkts. Ein lokaler Funktionstest ist kein Nachweis der ChatGPT-Anbindung.
- Andere KI-Clients: Transport und tatsächliche Werkzeugfähigkeiten anhand aktueller Herstellerquellen prüfen; bei fehlender Unterstützung einen alternativen Weg planen.

Für den lokalen Test gilt: Das Beispiel öffnet keinen Serverport. Es benötigt weder einen öffentlichen DSM-Zugang noch ein administratives Dienstkonto.

## 1. Geprüfte Quellen bereitstellen

Lege ein neues Projektverzeichnis in deinem ausdrücklich freigegebenen Entwicklungsbereich an. Speichere darin die beiden mitgelieferten Beispieldateien compose.yaml und .env.example (im ZIP unter Beispiele/Stufe_1). Lade das Upstream-Repository in einen Unterordner upstream, prüfe die MIT-Lizenz, die Release-/Commit-Historie, package.json, Lockdatei, Dockerfile und die aktuelle .env.example des ausgewählten Stands. Die geprüfte package.json bezeichnet das Projekt als synology-office-mcp, Version 0.5.0, Node.js mindestens 22; der öffentlich dokumentierte Dockerfile-Pfad lautet files/dockers/Dockerfile. Diese Angaben ersetzen keine Versionsprüfung auf deinem Ziel.

```sh
git clone https://github.com/vocweb/synology-mcp-server.git upstream
cd upstream
git rev-parse HEAD
cd ..
```

Wähle die tatsächlich überprüfte Revision ausdrücklich aus und halte ihren vollständigen Commit-Hash fest. Nicht ungeprüft einen wechselnden Master-Stand im Betrieb verwenden. Befindet sich der Dockerfile-Pfad in einer anderen Version an anderer Stelle, stoppe und passe die Vorlage bewusst an.

## 2. Compose und geschützte Konfiguration

Der Dienst wird aus dem geprüften lokalen Quellstand gebaut. Nur Drive wird aktiviert. stdio ist der lokale Prozesskanal; keine veröffentlichten Ports, kein Host-Netzwerk und kein Docker-Socket im Dienst. Die schreibgeschützte Container-Root und Privilegienbegrenzung sind ein bewusst gewählter Ausgangspunkt. Falls eine Zielversion für legitime Funktionen weitere Schreibbereiche benötigt, prüfe den konkreten Bedarf und ergänze nur diesen Bereich. Rechte nie pauschal erweitern.

```yaml
services:
  drive:
    build:
      context: ./upstream
      dockerfile: files/dockers/Dockerfile
    env_file:
      - .env.local
    environment:
      SYNO_ENABLE_DRIVE: "true"
      SYNO_ENABLE_SPREADSHEET: "false"
      SYNO_ENABLE_MAILPLUS: "false"
      SYNO_ENABLE_CALENDAR: "false"
      SYNO_HTTPS: "true"
      SYNO_IGNORE_CERT: "false"
      MCP_TRANSPORT: stdio
      LOG_LEVEL: warn
    stdin_open: true
    tty: false
    restart: "no"
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
```

Kopiere .env.example als .env.local, setze die Werte lokal und beschränke die Datei auf den zuständigen Benutzer. Prüfe, dass der Zertifikatsname vom Container aufgelöst und erreicht werden kann, der DSM-HTTPS-Port stimmt und das Konto ausschließlich die benötigten Drive-Rechte besitzt. Kein Zertifikats-Bypass. Nutze eine mit der Zielversion tatsächlich unterstützte Anmeldemethode; falls unklar, stoppe und kläre sie anhand der aktuellen Quellen. 

### Anmeldung mit zweitem Faktor

Der Launcher in Schritt 3 erzeugt einen neuen Container je Prozessstart und entfernt ihn mit --rm. Ohne nachgewiesenen persistenten Anmeldezustand kann daher bei jedem erneuten DSM-Login ein frischer zweiter Faktor erforderlich sein (nicht zwingend bei jeder Chatnachricht). Bei 2FA prüfe, ob der gewählte Upstream-Stand eine einmalige Anmeldung über SYNO_OTP_CODE unterstützt. Ein frischer Code darf nur für einen ausdrücklich freigegebenen, kurzen Test lokal bereitgestellt werden; nicht in dauerhafte Dateien oder Chats übernehmen. Einen abgelaufenen Code nicht automatisch wiederholen.

Für unbeaufsichtigten Betrieb muss die Kontorichtlinie ausdrücklich geklärt werden. Bevorzugt eine tatsächlich implementierte und geprüfte Gerätefreigabe mit einem getrennten, eng begrenzten, geschützten persistenten Zustandsbereich. Ein Volume allein schafft keine Gerätefreigabe; Upstream enthält die historische FOXBOX-Erweiterung nicht automatisch. Ein gezielter beschreibbarer Mount kann bei nachgewiesener Unterstützung trotz schreibgeschützter Root und --rm bestehen bleiben; die Vorlage liefert diesen Adapter und Mount nicht.

Die Upstream-.env.example erwähnt für unbeaufsichtigte Anmeldung ein Dienstkonto ohne 2FA, während ältere Upstream-Texte App-Passwörter empfehlen. Diese widersprüchlichen Upstream-Angaben sind ausdrücklich keine Anweisung dieser Referenz und kein Nachweis einer DSM-Funktion. Die Regel für beide Minimalwege und Erweiterungen lautet: 2FA nicht abschalten; eine unterstützte, vom Menschen autorisierte Gerätefreigabe nach [05a_Transport_und_Anmeldung.md](05a_Transport_und_Anmeldung.md) erst nach echter Prüfung einsetzen. Ist nach geltender Kontorichtlinie und Sicherheitsprüfung kein geeigneter Weg verfügbar, stoppe und kläre eine alternative Anbindung. Menschliche und administrative Konten bleiben unverändert geschützt. Geheimwerte nicht in Chat, Git, Logs oder öffentlich sichtbare Compose-Ausgaben kopieren.

```text
# Copy to .env.local and replace these values locally.
# Never publish .env.local or disclose its content in chat.
SYNO_HOST=<NAS_CERTIFICATE_HOSTNAME>
SYNO_PORT=<DSM_HTTPS_PORT>
SYNO_USERNAME=<LIMITED_SERVICE_USER>
SYNO_PASSWORD=<LOCAL_SECRET>
```

```sh
cp .env.example .env.local
chmod 600 .env.local
# Werte lokal in einem geeigneten Editor eintragen.
docker compose config --quiet
docker compose build drive
```

Bei Fehlern zunächst Ursachen und tatsächliche Berechtigungen prüfen. Die Vorlage ist nicht mit Zugangsdaten vorbefüllt. Der Mensch oder die autorisierte Arbeitsumgebung führt diese Schritte aus; das normale KI-Werkzeugkonto administriert Docker nicht.

## Werkzeuggrenze vor dem Anschluss

Die Drive-Aktivierung schaltet ein ganzes Upstream-Modul ein, nicht ausschließlich harmlose Lesewerkzeuge. Prüfe den tatsächlichen gewählten Quellstand und dessen Werkzeugschemata. Die veröffentlichte Upstream-Referenz bietet unter anderem Upload, Verschieben, Löschen und Erzeugung von Freigabelinks. Eine Modul- oder UI-Auswahl allein genügt nicht als Zugriffsschutz.

Für Stufe 1 definiere eine serverseitig durchgesetzte Positivliste: nur Ordnerliste, Dateisuche, zulässige Detailabfrage und bei Bedarf begrenztes Originallesen (im geprüften Upstream beispielsweise drive_list_files, drive_search_files, drive_get_file_info und drive_download_file). Die genaue Liste ergibt sich aus dem Zielvertrag. Jedes Werkzeug und jede Referenz zusätzlich auf den isolierten Testbereich und dessen Dienstkonto begrenzen. Bei Schreibbedarf füge ausschließlich einen eng begrenzten Erstellen-/Upload-Vorgang hinzu: neuer künstlicher Dateiname, keine Überschreibung, kein automatisches Anlegen fremder Elternordner. Öffentliche Freigabelinks, Verschieben, Löschung sowie Label-/Rechteänderungen bleiben deaktiviert.

Setze die Begrenzung im MCP-Server selbst oder einer kontrollierten serverseitigen Filter-/Adapterlogik für tools/list und tools/call um. Nicht nur verstecken: Direktaufrufe nicht zugelassener Werkzeuge müssen abgelehnt werden. Für den Schreibtest eine tatsächlich menschlich erteilte, an Ziel und Umfang gebundene Freigabe nach 09a unabhängig vom Modell verifizieren. Ein vom Modell selbst gesetztes confirm-Flag ist keine ausreichende Zustimmung. Kann die eingesetzte Plattform diese Grenze nicht sichern, bleibe lesend oder lasse den Menschen die Ausführung lokal und überprüfbar übernehmen. Die mitgelieferten Compose-Dateien implementieren keinen solchen Filter; eine konkrete Implementierung und Negativtests sind vor der entsprechenden Freigabe erforderlich.

## 3. Lokaler Anschluss und erster Test

Konfiguriere einen lokalen MCP-Client, der den stdio-Prozess direkt startet. Als Launcher dient Docker mit dem folgenden Argumentvektor, wobei der Platzhalter durch den vollständigen lokalen Pfad zur Compose-Datei ersetzt wird. Der Container wird nur für die Sitzung gestartet und danach entfernt; Docker-Daemon und Client befinden sich auf dem dafür vorgesehenen Entwicklungsrechner. Der Client muss die JSON-RPC-Nachrichten korrekt weiterleiten.

```json
{
  "command": "docker",
  "args": ["compose", "-f", "<ABSOLUTE_COMPOSE_PATH>",
           "run", "--rm", "-T", "--no-deps", "drive"]
}
```

Dieser Launcherschritt gilt ausschließlich für lokal stdio-fähige Clients. Die konkrete Einbettung anhand der aktuellen offiziellen Client-Dokumentation vornehmen. Ein Cloud-Chat kann diesen lokalen Prozess nicht allein durch Lesen dieses Dokuments starten. Falls er keine lokale stdio-Anbindung besitzt, kann dieselbe Drive-Integration nach der NAS-Vorlage in 03c und den Transportwegen in 05 und 05a über einen geeigneten getrennten, authentifizierten Transport betrieben werden. Für einen dauerhaft erreichbaren NAS-Dienst ist eine eigene sichere Transportkonfiguration und Abnahme notwendig; die lokale Vorlage ist bewusst noch keine solche Konfiguration.

1. MCP-Initialisierung, Werkzeugschema und tatsächliche Funktionen lesen. Prüfen, dass nur geplante Drive-Funktionen sichtbar und nur vorgesehene Bereiche zugreifbar sind. Direkte Aufrufe gesperrter Werkzeuge müssen abgewiesen werden. Weitere Module dürfen nicht aktiviert sein.
2. Mit lesendem Aufruf den ausdrücklich freigegebenen Testordner listen; ein anderer nicht freigegebener Ordner muss verweigert werden. Werkzeugnamen und Argumente aus tools/list übernehmen, nicht aus unserem erweiterten FOXBOX-Vertrag erraten.
3. Nach ausdrücklicher Zustimmung eine kleine synthetische Textdatei mit eindeutigem Namen im Testordner erzeugen, falls das ausgewählte Upstream-Werkzeug dies unterstützt; andernfalls fehlende Funktion dokumentieren und einen passenden Adapter entwickeln. Keine echte Datei überschreiben. Inhalt über unabhängigen Drive-Zugriff zurücklesen und vergleichen.
4. Fehlende Berechtigung und fehlerhafte Eingaben testen; keine Löschung produktiver Daten. Der Mensch kontrolliert die Ergebnisse und die tatsächlich sichtbaren Berechtigungen. Die Stufe ist erst nach erfolgreicher Prüfung im vorgesehenen KI-Client abgenommen.

## 4. Ausbau nach Entscheidung

Der erste Datei-Meilenstein genügt als Ausgangspunkt für die Zusammenarbeit. Weitere Dienste gemäß Kapitel 00 auswählen und getrennt prüfen. Upstream und unsere erweiterte technische Referenz sind nicht funktionsgleich. Die FOXBOX-eigenen Adapter, Gedächtnis und Gedankenraum sind echte zusätzliche Entwicklungsarbeit. Keine fertig gelieferten Softwareteile behaupten, die nicht Teil dieses Pakets sind.

## Quellen des Minimalbeispiels

- Repository, Lizenz und Stand: https://github.com/vocweb/synology-mcp-server
- Konfigurationsvertrag: https://github.com/vocweb/synology-mcp-server/blob/master/.env.example
- Paketdefinition: https://github.com/vocweb/synology-mcp-server/blob/master/package.json
- Dockerfile: https://github.com/vocweb/synology-mcp-server/blob/master/files/dockers/Dockerfile
- ChatGPT – Remote-MCP und Secure MCP Tunnel: https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt
- ChatGPT – Anschluss und Test: https://developers.openai.com/plugins/deploy/connect-chatgpt
- Claude Desktop – lokale MCP-Server: https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop
- Upstream-Sicherheitsmodell (mit widersprüchlichen Anmeldehinweisen): https://github.com/vocweb/synology-mcp-server/blob/master/security-model.md
- Upstream-Deployment-Hinweise: https://github.com/vocweb/synology-mcp-server/blob/master/deployment-guide.md

Erneuter Abgleich: 19.12.2026. Die Upstream-.env.example bestätigt SYNO_HOST, SYNO_PORT, SYNO_USERNAME, SYNO_PASSWORD, SYNO_OTP_CODE, SYNO_HTTPS, SYNO_IGNORE_CERT, die vier Feature-Flags und MCP_TRANSPORT. Die Vorlage speichert bewusst keinen OTP-Code. Die verlinkten Master-Dateien sind veränderlich; für den Zielaufbau den tatsächlich ausgewählten Commit und die Lizenz dokumentieren. Bezüglich TLS und Authentifizierung gelten die strengeren Sicherheitsregeln dieser Referenz, nicht ungeprüft historische Beispielwerte aus Upstream.

- Werkzeugumfang und Bestätigungsfelder des öffentlichen Ausgangsprojekts: https://github.com/vocweb/synology-mcp-server/blob/master/tool-reference.md – beim gewählten Commit erneut prüfen.
