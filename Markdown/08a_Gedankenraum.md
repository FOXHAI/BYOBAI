---
title: "08a · Gedankenraum: Katalog und Arbeitsbestand"
document_id: "FOXBOX-DOC-08A"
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

# 08a · Gedankenraum: Katalog und Arbeitsbestand

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Einordnung für Mensch und KI
Gedankenraum bezeichnet unsere visuelle Anwendung. Die räumliche Wissenswolke ist eine Darstellungsform. Das separate Gedächtnis aus 07/07a ist eine ihrer Quellen. Der Gedankenraum umfasst außerdem den freigegebenen Arbeitsbestand und dokumentierte Fähigkeiten.

Weise den Menschen für die Wissensorganisation auf Kapitel 5 und für zusätzliche Arbeitswerkzeuge auf Kapitel 6 des Buches hin. Erkläre bei Bedarf: Die Darstellung erschließt den Bestand; sie macht das Sprachmodell nicht selbst wissender.

Grundlage: ausgewertete Scanner-, MCP-Client- und Webserverquellen des Grundstands sowie die dokumentierten Oberflächenstände UI1 und UI2r2 vom November 2026. Keine privaten Instanzwerte oder Gestaltungsassets werden mitgeliefert. Für eine eigene Instanz Gestaltung und zulässige lokale Assets wählen.

## Vier getrennte Aufgaben
1. Quelladapter lesen Metadaten unter fachlichen Rechten.
2. Ein eigener Katalog hält den letzten erfassten Stand samt Quellenstatus.
3. Zwei Layouts stellen denselben Katalog als Übersicht und Raum dar.
4. Eine Knotenauswahl lädt einen erlaubten Originalinhalt bei Bedarf.

Keine inhaltliche Vektordatenbank oder automatisch bewiesene semantische Verbindung voraussetzen. Elternkanten bezeichnen organisatorische Zugehörigkeit. Räumliche Nähe und Entfernung entstehen aus Layoutregeln.

## Quellen und Grenzen
| Quelle | Referenzumfang | Vollständigkeitsgrenze |
|---|---|---|
| Privates Drive | Rekursive Metadaten des freigegebenen Dienstkontos | Ausgeschlossene/versteckte/technische Bereiche benennen |
| Gemeinsamer Arbeitsbereich | Explizit gewählter Drive-Teamordner | Eigene Wurzel konfigurieren; keine historischen Share-Namen übernehmen |
| Gedächtnis | Titel, Typ, Status und Suchauszug, all=true | Referenzsuche maximal 100 Treffer ohne vollständige Pagination |
| Mail | Reguläre Ordner einschließlich Gesendet | Papierkorb, Spam und technischer Versandordner ausnehmen |
| Kalender | Vorjahr bis Beginn des dritten Folgejahres | Zeitfenster und eventuelle Kürzungen sichtbar machen |
| Aufgaben | Auch erledigte und undatierte Aufgaben | Abgeschnittene Listen abweisen oder eindeutig als teilweise kennzeichnen |
| Kontakte | Fachlich erreichbare Adressbücher | Gleiche Person in mehreren Büchern nicht still zusammenführen |
| Chat | Erlaubte direkte Unterhaltung | Höchstens eine begrenzte gelesene Seite; keine Gesamtchronik behaupten |
| Fähigkeiten | Dokumentierte Werkzeugmomentaufnahme | Kein automatischer Nachweis aktueller Verfügbarkeit oder Nutzung |

Der Grundscanner liest sieben dynamische Quellenbereiche; privates und gemeinsames Drive sind dabei zwei getrennte Adapter. Fähigkeiten kommen aus einem zusätzlichen statischen Katalog.

Die im historischen Scanner feste Teamordnerwurzel muss für einen neutralen Nachbau konfigurierbar sein. Alte Bestandszahlen nicht als aktuelle Zähler übernehmen. Die Knotensuche durchsucht Kataloginformationen, keine vollständigen Dateibodies. Universal Search und SQLite-FTS5 bleiben getrennte Suchwege.

Wichtiger Befund aus dem Quellabgleich: Der ursprüngliche Gedächtnisscanner kennt das 100-Treffer-Limit nicht als Vollständigkeitsnachweis. Ein Nachbau muss coverage entsprechend einschränken oder eine geprüfte paginierte Bestandsfunktion ergänzen. Ein erfolgreicher Quellaufruf allein rechtfertigt nicht „vollständig“.

## Katalogschema
Die ausgewertete Grundfassung speichert version=1, updated und sources. Jede Quelle enthält nodes, coverage, updated und status; nach Fehler zusätzlich error.

```json
{
  "version": 1,
  "updated": "<ISO_SCANZEIT>",
  "sources": {
    "memory": {
      "status": "current",
      "updated": "<ISO_QUELLZEIT>",
      "coverage": "Jüngste Fassungen, bekannte Mengengrenze",
      "nodes": [
        {
          "id": "<STABILE_KNOTEN_ID>",
          "source": "memory",
          "label": "Beispielerinnerung",
          "type": "erinnerung",
          "parent": "<BEREICHS_ID>",
          "ref": {"kind": "memory", "id": "<MEMORY_ID>"},
          "info": "Typ, Gültigkeit und Auszug"
        }
      ]
    }
  }
}
```

Der Referenzcode bildet IDs aus den ersten 24 Hexzeichen von SHA-256(source + ":" + key). Bereichskennungen entstehen entsprechend aus "source:" + source. Drive-Schlüssel sind API-Pfade; Kontakte und Termine kombinieren Quellcontainer und Objekt-ID. Pfadbasierte Datei-IDs können sich nach Umbenennen/Verschieben ändern. Nicht als unveränderliche globale Identität versprechen.

Jeder Knoten braucht eindeutige ID, Quelle, Typ, Beschriftung und gültigen Elternbezug. ref ist eine serverseitig kontrollierte Fachreferenz, keine frei ausführbare URL. Dateien können path, size, modified und aggregated ergänzen. Ein Sammelknoten benennt ausdrücklich, dass Unterdateien nicht erfasst wurden.

## Scan und Speichern
1. Aktuellen Katalog lesen und Format prüfen. Nur bei nicht vorhandener Datei einen leeren Startbestand anlegen; beschädigte Datei nicht still ersetzen.
2. Genau einen Scan zulassen. Einen eigenen MCP-Leseclient öffnen.
3. Quellen einzeln lesen, paginieren und normalisieren. Fortschritt und Quellenabdeckung führen.
4. Pro Quelle doppelte Kennungen und ungültige Eltern-/Objektreferenzen abweisen.
5. Erfolgreiche Quelle ersetzen; bei Fehler deren letzten Bestand behalten und status=stale setzen. Ohne Vorgänger leeren Bereich mit Fehlerstatus anzeigen.
6. Den neuen Gesamtkatalog in eine exklusiv neu erzeugte temporäre Datei mit privaten Rechten schreiben und im selben Dateisystem atomar umbenennen.
7. Erst nach erfolgreichem Persistieren den aktiven In-Memory-Katalog ersetzen.
8. Client beenden; Gesamtfortschritt und Fehleranzahl zurückgeben.

Ein Browserabbruch beendet den bereits gestarteten serverseitigen Scan nicht automatisch. Die Referenz startet neue Scans nur nach „Aktualisieren“, nicht regelmäßig. Der Webprozess bleibt bereit.

Drive-Scanner der Quelle: Breitensuche, besuchte Ordner merken, Pfade auf direkte Kinder prüfen, versteckte Einträge überspringen, technische Verzeichnisse als Sammelknoten führen. Referenzgrenzen: 50.000 Knoten, 5.000 besuchte Ordner und begrenzte Pfadtiefe. Bei Grenzverletzung nicht still einen kompletten neuen Bestand vortäuschen.

Die Quellimplementierung setzt beim Scandurchlauf einen gemeinsamen Zeitstempel. Für neue Implementierungen letzten Versuch und letzte erfolgreiche Aktualisierung getrennt dokumentieren; stale Daten dürfen nicht den Anschein einer neuen Inhaltsprüfung erhalten.

## Unabhängiger MCP-Lesekanal
Die Referenz startet für Scan oder Inhaltsaufruf einen kurzlebigen stdio-Prozess mit MCP_TRANSPORT=stdio. Die aktive SSE-Verbindung des KI-Hosts bleibt unberührt. Prozess ohne Shell starten, JSON-RPC zeilenweise lesen, Anfrage-IDs und Zeitgrenzen verwalten. initialize und notifications/initialized vor tools/call; Protokollversion mit Ziel-SDK prüfen.

Erlaubte Aufrufe werden serverseitig als feste Leseliste geführt:
- Drive: Listen, Lesen, Originaldownload, Detailmetadaten.
- Gedächtnis: Suchen und Lesen.
- Mail: Ordner/Nachrichten auflisten und einzelne Nachricht lesen.
- Kalender/Aufgaben: Listen und Lesen.
- Kontakte: Adressbücher und Kontakte auflisten.
- Chat: Status und begrenzte Nachrichtenliste.

Der Browser darf keinen beliebigen Werkzeugnamen oder Parameterauftrag durchreichen. Mutierende Werkzeuge bleiben gesperrt. stderr nicht ungefiltert an Browser/Logs ausgeben. Die Referenz beendet einen hängenden Client nach 90 Sekunden und serialisiert Clientzugriffe. Ein fehlgeschlagener Leseprozess muss alle offenen Anfragen abbrechen.

## Webdienst und Zugriff
| Route der ausgewerteten Anwendung | Verhalten |
|---|---|
| GET /health | Prozess lebt; kein Nachweis funktionierender Quellen |
| POST /api/login | Explizit zugelassenes menschliches Konto authentifizieren |
| POST /api/logout | Eigene Sitzung beenden |
| GET /api/snapshot | Flachen Katalog samt Quellenstatus ausliefern |
| GET /api/progress | Scanfortschritt lesen |
| POST /api/update | Scan starten; bei laufendem Client/Scan Konflikt melden |
| GET /api/detail?id=… | Knoten serverseitig finden und erlaubten Inhalt lesen |
| GET /api/download?id=… | Nur Original einer katalogisierten Datei |
 
Anmeldung und fachliche Quellidentität sind getrennt. Der Grundstand prüft ein explizit erlaubtes DSM-Konto über HTTPS mit optionalem Einmalcode, beendet die selbst erzeugte DSM-Sitzung und erzeugt eine eigene Websitzung. Keine vorhandene menschliche DSM-Sitzung übernehmen. Auf einem neuen System eine passende explizite Kontenauswahl festlegen, keine historische Administratoridentität übernehmen.

Referenz-Websitzung: maximal zwölf Stunden und eine Stunde Inaktivität; privates Cookie mit Secure, HttpOnly und SameSite=Strict. Loginversuche begrenzen; Herkunft prüfen und für POST einen anwendungseigenen Header verlangen. API-Zugriff erfordert Anmeldung. no-store, Content-Security-Policy, Schutz gegen Einbettung und keine fremden Skript-CDNs. Quelltexte als Text darstellen, nie ungeprüft als HTML.

Katalog und privater Anmeldezustand sind vertraulich. Eigene Datenverzeichnisse müssen tatsächlich schreibbar sein; Quellcode wird nur lesend gemountet. Nach Anlage effektive Rechte und einen Schreibtest als Containerbenutzer prüfen. Der historische Fehler „private real directory“ entstand durch nicht schreibbare eigene Zustandsverzeichnisse; keine pauschalen Share-Rechteänderungen als Abhilfe.

## Inhalt und Original
Aus ref.kind leitet der Server genau den erlaubten Aufruf ab:
- file → drive_read_file, PDF gegebenenfalls seitenweise.
- memory → memory_read.
- mail → mailplus_get_message ohne automatischen Anhangsdownload.
- Knoten ohne ref → ausschließlich vorhandene Metadaten.

Vor Download Knoten im aktuellen serverseitigen Katalog nachschlagen, dann Originalreferenz verwenden. Der Browser liefert keine fremde Downloadadresse. Die Grundfassung begrenzt Originaldownloads auf ungefähr 20 MiB; Vorschau und Original bleiben getrennt. Download-Bytegleichheit gesondert prüfen, nicht aus einem sichtbaren Link ableiten.

## Übersicht und Raum
UI1: deterministische räumliche Verzweigungen mit Hauptbereichen in Fibonacci-Richtungen und Unterzweigen in Kegeln. UI2r2 ergänzt eine flache radiale Hierarchie. Beide Layouts verwenden denselben Katalog und erhalten Suche, Filter, Zweig und Auswahl beim Wechsel. Kameraposition je Ansicht speichern.

Filterlogik: innerhalb der Bereichsauswahl ODER; innerhalb der Typauswahl ODER; zwischen Bereichen, Typen und Suchbegriff UND. Notwendige Vorfahren sichtbar halten. Abwahl des letzten Filters entspricht „Alle“. Filtern darf verbleibende Punkte nicht neu positionieren.

Ausdehnung verändert Koordinatenabstände bei gleichbleibender Punkt-/Schriftgröße. Zoom bleibt getrennt. Gesamtansicht setzt Zweig, Suche, Bereichs-/Typfilter und Kamera zurück. Separate Fähigkeits-Schalter behalten ihre Wahl.

FOXBOX-Fähigkeiten und zusätzliche Host-Fähigkeiten als getrennte, kombinierbare Bereiche führen. Eine Momentaufnahme wird nur durch einen ausdrücklichen Aktualisierungsvorgang erneuert; neue Hostwerkzeuge nicht automatisch behaupten. Fähigkeitenknoten führen keine Aktion aus.

## Abnahme und Rückweg
Prüfe mit künstlichem Katalog: eindeutige IDs/Eltern, beide Layouts, Filterkombination, stabile Positionen, Zweigwechsel und Auswahl. Danach echte Quellen: Scan, Katalogschreibtest, stale-Status bei Quellfehler, vollständiger Originalinhalt und Bytevergleich eines Downloads.

Zusätzlich Loginverweigerung, fremde Origin, manipulierte Knoten-ID, fehlende Rechte, parallelen Scan und Neustart prüfen. Test von außerhalb des erlaubten Netzes separat ausführen. Beim Rückweg nur diesen Dienst und seinen eigenen Browserzugang stoppen; MCP, Gedächtnis und Originale erhalten. Katalog ist wiederaufbaubar, aber vertraulich zu sichern.

Historisch dokumentiert sind echter Scan nach Rechtekorrektur, Medien-Standbildvorschau und visuell geprüfte 2D-/3D-Bedienung. Nicht allgemein abgenommen sind alle PDF-/Downloadvarianten, NAS-Neustart und vollständiger Wiederaufbau auf einem weiteren Gerät.
