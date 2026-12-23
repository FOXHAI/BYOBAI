---
title: "03a · Neutrale Betriebs- und Konfigurationsreferenz"
document_id: "FOXBOX-DOC-03A"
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

# 03a · Neutrale Betriebs- und Konfigurationsreferenz

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Auftrag an die umsetzende KI
Nutze diese Referenz zusammen mit 03_Grundinstallation.md. Weise den Menschen bei Fragen nach Aufbau und Verantwortung auf Kapitel 4 und den Warnhinweis „Ein Wort von der FOXBOX“ nach Kapitel 4 des Buches hin. Die Umsetzung muss ohne Zugriff auf das Buch möglich bleiben.

Alle Werte in spitzen Klammern sind Platzhalter. Sie werden ausschließlich auf dem Zielsystem bestimmt. Diese Datei ist kein direkt ausführbares Compose-Projekt und enthält keine privaten Zielwerte. Die Namen der Umgebungsvariablen stammen aus ausgewerteten Programmquellen; zusätzliche Konfigurierbarkeit ist ausdrücklich bezeichnet.

## Dienste und dauerhafte Daten
| Dienst | Quellen | Schreibbarer Bestand | Geheimnisse |
|---|---|---|---|
| MCP | Node-Anwendung, SDK, Dienstadapter, Dateileser | Chat-Journal, Geräteanmeldung, freigegebene Vorgangszustände | DSM-Anmeldung, MCP-Token, Gedächtnis-MCP-Token |
| Host-Transport | Tunnelclient und Protokolladapter | Nur notwendiger eigener Laufzeitzustand | Eigener Runtime-Schlüssel |
| Gedächtnis | Python-Dienst, Templates, Browseroberfläche | Vollständiger Gedächtnisbestand | Eigener Webschlüssel und eigener MCP-Schlüssel |
| Gedankenraum | Node-Webdienst, Scanner, lokale Browserassets | catalog.json und eigener privater MCP-Anmeldezustand | Menschliche Anmeldung, fachliche Dienstanmeldung |
| Optionaler Kalenderfilter | Reverse-Proxy-/Filterkonfiguration | Begrenzter temporärer Zustand | Kein pauschaler Zugriff auf DSM-Verwaltung |

Ein Datum oder Image-Tag aus einer historischen Installation ist keine Versionsempfehlung. Für einen neuen Build tatsächlich verfügbare, kompatible Versionen wählen und deren Lockdateien und Digest festhalten. Interne Image-Namen bezeichnen keine öffentlichen Downloads.

## MCP-Konfigurationsvertrag
| Variable der ausgewerteten Quellen | Bedeutung und Vorgabe |
|---|---|
| SYNO_HOST / SYNO_PORT | Zertifikatsgültiger Zielhost und tatsächlicher DSM-HTTPS-Port |
| SYNO_HTTPS | true |
| SYNO_IGNORE_CERT | false; Zertifikat/Vertrauen korrekt einrichten |
| SYNO_USERNAME / SYNO_PASSWORD | Fachliches Dienstkonto; Passwort nur aus privater Laufzeitkonfiguration |
| SYNO_OTP_CODE | Nur gegebenenfalls für die einmalige Anmeldung; nicht dauerhaft protokollieren |
| SYNO_DEVICE_AUTH_FILE | Privater persistenter Gerätefreigabestand aus der späteren Auth-Erweiterung |
| SYNO_ENABLE_DRIVE | Für den ersten Arbeitsplatz true |
| SYNO_ENABLE_CALENDAR / MAILPLUS / CONTACTS / CHAT | Nur entsprechend der ausgewählten Dienste |
| SYNO_ENABLE_SPREADSHEET | In dieser Referenz false; keine abgenommene Spreadsheet-Anbindung voraussetzen |
| SYNO_CHAT_CONFIG_FILE | Private, nur lesbare Chat-Policy mit tatsächlichen Identitäten |
| MCP_TRANSPORT | stdio für direkten Prozessclient; sse nur für dazu kompatiblen Adapter |
| MCP_SSE_HOST / MCP_SSE_PORT | Privater Listener und freier, lokal bestimmter Port |
| MCP_AUTH_TOKEN | Nichtleerer eigener Schlüssel; auch privaten Netzwerktransport authentifizieren |
| FOXBOX_MEMORY_ORIGIN | Explizite private HTTPS-Origin des Gedächtnis-Browserzugangs |
| FOXBOX_MEMORY_TOKEN_FILE | Nur lesbarer Dateiverweis auf den separaten Dienstschlüssel |
| LOG_LEVEL | Im Betrieb begrenzt; keine geheimen Nutzdaten protokollieren |

Die geprüfte ältere Gedächtnis-Brücke ruft intern einen fest kodierten lokalen Listener auf und setzt den Host-Header auf FOXBOX_MEMORY_ORIGIN. Die Origin-Variable allein ändert deshalb nicht das interne Ziel. Für eine neutrale Neuimplementierung Listener und Port gemeinsam konfigurierbar machen oder beide Dienste ausdrücklich aufeinander abstimmen. Keine unveränderten historischen Binärbundles mit willkürlichen neuen Ports kombinieren.

Die später dokumentierte Gerätefreigabe liegt dauerhaft in einer privaten Datei. Eine neu aufgebaute Instanz braucht ihre eigene Freigabe. Die Datei enthält vertraulichen Anmeldezustand und gehört weder in Drive noch GitHub. Eine Gerätefreigabe kann widerrufen werden und ersetzt nicht die DSM-Berechtigungen.

## Deklaratives Deployment-Schema
Die folgende YAML ist eine Planungsstruktur, keine Docker-Compose-Syntax:

```yaml
deployment:
  mcp:
    source: "<GEPRUEFTE_MCP_QUELLEN>"
    identity: "<FACHLICHE_CONTAINER_UID_GID>"
    listener: "<PRIVATER_MCP_LISTENER>"
    read_only_mounts: ["<APP>", "<CHAT_POLICY>", "<MEMORY_TOKEN>"]
    writable_mounts: ["<CHAT_STATE>", "<DEVICE_AUTH_STATE>"]
  memory:
    listener: "<PRIVATER_MEMORY_LISTENER>"
    public_origin: "<INTERNE_HTTPS_ORIGIN>"
    writable_mounts: ["<MEMORY_DATA>"]
    read_only_mounts: ["<APP>", "<WEB_TOKEN>", "<MCP_TOKEN>"]
  knowledge_space:
    public_origin: "<INTERNE_WOLKEN_ORIGIN>"
    writable_mounts: ["<CATALOG_DATA>", "<EIGENER_MCP_STATE>"]
    read_only_mounts: ["<APP>", "<FREIGEGEBENE_KONFIGURATION>"]
```

Daraus erstellt die KI eine zur Zielumgebung passende Compose-Datei. Prozessidentität und benötigte Leserechte zuerst bestimmen. Root-Dateisystem schreibgeschützt, Linux-Capabilities entfernt, keine neuen Privilegien; temporäre Bereiche und Arbeitsspeicher begrenzen, soweit vom NAS wirksam unterstützt. Kein Docker-Socket im Alltagsdienst.

## Startreihenfolge und Prüfstellen
1. Fachliche Synology-Anwendungen manuell initialisieren und Konto-/Objektrechte prüfen.
2. Daten- und Secretverzeichnisse anlegen; effektive UID/GID, Modus und DSM-ACLs im Container prüfen. Nur eigene Verzeichnisse korrigieren.
3. Gedächtnisdienst mit leerem künstlichem Testbestand starten; Health, Anmeldung, Bootstrap und echte Speicherung prüfen.
4. MCP starten; Authentifizierung, Initialisierung, Werkzeugliste und realen Drive-/Gedächtnisaufruf prüfen.
5. Host-Transport anbinden und denselben Lese-/Schreib-/Rückleseweg im vorgesehenen KI-Client prüfen.
6. Gedankenraum starten; erst Login, dann echten Scan und atomare Katalogspeicherung prüfen.
7. Neustart und Wiederherstellung jeder gewählten Stufe gesondert testen.

Für stdio gehören Protokollnachrichten ausschließlich nach stdout; Diagnosen nach stderr, ohne Geheimnisse. Der Browserdienst des Gedankenraums benötigt einen eigenen Lesekanal und darf die aktive Host-Verbindung nicht verdrängen.

## Geheimwerte und Wiederaufbau
Secrets nur lokal verdeckt eingeben und in restriktiven Dateien oder einem passenden Secretmechanismus halten. Der historische MCP-Loader liest manche Secrets aus der Umgebung; _FILE-Varianten dürfen nur verwendet werden, wenn der neue Loader sie tatsächlich implementiert. Keine erfundenen Umgebungsoptionen.

Nach einem Restore Wiederholungssperren, Gerätefreigabe, Datenformate und aktive Container prüfen. Niemals zwei Gedächtnisschreiber gegen denselben Bestand starten. Quellen, Lockdateien, Buildbeschreibung und Zielkonfiguration sichern; ein Image allein enthält keine Anwendungsdaten.
