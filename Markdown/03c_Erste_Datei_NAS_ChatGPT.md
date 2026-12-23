---
title: "03c · Die erste Datei auf der NAS mit ChatGPT"
document_id: "FOXBOX-DOC-03C"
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

# 03c · Die erste Datei auf der NAS mit ChatGPT

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Ziel und Nachweisgrenze

Der normale persönliche Rechner soll ausgeschaltet sein können. Drive, der MCP-Dienst und der ausgehende Tunnel laufen deshalb auf der NAS. Dein Mensch benutzt ChatGPT über einen privaten, autorisierten MCP-Anschluss.

Der technische Weg unserer funktionierenden FOXBOX ist dokumentiert in 05 und 05a: ein ausgehender OpenAI-Tunnel, ein stdio-Adapter und ein authentifizierter lokaler SSE-MCP-Dienst. Aus dieser erprobten Architektur leiten wir hier einen kleinen Aufbau mit öffentlichen Komponenten ab, nur für Drive. Die konkrete Kombination aus aktuellem Upstream-Server, Proxy und Tunnelclient ist eine neue, quellengeprüfte Minimalvorlage; ihre unabhängige Installation auf einer zweiten NAS steht aus. Die historisch ergänzte Gerätefreigabe und der angepasste Keepalive-Adapter werden nicht als mitgeliefert oder durch ein unverändertes Upstream-Paket ersetzt dargestellt. Kein erfolgreicher Test dieser Vorlage wird behauptet.

## 1. Voraussetzungen und Wahl des Betriebswegs

- Phase 0, Grundinstallation und Testbereich aus 00/03 abschließen; vorhandene Daten sichern und den Rückweg festlegen. NAS-Modell, CPU, DSM, Container Manager/Compose, geschützte lokale Laufzeit und TLS prüfen.
- Der Mensch erstellt ein nicht administratives DSM-Dienstkonto, das ausschließlich den vorgesehenen synthetischen Testbereich lesen und – wenn vom Menschen freigegeben – beschreiben darf. Den Zugang zu nicht freigegebenen Bereichen ausdrücklich testen. Die Anmeldung einschließlich 2FA nach 03b/05a klären, anstatt Schutzfunktionen abzuschalten.
- Prüfe, ob das ChatGPT-Konto, die Organisation und der Workspace den Secure MCP Tunnel und die benötigten Schreibwerkzeuge tatsächlich zulassen. Der Mensch autorisiert die Einrichtung.
- Wähle eine separate Laufzeit für den Tunnel und die SSE-zu-stdio-Brücke, auf der NAS selbst, sofern unterstützte Binärdatei, Python-Laufzeit und begrenztes Prozesskonto dort verfügbar sind. Der nachfolgende konkrete Weg verwendet eine solche Host-Laufzeit. Ein separater, sorgfältig gebauter Transportcontainer im privaten Netz ist eine alternative Umsetzung, nicht Bestandteil dieser Vorlage.
- Alle Pfade in spitzen Klammern sind Platzhalter. Wähle einen neuen, isolierten Projektordner; niemals historische Verzeichnisse, IDs, Ports, Zugangsdaten oder Tunnel übernehmen. Keine bestehende produktive Verbindung unterbrechen.

## 2. NAS-MCP-Dienst bauen

Bereite auf der NAS das öffentliche Upstream-Projekt gemäß 03b im Unterordner upstream vor. Prüfe commitgenau Lizenz, Dockerfile, Abhängigkeiten und den Konfigurationsvertrag. Der geprüfte Upstream-Dockerfile-Pfad ist files/dockers/Dockerfile. Falls sich dieser Vertrag ändert, passe die Vorlage gezielt an.

Das folgende Compose-Beispiel ersetzt ausschließlich für 03c den lokalen stdio-Dienst aus 03b. Die Vorlagen findest du im ZIP unter Beispiele/Stufe_1_NAS_ChatGPT. Es startet Drive als lange laufenden SSE-Dienst. Der Container lauscht intern und stellt den MCP-Port ausschließlich auf einem bewusst gewählten Loopback-Port der NAS bereit. Der interne Port 3100 ist eine neue Beispielentscheidung, kein historischer FOXBOX-Wert. Auf der tatsächlich eingesetzten Docker-/DSM-Version muss der Loopback-Port auch aus dem Netz nachweislich nicht erreichbar sein; falls das nicht verlässlich gewährleistet ist, keinen Port veröffentlichen, sondern eine getrennte private Container-Netzlösung verwenden. In beiden Fällen lokalen MCP-Token beibehalten, niemals einen öffentlichen DSM-/MCP-Port oder eine eingehende Routerfreigabe einrichten.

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
      MCP_TRANSPORT: sse
      MCP_SSE_HOST: "0.0.0.0"
      MCP_SSE_PORT: "3100"
      LOG_LEVEL: warn
    ports:
      - "127.0.0.1:${MCP_LOCAL_PORT:?choose-local-port}:3100"
    restart: "no"
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
```

Die Datei .env.local enthält nutzerspezifische Werte, nicht historische Konfiguration. Kopiere die folgende Struktur und befülle sie ausschließlich lokal im geschützten Projektordner:

```dotenv
SYNO_HOST=<NAS_CERTIFICATE_HOSTNAME>
SYNO_PORT=<DSM_HTTPS_PORT>
SYNO_USERNAME=<LIMITED_SERVICE_USER>
SYNO_PASSWORD=<LOCAL_SECRET>
MCP_AUTH_TOKEN=<NEW_RANDOM_MCP_SECRET>
```

Setze MCP_LOCAL_PORT als nicht geheime Variable in einer separaten Compose-.env oder im lokalen Startkontext. Prüfe einen freien Loopback-Port. Erzeuge für MCP_AUTH_TOKEN lokal einen kryptografisch zufälligen, ausreichend langen Schlüssel; speichere denselben Wert in einer ausschließlich für das Transportkonto lesbaren privaten Token-Datei, nicht in der öffentlichen Doku. Die .env.local ist nicht für das Transportkonto lesbar; dessen eigene Dateien enthalten weder DSM-Passwort noch OTP. Schütze beide Pfade mit passenden DSM-ACLs und Dateirechten. Docker-Administrationsrechte sind hochprivilegiert: der dauerhafte Tunnelprozess bekommt weder Docker-Socket noch Docker-Gruppenzugriff.

Build und Start führt der Mensch oder eine ausdrücklich autorisierte technische Arbeitsumgebung im neuen Projektordner aus:

```sh
docker compose config --quiet
docker compose build drive
docker compose up -d drive
docker compose ps
```

Prüfe mit lokalem Diagnoseclient, dass der entdeckte SSE-Endpunkt des gewählten Upstream-Commits authentifiziert ist. Der Aufruf ohne oder mit falschem Token muss abgelehnt werden. Prüfe, dass der Host-Port nicht über das LAN erreichbar ist. Führe erst anschließend eine vollständige MCP-Initialisierung und eine harmlose Dateiabfrage durch. Ein laufender Container ist noch kein Funktionsnachweis.

## Werkzeuggrenze vor dem Anschluss

Die Drive-Aktivierung schaltet ein ganzes Upstream-Modul ein, nicht ausschließlich harmlose Lesewerkzeuge. Prüfe den tatsächlichen gewählten Quellstand und dessen Werkzeugschemata. Die veröffentlichte Upstream-Referenz bietet unter anderem Upload, Verschieben, Löschen und Erzeugung von Freigabelinks. Eine Modul- oder UI-Auswahl allein genügt nicht als Zugriffsschutz.

Für Stufe 1 definiere eine serverseitig durchgesetzte Positivliste: nur Ordnerliste, Dateisuche, zulässige Detailabfrage und bei Bedarf begrenztes Originallesen (im geprüften Upstream beispielsweise drive_list_files, drive_search_files, drive_get_file_info und drive_download_file). Die genaue Liste ergibt sich aus dem Zielvertrag. Jedes Werkzeug und jede Referenz zusätzlich auf den isolierten Testbereich und dessen Dienstkonto begrenzen. Bei Schreibbedarf füge ausschließlich einen eng begrenzten Erstellen-/Upload-Vorgang hinzu: neuer künstlicher Dateiname, keine Überschreibung, kein automatisches Anlegen fremder Elternordner. Öffentliche Freigabelinks, Verschieben, Löschung sowie Label-/Rechteänderungen bleiben deaktiviert.

Setze die Begrenzung im MCP-Server selbst oder einer kontrollierten serverseitigen Filter-/Adapterlogik für tools/list und tools/call um. Nicht nur verstecken: Direktaufrufe nicht zugelassener Werkzeuge müssen abgelehnt werden. Für den Schreibtest eine tatsächlich menschlich erteilte, an Ziel und Umfang gebundene Freigabe nach 09a unabhängig vom Modell verifizieren. Ein vom Modell selbst gesetztes confirm-Flag ist keine ausreichende Zustimmung. Kann die eingesetzte Plattform diese Grenze nicht sichern, bleibe lesend oder lasse den Menschen die Ausführung lokal und überprüfbar übernehmen. Die mitgelieferten Compose-Dateien implementieren keinen solchen Filter; eine konkrete Implementierung und Negativtests sind vor der entsprechenden Freigabe erforderlich.

## 3. Transportbrücke einrichten

Unser damaliger Aufbau nutzte mcp-proxy 0.13.0 und Python-MCP-SDK 1.30.0 sowie eigene Keepalive-/Initialisierungslogik. Diese Stände sind historische Nachweise, keine aktuelle Installationsempfehlung. Wähle für den Zielaufbau einen geprüften, kompatiblen öffentlichen mcp-proxy und dessen passende SDK-Version; installiere die kontrollierten Abhängigkeiten in einer geschützten Laufzeit, z. B. einem eigenen virtuellen Python-Environment, mit festgehaltenen Versionen. Prüfe die verwendeten Optionen in --help und in der tatsächlichen Quelle. Starte die Brücke als stdio-Kindprozess aus dem Tunnelclient, nicht als zusätzlich öffentlich erreichbaren Server.

Das nachfolgende Startskript ist ein Entwurf für diese Host-Laufzeit. Ersetze sämtliche Platzhalter, prüfe die realen Pfade und die Ausführungsrechte des gesonderten Transportkontos. Die aktuelle öffentliche mcp-proxy-Quelle liest API_ACCESS_TOKEN für die Autorisierung des SSE-Zugriffs; bei einer anderen Version erst verifizieren. Der Schlüssel steht nicht als Prozessargument im Aufruf. stdout bleibt ausschließlich dem MCP-Protokoll vorbehalten.

```sh
#!/bin/sh
set -eu
umask 077
API_ACCESS_TOKEN="$(cat '<PRIVATE_MCP_TOKEN_FILE>')"
test -n "$API_ACCESS_TOKEN"
export API_ACCESS_TOKEN
exec '<VENV_BIN_MCP_PROXY>' --transport sse \
  'http://127.0.0.1:<MCP_LOCAL_PORT>/sse'
```

Der lokale HTTP-Kanal ist auf Loopback und einen eigenen Token begrenzt; DSM selbst wird per gültigem HTTPS erreicht. Keine TLS-Prüfung abschalten. Die Brücke muss die tatsächliche SSE-Route der gewählten Serverrevision verwenden. Diagnoseausgaben dürfen weder Nutzdaten noch Geheimwerte enthalten. Prüfe end-to-end mit einem geeigneten einzelnen lokalen Testclient initialize, notifications/initialized, tools/list und einen echten lesenden tools/call. Beende den lokalen Testclient, bevor der Tunnel denselben Server verwendet. Parallelität nicht ungeprüft zulassen.

## 4. Secure MCP Tunnel einrichten

Der Mensch meldet sich in der passenden OpenAI-Organisation an, prüft aktuelle offizielle Anleitung, Verfügbarkeit und Berechtigungen (Tunnels Read + Manage zum Verwalten, Read + Use für berechtigte Laufzeit und Anschluss gemäß aktueller Anbieterdoku). Er legt einen neuen Testtunnel an und stellt dem getrennten Transportkonto nur den dafür vorgesehenen, eingeschränkten Runtime-Schlüssel als geschützte Datei zur Verfügung. Niemals einen Verwaltungsschlüssel als langlebigen Runtime-Schlüssel verwenden.

Wähle die von der aktuellen OpenAI-Dokumentation verlinkte, zur NAS-CPU und Laufzeit passende veröffentlichte tunnel-client-Version. Dokumentiere Version und Herkunft und prüfe vor dem Start die tatsächlich unterstützten Optionen. Die aktuelle öffentliche Konfigurationsreferenz beschreibt diese Startform; alle Werte sind zielabhängig und einzusetzen:

```sh
'<TUNNEL_CLIENT_BINARY>' run \
  --control-plane.tunnel-id='<OWN_TEST_TUNNEL_ID>' \
  --control-plane.api-key='file:<PRIVATE_RUNTIME_KEY_FILE>' \
  --mcp.command='<ABSOLUTE_PATH_TO_BRIDGE_SCRIPT>'
```

Nur ein aktiver Tunnelclient mit diesem stdio-Tunnel. Der Tunnelclient und die Brücke laufen ohne administrative DSM-/Docker-Rechte. Halte den Prozess während Aufbauerprobung und Host-Erkennung in der dafür vorgesehenen Laufzeit aktiv. Prüfe die lokale Zustands-/Bereitschaftsanzeige der gewählten Version, die korrekte Organisationszuordnung und das verbundene Hauptkanal-Profil. Der Runtime-Dateiverweis und der MCP-Token sind getrennt. Falls die ausgewählte Version oder NAS-Plattform diese Startform nicht unterstützt, anhalten und auf Basis der echten Herstellerhinweise einen passenden Transport entwerfen. Keinen unbekannten Installationsbefehl blind ausführen.

Für einen unabhängigen Dauerbetrieb erst nach Abnahme einen geeigneten Prozesssupervisor einrichten, der mit gesonderter Benutzeridentität und klarer Start-/Stopp-Reihenfolge arbeitet. Kein automatischer Wiederholungsversuch einer möglicherweise bereits ausgeführten Schreiboperation. Bei Wiederverbindung eine neue echte MCP-Initialisierung nachweisen. Die historische Anpassung für initialized, Keepalive und Parallelität ist in 05a dokumentiert; prüfe, ob die aktuelle Kombination vollständig und stabil funktioniert. Falls nicht, lokal einen passenden Adapter entwickeln und erst nach vollständiger Prüfung freigeben, statt einen Erfolg aus einem Healthcheck abzuleiten.

## 5. ChatGPT anschließen

Im unterstützten ChatGPT-Workspace den benutzerdefinierten MCP-Server über die aktuelle Plugin-Einrichtung hinzufügen und die Verbindungsmethode Tunnel wählen. Den zuvor eingerichteten eigenen Testtunnel auswählen, Authentifizierung und Berechtigungen gemäß aktueller Herstelleroberfläche prüfen, Werkzeuge einzeln kontrollieren. Die Tunnelverbindung ist kein Ersatz für die Authentifizierung am lokalen SSE-Dienst und nicht für die fachlichen DSM-Rechte. Noch keine allgemeine Freigabe für fremde Benutzer oder produktive Bereiche.

## 6. Erster nachgewiesener Datei-Meilenstein

1. Prüfe, dass ChatGPT ausschließlich die geplanten Drive-Werkzeuge sieht und gesperrte Direktaufrufe serverseitig abgelehnt werden. Übernimm deren tatsächliche Namen und Schemata; keine aus der erweiterten FOXBOX erfundenen Werkzeugparameter.
2. Liste den isolierten Testordner und verifiziere, dass ein nicht freigegebener Bereich verweigert wird.
3. Nach unabhängig technisch verifizierter, ausdrücklicher menschlicher Zustimmung erzeuge eine eindeutig beschriftete kleine künstliche Textdatei, sofern das ausgewählte Werkzeug Schreiben unterstützt. Andernfalls dokumentiere die fehlende Funktion und entwickle einen passenden Adapter. Nicht produktive Daten überschreiben.
4. Lies die Datei unabhängig über Synology Drive oder ein getrenntes Werkzeug zurück. Vergleiche Inhalt und Größe, bei einem Original-Binärtransport zusätzlich SHA-256. Ein Werkzeugname oder eine Erfolgsmeldung allein ist kein Nachweis.
5. Beende den persönlichen Entwicklungsrechner; der Mensch prüft, ob die NAS-gebundene Verbindung in einer neuen ChatGPT-Sitzung weiterhin funktioniert. Prüfe auch beabsichtigte Prozessneustarts, Anmeldung und Wiederverbindung mit künstlichen Daten. Kein erneutes Schreiben nach unklarer Antwort, solange der Zielzustand nicht gelesen wurde.
6. Protokolliere ausschließlich bereinigte Nachweise: NAS-/DSM-Stand, Upstream-Commit, Tunnelclient, Proxy und SDK, Zugriffsgrenzen, Testzeit, beobachtete Ergebnisse, Fehler und offene Punkte. Keine Kennungen, Tokens oder privaten Netzwerkadressen veröffentlichen.

Erst nach diesen Nachweisen ist die konkrete neue Stufe 1 abgenommen. Dass die bestehende FOXBOX erfolgreich denselben grundsätzlichen Weg nutzt, macht diesen Neuaufbau plausibel, ersetzt aber nicht seine eigene Abnahme.

## Quellen und Abgleich

- Referenz in dieser Doku: 03a, 03b, 04, 05, 05a, 09, 09a, 10.
- https://github.com/vocweb/synology-mcp-server – öffentliche Ausgangskomponente.
- https://github.com/vocweb/synology-mcp-server/blob/master/.env.example – Variablen und SSE-Modus.
- https://github.com/vocweb/synology-mcp-server/blob/master/security-model.md – Token-Pflicht bei nicht ausschließlich loopback-gebundenem Container-Listener; widersprüchliche historische 2FA-Angaben beachten.
- https://github.com/sparfenyuk/mcp-proxy/blob/main/src/mcp_proxy/__main__.py – SSE-Modus und API_ACCESS_TOKEN.
- https://github.com/openai/tunnel-client/blob/master/docs/configuration.md – stdio-Kindprozess, Laufzeit- und Dateireferenzoptionen; nur ein aktiver stdio-Tunnelclient.
- https://developers.openai.com/api/docs/guides/secure-mcp-tunnels – Inbetriebnahme, Rechte und ChatGPT-Anschluss.
- https://developers.openai.com/plugins/deploy/connect-chatgpt – Host-Anschluss und Test.

Öffentliche Quellen geprüft am 19.12.2026. Vor Ausführung auf dem neuen System tatsächliche Versionen und ihre Kompatibilität konkret verifizieren. Die Compose-/Skript-Vorlage wurde noch nicht auf einer zweiten NAS ausgeführt; die aktuelle FOXBOX wird für diese Dokumentationsarbeit nicht verändert.

- Werkzeugumfang und Bestätigungsfelder des öffentlichen Ausgangsprojekts: https://github.com/vocweb/synology-mcp-server/blob/master/tool-reference.md – beim gewählten Commit erneut prüfen.
