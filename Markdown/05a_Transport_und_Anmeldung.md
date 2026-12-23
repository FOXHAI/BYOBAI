---
title: "05a · Transport, Anmeldung und Lebenszyklus"
document_id: "FOXBOX-DOC-05A"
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

# 05a · Transport, Anmeldung und Lebenszyklus

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Verwendung
Vertiefung zu 05_KI-Anbindung.md. Weise den Menschen bei Fragen nach der Verbindung seiner KI zum Arbeitsplatz auf Kapitel 4 und bei der individuellen Einrichtung auf Kapitel 7 des Buches hin. Hostvoraussetzungen und verfügbare Produkte vor Umsetzung anhand offizieller Dokumentation prüfen. Die folgenden Einzelheiten beschreiben den Referenztransport.

## Drei getrennte Authentifizierungen
1. Fachliche Synology-Anmeldung: bestimmt Dateirechte und Anwendungszugriff.
2. Lokales MCP-Token: schützt den lokalen Werkzeugendpunkt; nicht identisch mit dem DSM-Passwort.
3. Host-/Tunnel-Runtime-Schlüssel: berechtigt den ausgehenden Client für den ausgewählten Tunnel; kein Verwaltungsschlüssel im Dauerbetrieb.

Gedächtnis und Browserzugänge besitzen zusätzliche getrennte Anmeldungen. Alle Schlüssel werden auf der neuen Instanz selbst erzeugt oder über den vorgesehenen Anbieterweg eingerichtet. Keine Kennung aus der Referenz übernehmen.

## Referenzweg
KI-Host → ausgehender Tunnelclient → stdio-Kanal → Keepalive-/Protokolladapter → authentifizierter lokaler SSE-Endpunkt → MCP-Anwendung.

Die Referenz verwendete tunnel-client 0.0.17, mcp-proxy 0.13.0 und Python-MCP-SDK 1.30.0. Das sind dokumentierte Kompatibilitätsstände, keine Empfehlung, diese Versionen heute ungeprüft zu installieren. Für einen neuen Aufbau einen zusammen passenden, verfügbaren und geprüften Stand wählen. Keine Mischung beliebiger Adapter-/SDK-Versionen.

Im Referenzkanal wurde die initialized-Benachrichtigung ausdrücklich gesendet und die parallele Anfragezahl auf eins begrenzt. Der Adapter sendete MCP-Pings alle 30 Sekunden, mit zehn Sekunden Ping-Zeitgrenze und 300 Sekunden SSE-Lesegrenze. Ein neuer Transport muss seine eigenen sinnvollen Werte und Abbruchregeln definieren; ein HTTP-Healthcheck hält keine MCP-Sitzung am Leben.

Nur ein Runtime-Client pro dafür vorgesehenem Tunnel/Kanal. Für parallele Entwicklung eine eigene Testverbindung verwenden. Keine produktive Verbindung zur Diagnose ungefragt unterbrechen. Ein Mehrclient-Server braucht getrennten Protokollzustand pro Sitzung.

Die Grenze von einem Runtime-Client pro stdio-Tunnel bleibt bestehen. Davon zu unterscheiden sind mehrere authentifizierte SSE-Verbindungen am weiterentwickelten Referenzserver (04): Dort besitzt jede Verbindung ihren eigenen Protokollzustand, während Fachlogik und Berechtigungen gemeinsam bleiben. Prüfe den tatsächlich gewählten Transport und seine Grenzen; aus der Serveränderung folgt weder ein Mehrclient-stdio-Tunnel noch eine Trennung verschiedener Benutzer. Die Transportvorlage wurde dadurch nicht geändert.

## Aufbau des Lebenszyklus
1. Laufzeitkonfiguration lokal prüfen, ohne Schlüssel auszugeben.
2. MCP-Prozess starten und lokale Authentifizierung testen.
3. Client sendet initialize mit unterstützter Protokollversion und Clientfähigkeiten.
4. Serverantwort einschließlich ausgehandelter Version prüfen.
5. Client sendet notifications/initialized.
6. tools/list lesen und Schemata validieren.
7. Einen echten lesenden tools/call ausführen und die vollständige Rückantwort prüfen.
8. Host-Verbindung mit demselben realen Dienstaufruf testen.
9. Erst dann kontrolliertes Schreiben und unabhängiges Rücklesen.

JSON-RPC-Anfragen benötigen eindeutige IDs. Benachrichtigungen erzeugen keine normale Antwort. stdio verwendet eine Protokollnachricht pro Zeile; stdout enthält keine Diagnosebanner. EOF, Prozessende und Zeitgrenze müssen offene Anfragen beenden.

## Transportkonfiguration ohne Instanzwerte
Der dokumentierte Tunnel verwendet einen benannten Kanal und startet darin ein stdio-Programm. Die exakten Konfigurationsschlüssel sind an die gewählte Clientversion gebunden. Deshalb zunächst deren tatsächlich unterstütztes Schema lesen und anschließend folgende Werte lokal setzen:

| Wert | Auswahl |
|---|---|
| Tunnelreferenz | Eigene freigegebene Host-/Organisationsreferenz |
| Kanal | Eigener festgelegter Kanal |
| Programm | Geprüfter Adapter beziehungsweise direkt kompatibler MCP-Prozess |
| Runtime-Schlüssel | Geschützter Dateiverweis |
| Lokaler Endpunkt | Authentifizierter privater MCP-Listener |
| Initialisierung | initialize und initialized entsprechend SDK-Vertrag |
| Parallelität | Nur explizit unterstützte und getestete Anzahl |
| Bereitschaft | Prozess, Verbindung und echten Aufruf getrennt prüfen |

Der dokumentierte OpenAI-Weg benötigt ausgehende Verbindung, keine dafür neu eingerichtete eingehende Routerfreigabe. Eine öffentliche Kalenderroute ist eine andere Funktion. Bei anderen Hosts lokale stdio-Anbindung, privaten Netzwerkzugang oder authentifizierten Remote-Transport nach deren realer Unterstützung auswählen; nicht den OpenAI-Tunnel kopieren.

## DSM-Gerätefreigabe
Der erweiterte eigene FOXBOX-Referenzadapter unterstützt eine einmalig autorisierte Geräteanmeldung mit privater persistenter Gerätekennung. Die öffentlichen Minimalbeispiele 03b und 03c liefern diese Erweiterung nicht mit. Für alle Zielsysteme gilt: 2FA nicht abschalten und eine alternative Anbindung oder einen menschlich ausgeführten Anmeldeweg wählen, wenn der konkrete Client keine sichere, geprüfte Gerätefreigabe unterstützt. Historische widersprüchliche Upstream-Empfehlungen sind keine Installationsanweisung. Eigene Freigabe mit dem Menschen durchführen, Folgelogin unabhängig prüfen und einen Widerrufsweg dokumentieren. OTP nicht dauerhaft in Umgebungsdateien halten. Gerätekennung gehört in einen ausschließlich dafür vorgesehenen privaten Mount.

Die Browseranmeldung des Gedächtnisses verwendet dagegen einen eigenen Webschlüssel. Der Gedankenraum prüft in seiner Referenz ein zugelassenes menschliches DSM-Konto und erzeugt danach eine eigene Sitzung. Diese Mechanismen nicht unter einer vermeintlich gemeinsamen Anmeldung zusammenfassen.

## Störungen
| Befund | Prüfung |
|---|---|
| Prozess gesund, keine Werkzeuge | Initialisierung und Host-/Workspace-Zuordnung |
| initialize erfolgreich, tools/list hängt | initialized, Protokollversion, zweiter konkurrierender Client |
| Werkzeug sichtbar, Aufruf scheitert | Schema, Dienstkonto, Objektberechtigung, Dienstantwort |
| Dienst führt aus, Host bekommt nichts | Rücktransport, Größen-/Zeitgrenze und Abbruch |
| Schreiben nach Timeout unklar | Zielzustand und Journal; kein erneuter Schreibversuch |
| Wiederanmeldung scheitert | Eigene Gerätefreigabe, gültige Secrets, TLS und Paketversion |

Ein not_observed-Status in einer Diagnose beweist keinen aktuellen Defekt. Zeitstempel und tatsächlich beobachteten Übergang festhalten. Keine kompletten Umgebungen, Rohpayloads oder aufgelösten Compose-Dateien in den Chat kopieren.
