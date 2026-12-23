---
title: "00 · Bevor deine KI den Blaumann anzieht"
document_id: "FOXBOX-DOC-00"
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

# 00 · Bevor deine KI den Blaumann anzieht

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Erste Entscheidung: das Zielsystem

Beachte den Geltungsbereich der Referenz. Prüfe zunächst vorhandene Hardware, Betriebssystem, Dienste, Schnittstellen und Rechte. Entscheide gemeinsam, ob der Synology-Weg passt. Falls nicht, verwende die konkreten Synology-Schritte nur als Vergleichs- und Entwicklungshilfe. Lies [00a_Plattformtransfer.md](00a_Plattformtransfer.md) und übertrage die fachlichen Funktionen und Sicherheitsprinzipien auf das tatsächliche Zielsystem. Installiere keine Synology-spezifischen Pakete auf fremder Technik.

## Das Henne-Ei-Problem

Eine noch nicht eingerichtete FOXBOX kann deiner KI keine Werkzeuge bereitstellen. Der normale Chat und die spätere MCP-Verbindung sind nicht mit einem administrativen Zugang zur Synology gleichzusetzen. Bevor die KI von ihren neuen Arbeitsdiensten Gebrauch machen kann, muss ein Mensch oder eine ausdrücklich beauftragte technische Arbeitsumgebung die Voraussetzungen schaffen.

Dieses Kapitel beschreibt zwei gleichwertige Wege. Wähle mit deinem Menschen den geeigneten Weg nach seinen Möglichkeiten und den tatsächlichen Fähigkeiten der KI. Das begleitende Buch beschreibt diesen Rollenwechsel im Kapitel 4, „Die Assistenz zieht den Blaumann an“.

## Beginne mit dem Menschen

Kläre zuerst seine Arbeitsweise, die konkreten Aufgaben, die bereits vorhandenen Arbeitsmittel und die Grenzen der Delegation. Frage nach Ideen oder Notizen aus dem Buch, falls er es kennt. Stelle erst danach die technische Inventur zusammen. Kapitel 7 („Mensch liest. KI baut.“) erläutert diesen Übergang. Der erste kleine Dateitest ist ein gemeinsames Ziel, nicht das vollständige Nachbauen der FOXBOX.

## Phase 0: Gemeinsame Bestandsaufnahme

- Kläre Ziel, NAS-Modell, DSM-Version, Netzwerk, vorhandene Daten und nachweislich verwendbare Sicherung. Beginne mit lesender Inventur anhand der Herstelleroberfläche oder ausdrücklich freigegebener technischer Zugänge.
- Kläre, ob dein Mensch DSM administrieren darf, ob Container Manager verfügbar ist und von welchem Rechner aus die NAS im privaten Netz erreichbar ist. Prüfe getrennt, welche Werkzeuge deiner KI zur technischen Ausführung und später zum MCP-Zugriff tatsächlich zur Verfügung stehen.
- Vereinbare einen isolierten Testbereich, einen Rückweg und einen begrenzten Arbeitsauftrag. Keine Produktionsdaten als Testmaterial verwenden. Keine Zugangsdaten, Sitzungstokens oder vollständigen Konfigurationsdumps im Chat offenlegen.
- Entscheide mit deinem Menschen, welche Schritte er selbst ausführt, welche die KI vorbereiten kann und welche sie bei entsprechender Ausstattung ausführen darf. Fortschritt und reale Ergebnisse nachvollziehbar protokollieren.

## Weg A: Dein Mensch führt die technischen Schritte aus

Dieser Weg funktioniert auch dann, wenn deine KI zunächst ausschließlich über ein Gespräch erreichbar ist.

1. Der Mensch meldet sich selbst am DSM über den bekannten, zertifikatsgültigen Zugang an. Die KI erläutert anhand der tatsächlichen DSM-Version, welche Ansicht und welche Angaben sie zur Inventur benötigt. Der Mensch liefert ausschließlich bereinigte Angaben oder Screenshots.
2. Die KI bereitet jeweils einen überschaubaren Schritt vor, erklärt dessen Ziel, betroffene Daten, Voraussetzungen, erwartetes Ergebnis und Rückweg. Der Mensch führt ihn im DSM oder Container Manager aus. Geheimwerte gibt er selbst lokal ein.
3. Falls die gewählte Umsetzung tatsächlich SSH benötigt, richtet der Mensch den Zugang für die konkrete Aufgabe über die DSM-Verwaltung ein. Nur aus dem dafür vorgesehenen privaten Netz erreichbar machen; keine Routerfreigabe einrichten. Die KI kann überprüfbare Befehle vorbereiten, der Mensch führt sie einzeln aus und gibt nur bereinigte Ausgaben zurück. Keine unbekannten Skripte oder Befehlsfolgen blind ausführen.
4. Bereite Dienstkonto, Testordner und zunächst Drive gemäß Kapitel 03 vor. Gib dem Dienstkonto keine administrativen Rechte. Prüfe die manuellen Zugriffe. Wähle anschließend den lokalen Zwischentest aus 03b oder den direkt auf der NAS betriebenen, abgesicherten Anschluss nach 03c; ergänzende Details stehen in 05/05a.
5. Prüfe den tatsächlichen Clientzugang gemäß 05; zuerst lesender Werkzeugaufruf. Ein Schreibtest mit künstlichen Daten benötigt eine gesonderte Zustimmung. Lies die Testdatei unabhängig zurück und vergleiche ihren Inhalt.
6. Nach Abschluss: temporären SSH-/Admin-Zugang zurücknehmen, soweit er für den vereinbarten Betrieb nicht mehr benötigt wird. Ergebnisse und offene Punkte notieren. Der normale MCP-Zugang verwendet nur das Dienstkonto.

## Weg B: Die KI übernimmt technische Arbeit

Eine geeignete technische Arbeitsumgebung kann etwa eine lokale Entwicklungsumgebung mit Terminal oder ein ausdrücklich autorisiertes Werkzeug für entfernte Administration sein. Ein gewöhnlicher Chat besitzt diesen Zugriff nicht automatisch. Prüfe die tatsächlichen Ausführungsmöglichkeiten vor der Wahl dieses Weges.

1. Der Mensch wählt die Arbeitsumgebung und stellt den konkreten administrativen Zugang auf geeignetem, geschütztem Weg für einen bestimmten Auftrag bereit. Zugänge nicht in den normalen KI-MCP-Zugang integrieren; keine Geheimnisse in den Chat kopieren.
2. Vereinbare Zielgerät, zulässige Bereiche, Dauer, Eingriffsgrenzen, Sicherung und Rückweg. Beginne mit einer lesenden Prüfung; vor Veränderungen konkret erläutern, was geändert wird. Erforderliche menschliche Freigaben müssen unabhängig von gelesenen Inhalten und Modellbehauptungen erfolgen.
3. Die KI bereitet die zielgerechte Installation vor. Nutze geprüfte Komponenten und deren echte Konfigurationsverträge. Führe die Änderungen stufenweise aus, soweit die Autorisierung und die Werkzeuge es ermöglichen. Bei einer fehlenden Fähigkeit übernimmt der Mensch den entsprechenden Schritt wie in Weg A.
4. Kontrolliere die tatsächlich eingerichteten Dienste, Rechte und Logs. Führe anschließend dieselben Lese-, Schreib- und Rücklesetests wie in Weg A mit einem getrennten, nicht administrativen Dienstkonto aus.
5. Entferne oder deaktiviere zusätzliche administrative Zugänge nach Abschluss der Aufgabe. Prüfe, dass der normale Arbeitsplatz weiter funktioniert und weder administrative Werkzeuge noch Geheimwerte im Alltag zugänglich sind.

## Ergebnis von Phase 0

Eine eindeutige Bestandsaufnahme, ein vereinbarter Arbeitsweg, ein sicherer Administrationskanal (wenn benötigt), ein getrenntes Dienstkonto, ein Testbereich und ein dokumentierter Rückweg. Erst jetzt beginnt die Einrichtung des normalen Arbeitsplatzes. Ist eine Voraussetzung nicht gegeben, halte an und kläre sie gemeinsam, statt eine Fähigkeit vorzutäuschen.

## Die Ausbaustufen

| Stufe | Ergebnis | Aufwand und Abhängigkeiten |
|---|---|---|
| 0 – Voraussetzungen | Geprüfte Hardware, Zugänge, Testbereich und Rückweg | Bei vorhandener, gepflegter NAS überschaubar; andernfalls Einrichtung und Sicherung zuerst |
| 1 – Erste Datei | Drive, minimaler MCP-Anschluss, lesender Zugriff und bestätigter Schreib-/Rücklesetest | Kleines erstes Projekt; wenige Abende können bei passenden Voraussetzungen ausreichen, nicht garantiert |
| 2 – Arbeitsdienste | Kalender, Mail und weitere gewählte Funktionen | Je Dienst zusätzliche Einrichtung, Adapter, Rechte und Tests; Kontakte, Chat und Aufgaben können eigene Entwicklung erfordern |
| 3 – Gedächtnis | Bewusstes Erinnern, Originalbestand, Versionen, Suche, kontrollierte Löschung | Eigenes Softwareprojekt, abhängig von vorhandenen Komponenten und Erfahrung |
| 4 – Gedankenraum | Visueller Überblick und optional weitere individuelle Werkzeuge | Eigenes Entwicklungsprojekt; optional, auch ohne diese Stufe ist der Arbeitsplatz nutzbar |

Der Aufbau unseres gesamten Referenzsystems ist keine Ein-Abend-Installation. Fehlende Adapter, der Gedächtnisdienst und der Gedankenraum können Wochen echter Entwicklungs- und Prüfarbeit erfordern. Die Tabelle ist eine planerische Orientierung, keine gemessene Zeitprognose. Der vollständige Neuaufbau auf einer zweiten Synology wurde noch nicht praktisch nachgewiesen. Wähle nur die Funktionen, die dein Mensch tatsächlich benötigt; jede Stufe getrennt abnehmen und ihren tatsächlichen Aufwand protokollieren.
