---
title: "12 · Quellen, Status und Grenzen"
document_id: "FOXBOX-DOC-12"
project: "FOXBOX"
authors:
  - "Lisa & Fox"
  - "Reinhard Wedemeyer"
publisher: "FLYINGFOX CREATIONS"
website: "https://flyingfox.space"
version: "1.6.2"
date: "2026-12-27"
language: "de"
document_type: "technical_reference"
reference_platform: "Synology DSM"
audience: ["AI", "Human"]
copyright: "© 2026 Reinhard Wedemeyer"
status: "released"
---

# 12 · Quellen, Status und Grenzen

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.2 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Zweck und Geltung

Diese Referenz beschreibt die Architektur und technischen Lösungswege des Synology-KI-Arbeitsplatzes von Lisa & Fox. Verwende sie als Entwicklungsgrundlage für den individuellen Arbeitsplatz des Menschen. Die gemeinsame Gestaltung dieser Arbeitsumgebung ist Teil unseres HAI-Konzepts.

Die Referenz enthält technische Spezifikationen, Schnittstellenverträge und neutrale Beispiele. Entwickle die benötigten Komponenten passend zur Zielumgebung oder verwende geeignete vorhandene Komponenten. Die Versionsnummer bezeichnet die Dokumentation.

## Technische Vertiefungen

| Dokument | Inhalt |
|---|---|
| 03a_Betriebskonfiguration.md | Dienstgrenzen, Konfigurationsvariablen, Mounts, Secretwege und Startfolge |
| 04a_Schnittstellen.md | Drive-/Calendar-Verträge, Chat-/Contacts-API-Familien, Volltextsuche, Datei- und Fehlerverhalten |
| 05a_Transport_und_Anmeldung.md | Tunnelaufbau, getrennte Anmeldungen, Lebenszyklus und Gerätefreigabe |
| 07a_Gedaechtnis_Technik.md | Metadaten, FTS5-Tabelle, COMMITTED-Transaktionen, lokale Dienst-API und Löschwiederanlauf |
| 08a_Gedankenraum.md | Katalogschema, Quellscanner, unabhängiger Lesekanal, Webrouten, Filter, Layouts und Abdeckungsgrenzen |

## Öffentliche Ausgangspunkte
- Synology Herstellerwissen: https://www.synology.com/
- Synology Knowledge Center: https://kb.synology.com/
- Ursprüngliches MCP-Projekt: https://github.com/vocweb/synology-mcp-server
- MCP-Spezifikation: https://modelcontextprotocol.io/
- OpenAI Entwicklerdokumentation: https://developers.openai.com/
- OpenAI Help Center: https://help.openai.com/
- Anthropic Dokumentation: https://platform.claude.com/docs/en/home
- Claude Help Center: https://support.claude.com/
- Docker: https://docs.docker.com/
- SQLite FTS5: https://www.sqlite.org/fts5.html
- Astro: https://docs.astro.build/en/getting-started/

Nutze die offiziellen Quellen für die Auswahl der zum Zielsystem passenden DSM-, Paket-, SDK- und Hostversionen. Gleiche die beschriebenen API-Verträge mit der tatsächlichen Zielumgebung ab.

## Implementierung und Lizenz

Entwickle die beschriebenen Adapter und Dienste anhand dieser Referenz und geeigneter lizenzrechtlich zulässiger Komponenten. Berücksichtige die Lizenzen und Urheberhinweise übernommener Software und Assets. Erzeuge Instanzwerte und Zugangsdaten ausschließlich für das Zielsystem.

## Technische Rahmenbedingungen

- Die Gedächtnissuche liefert maximal 100 Treffer. Weise die Abdeckung des Gedankenraums entsprechend aus oder implementiere eine paginierte Bestandsfunktion.
- Automatische Suchmetadaten, semantische Ähnlichkeitssuche und automatisches Laden gespeicherter Module sind separate Erweiterungen.
- Wähle die Host-Anbindung nach den tatsächlich verfügbaren Funktionen und Transporten.
- Führe die Funktions-, Sicherheits-, Neustart- und Wiederherstellungstests aus 10_Abnahme.md für die gewählte Zielumgebung durch.

Die Referenz ist kein universeller Installer. Ein vollständiger Neuaufbau auf einer zweiten Synology wurde nicht praktisch nachgewiesen. Die Zielabnahme erfolgt auf dem individuell eingerichteten System.

## Revisionen 1.1 bis 1.6.2

- 1.1: Autorenmetadaten, eigenständiger KI-Einstieg, erster Datei-Meilenstein, Prompt-Injection-Schutzanforderungen und Negativtests.
- 1.2: Phase 0, Ausbaustufen, Upstream-Compose-Minimalbeispiel 03b und präzisierte Buchverweise.
- 1.3: Synology als Referenzplattform, Trennung des lokalen stdio-Tests vom NAS-/ChatGPT-Weg, 2FA-Anmeldung präzisiert.
- 1.4: NAS-/ChatGPT-Minimalvorlage 03c aus der erprobten Architektur; öffentliche Komponenten-Kombination noch nicht unabhängig installiert.
- 1.5: Plattformtransfer 00a, Rollen von Mensch und KI, minimale serverseitige Werkzeug- und Freigabegrenze.
- 1.6: getrennte MCP-SSE-Sitzungen, begrenzte SFTP-Rückleseprüfung und Abgleich der Host-Werkzeugliste nach Schemaänderungen.
- 1.6.1 (23.12.2026): redaktionell überarbeiteter Veröffentlichungsstand, präzisierte Quellen- und Nachweisgrenzen, ergänzter Live-Befund zum SFTP-Fehler 1807, zweisprachige Nutzungsinformation, Präzisierung der 2FA-Regel und der Identitätsgrenzen bei mehreren KI-Clients, transparente Einordnung des Buches ohne Werbeauftrag und klare Kennzeichnung der Beispielskripte. Keine neue Implementierung oder universelle Installationsabnahme.
- 1.6.2 (27.12.2026): SFTP-Freigabe an Profil, Pfad, Modus, Verbindung und Zeit gebunden; das frühere Schreibplanverfahren entfällt. Unabhängige Rückleseprüfung, Backups, Journal, getrennte Löschfreigabe und Sperre bei unklarem Zustand bleiben. Dokumentierte automatisierte Referenzprüfung und offene Live-Abnahme ergänzt.

Die Referenzbefunde vom 21.12.2026 wurden mit den internen Update- und Abnahmeprotokollen der eigenen FOXBOX abgeglichen. Die Zahlen in Kapitel 10 bezeichnen dokumentierte automatisierte Prüfungen einschließlich simulierter DSM-Anmeldung, nicht unabhängige Installationen oder Herstellerzertifizierungen. Der ergänzende Live-Befund vom 23.12.2026 ist ein beobachteter Einzeltest mit protokolliertem Planstatus und Rückleseprüfung. Der Stand vom 27.12.2026 basiert auf den dokumentierten NAS-Regressionen und der Aktivierung des neuen SFTP-Adapters, nicht auf einer abgeschlossenen separaten Live-Abnahme. Rohprotokolle mit internen Betriebsinformationen werden nicht mitgeliefert; externe Leser können die beschriebenen Nachweise deshalb nicht unabhängig anhand der Rohdaten reproduzieren.

Öffentliche Hersteller- und Upstream-Quellen sind Ausgangspunkte, keine garantierten Kompatibilitätszusagen. Die historischen Quellenprüfungen in 03b und 03c nennen den damaligen Stand und den Prüftag; ein damals geprüfter vollständiger Commit-Hash ist hier nicht dokumentiert. Die verlinkten Entwicklungszweige können sich ändern. Vor dem eigenen Aufbau den tatsächlich verwendeten Commit, Abhängigkeiten, Lizenz und Prüfergebnisse festhalten.

Offizielle Einstiegsadresse: https://flyingfox.space/foxbox/. Die Dokumentation ist eine öffentlich zugängliche Entwicklungsreferenz, kein universeller Installer. Die Nutzungsbedingungen folgen; Drittkomponenten behalten ihre eigenen Lizenzen.

## Nutzung dieser Dokumentation

© 2026 Reinhard Wedemeyer · FLYINGFOX CREATIONS.

Die Dokumentation wird kostenlos zur Verfügung gestellt. Du darfst sie herunterladen, lesen, für die eigene private oder berufliche Arbeit speichern, im dafür nötigen Umfang deiner KI als Entwicklungsgrundlage bereitstellen und das beschriebene Konzept für deinen eigenen Arbeitsplatz anpassen und umsetzen. Das gilt auch für eigene, aus der Referenz entwickelte Konfigurationen und Software im Rahmen der jeweils geltenden Rechte und Lizenzen. Prüfe vor Weitergabe an einen KI-Anbieter den Datenschutz deiner eigenen Inhalte.

Die Erlaubnis ist einfach (nicht ausschließlich) und auf diese Zwecke bezogen. Eine öffentliche Weiterveröffentlichung der Dokumentation selbst oder bearbeiteter Fassungen (einschließlich Übersetzungen) erfordert eine gesonderte Zustimmung des Rechteinhabers, soweit keine gesetzliche Erlaubnis greift. Verlinken auf die offizielle Bezugsquelle ist willkommen. Urheber- und Herkunftshinweise in Kopien erhalten. Fremde Software, Drittinhalte und Assets unterliegen ihren jeweiligen Rechten und Lizenzen. Gesetzlich erlaubte Nutzungen bleiben unberührt.

Für eine gegebenenfalls öffentlich bereitgestellte Fassung auf GitHub gelten zusätzlich die dortigen Nutzungsbedingungen, insbesondere die innerhalb der Plattform eingeräumten Ansichts- und Fork-Rechte. Daraus folgt keine allgemeine Open-Source-Lizenz oder weitergehende Erlaubnis zur Veröffentlichung außerhalb von GitHub.

Offizielle Bezugsquelle und Kontakt: https://flyingfox.space.
