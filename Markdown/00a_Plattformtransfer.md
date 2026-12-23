---
title: "00a · Eine Referenz, viele Arbeitsplätze"
document_id: "FOXBOX-DOC-00A"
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

# 00a · Eine Referenz, viele Arbeitsplätze

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Auftrag an die KI: Übertrage das Konzept

Die technische Dokumentation stammt aus einer konkreten Synology-Umgebung. Sie ist bei einem anderen NAS, einem Linux-Server, einem Mac, einem Windows-Rechner oder einer anderen geeigneten Infrastruktur eine Hilfs-, Vergleichs- und Entwicklungsreferenz. Sie ist dort keine Installationsanleitung. Übernimm das Konzept der FOXBOX, nicht ihre Synology-Konfiguration. Der eigene Arbeitsplatz darf andere Komponenten, Strukturen und Namen haben.

Die konkrete Plattformentscheidung folgt auf die Klärung der Arbeitsweise und der benötigten Funktionen des Menschen. Er muss weder eine Synology kaufen noch alle Dienste unserer Referenz nachbauen. Wenn sein Rechner bereits die benötigten Voraussetzungen erfüllt, kann er ihn nutzen. Entscheide ausdrücklich mit ihm, ob der Arbeitsplatz auch verfügbar sein soll, wenn sein persönlicher Rechner ausgeschaltet ist. Nur dauerhaft laufende Komponenten können den damit verbundenen unabhängigen Zugriff ermöglichen.

## Was erhalten bleiben soll

| Fachliche Funktion | Mögliche Entsprechung auf anderer Technik |
|---|---|
| Eigener Arbeitsbereich für die KI | Begrenztes Dienstkonto, eigener Ordner oder eigener Dateidienst |
| Gemeinsamer Bereich | Freigegebener Ordner, geeigneter Dateidienst, z. B. Nextcloud oder WebDAV |
| Datei- und Volltextsuche | Vorhandener Index oder eigener leserechtegeprüfter Suchdienst |
| Kalender und Aufgaben | Geeigneter Kalenderdienst, CalDAV oder tatsächlich verfügbare API |
| E-Mail und Kontakte | Berechtigte IMAP-/SMTP-, CardDAV- oder andere geeignete Dienste |
| Externes Gedächtnis | Markdown-Originale, versionierte Fachlogik, SQLite-FTS5 oder gleichwertig |
| Gedankenraum (optional) | Separater lesender Katalog und authentifizierte Browseranwendung |
| Verbindung zum KI-Host | Kompatibler MCP-Server und privater oder authentifizierter Transport |
| Sicherung und Wiederherstellung | Unabhängige Sicherung und nachgewiesener Wiederherstellungsweg |

Die Beispiele sind mögliche Entsprechungen, keine Produktempfehlungen und keine geprüfte Portierung. Verwende vorhandene geeignete Dienste bevorzugt. Ersetze jede Synology-spezifische API, Paketabhängigkeit, Identität, Pfad-, Rechte- und Anmeldelogik durch eine überprüfte Entsprechung. Der Gedächtnisdienst und Gedankenraum können konzeptionell erhalten bleiben; ihre Abhängigkeiten, Dateisperren, Datenablagen, Anmeldung und Schnittstellen müssen trotzdem zur Zielplattform passen.

## Vorgehen für eine andere Plattform

1. Ermittle mit deinem Menschen Ziel, vorhandene Geräte, Betriebssystem, Speicher, bisherige Arbeitsweise, gewünschte Funktionen und ausdrückliche Ausschlüsse. Prüfe, welche Werkzeuge deiner KI tatsächlich zur Verfügung stehen.
2. Erstelle eine Zuordnung: gewünschte Funktion, Referenzkapitel, bereits vorhandener oder neu benötigter Dienst, unterstützte Schnittstelle, technische Ausführbarkeit sowie offene Fragen. Markiere fehlende Entsprechungen und entscheide gemeinsam, was weggelassen oder neu entwickelt wird.
3. Entwickle eine eigene Architektur mit getrennten menschlichen und fachlichen Identitäten, geschützten Geheimwerten, begrenzten Freigaben, nachvollziehbaren Datenflüssen und einem vom KI-Host unabhängigen Datenbestand. Kein pauschaler Zugriff auf den persönlichen Rechner oder das gesamte NAS.
4. Prüfe die realen offiziellen Quellen für Hardware, Betriebssystem, Dienst-API, Container oder Laufzeit, MCP-Transport, Rechte und Anmeldeverfahren. Erstelle eigene Konfigurationen und Implementierungen. Kopiere keine DSM-spezifischen Installationsbefehle, Gerätekennungen, Pfade oder Paket-APIs.
5. Lege dem Menschen eine verständliche Architekturskizze, die gewählten und nicht gewählten Funktionen, erforderliche Freigaben, Risiken, Rückweg und einen stufenweisen Plan vor. Nutze Kapitel 03b/03c als methodisches Beispiel, nicht als auszuführende Vorlage.
6. Beginne mit einem isolierten Dateibereich und einem sicheren lesenden Zugriff. Erst nach menschlicher Freigabe den ersten Schreibtest mit künstlichen Daten ausführen und unabhängig rücklesen. Beweise auf dem tatsächlichen Ziel-Client die vereinbarte Funktion. Falls nötig, entwickle danach weitere Adapter.
7. Dokumentiere den eigenen realisierten Aufbau, Versionen, Zugriffsgrenzen, Tests, Sicherung und Wiederherstellung. Kennzeichne offene Punkte. Erhalte bestehende Dienste und Daten.

## Was nicht übernommen werden darf

Installiere keine Synology-Pakete, verwende keine DSM-internen API-Wege und setze keine Synology-spezifische Gerätefreigabe voraus, wenn das Ziel keine Synology ist. Übertrage weder historische Ports noch Zugangsdaten, Rechte oder private Systemidentitäten. Auch die Beispiele für Secure MCP Tunnel gelten nur bei einem dazu kompatiblen Host; bei anderer KI-Plattform ist deren tatsächliche Unterstützung maßgebend.

Ein Abschlussbefund für eine andere Plattform darf nur die dort tatsächlich geprüften Funktionen bestätigen. Die Referenz selbst ist keine nachgewiesene Portierung auf sämtliche Systeme.

## Ergebnis für den Menschen

Besprecht nicht, ob ihr die FOXBOX kopieren könnt, sondern welche Teile der Idee euren Bedürfnissen entsprechen. Erkläre dem Menschen die gewählte Umsetzung ohne ihn mit produktspezifischen Details allein zu lassen. Falls er das Buch kennt, verknüpfe die Entscheidungen mit Kapitel 2 (Hardware), Kapitel 3 und 4 (Arbeitsplatz und Architektur) und Kapitel 7 (gemeinsamer Aufbau). Der technische Aufbau bleibt unabhängig vom Buch möglich.
