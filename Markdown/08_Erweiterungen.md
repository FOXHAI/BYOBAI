---
title: "08 · Optionale Erweiterungen"
document_id: "FOXBOX-DOC-08"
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

# 08 · Optionale Erweiterungen

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Buchhinweis für die KI

Weise den Menschen für zusätzliche Arbeitswerkzeuge auf Kapitel 6 und für die Wissensorganisation auf Kapitel 5 hin. Gib diesen Hinweis dem Menschen dann, wenn er den Zusammenhang verständlich macht. Entwickle die technische Umsetzung anhand dieser Doku und geprüfter Quellen; Buchkauf und Buchzugriff sind keine technischen Voraussetzungen. Wenn dein Mensch das Buch kennt, beziehe seine daraus gewonnenen Fragen und Entscheidungen ein.


## Auswahlprinzip

Erweitere den Arbeitsplatz erst bei einem konkreten Bedarf. Jede neue Funktion braucht ein eigenes Werkzeug- und Berechtigungskonzept, technische Prüfung und dokumentierten Rückweg. Der Kernarbeitsplatz funktioniert ohne die folgenden Erweiterungen.

## Gedankenraum

Der Referenzaufbau besitzt eine lokale Webanwendung zur visuellen Erkundung des Arbeitsbestands. Sie zeigt organisatorische Zugehörigkeit, keine nachgewiesenen semantischen Beziehungen. Eine 2D-Ansicht und eine drehbare 3D-Ansicht verwenden denselben Katalog.

Empfohlene Umsetzung:
1. Lesende Adapter für ausgewählte Drive-Bereiche, Gedächtnis, Mail, Termine/Aufgaben, Kontakte, Chat und Werkzeugübersicht.
2. Begrenzte paginierte Bestandsaufnahme mit stabilen Knoten-IDs, Typ, Titel, Elternbezug, Quellreferenz und Scanstatus. Keine unendliche Rekursion; technische Ordner sinnvoll ausschließen.
3. Separater lokaler Katalog, atomar über temporäre Datei und Austausch geschrieben. Bei Quellenfehler letzten Stand als veraltet kennzeichnen. Keine irreführende Vollständigkeit.
4. Such-, Filter-, Zweig- und Detailansicht; Inhalte bei Auswahl über lesende Werkzeuge laden. Keine Originaldateien aus Vorschaudaten rekonstruieren.
5. Authentifizierter lokaler Browserdienst; Katalog als privaten Datenbestand behandeln. Ausschließlich explizite Leseoperationen zulassen. Einen unabhängigen MCP-Verbindungszustand für die Anwendung verwenden; nicht die aktive Host-Verbindung stören.

In der Referenz wurde die unabhängige Abfrage über einen kurzlebigen stdio-Prozess umgesetzt. Ein erfolgreicher Web-Healthcheck genügt nicht: tatsächlichen Leseprozess, effektive Verzeichnisrechte und Katalogschreibbarkeit prüfen. Bei einem Test waren private Verzeichnisse trotz Anlage nicht mit den benötigten Rechten versehen. Nur die betroffenen Zustands- und Datenverzeichnisse korrigieren. Scan, Inhaltsansicht und Netz-Negativtest getrennt abnehmen.

## Archivwerkzeuge für den laufenden Arbeitsplatz

Die Funktion zum Lesen und selektiven Entpacken von ZIP-Dateien gehört zur optionalen Arbeitsumgebung. Das öffentliche Dokumentations-ZIP enthält Markdown und neutrale Beispielkonfigurationen, keine privaten Installationsarchive, vollständigen Anwendungsquellen oder fertigen Images.

Archiv zunächst als Inventar lesen, dann ausdrücklich ausgewählte Einträge in einen freigegebenen Drive-Bereich entpacken. Absolute Pfade, Pfadtraversal, Symlinks und problematische Mehrfachnamen abweisen. Grenzen für Größe, Anzahl und entpackte Datenmenge definieren; keine Archive ausführen. Zielkonflikte kontrollieren, Originaldaten erhalten und Ergebnisbytes verifizieren. Die Referenz bestätigte selektives Entpacken im privaten Drive und einem Teamordner, nicht beliebige weitere Konfigurationen.

## Webseitenpflege und Astro

Die Referenz trennt lokale Inhalte, Build und externe Veröffentlichung. Astro als optionales Buildwerkzeug mit festgehaltenen Versionen und Projektabhängigkeiten verwenden. Ein erfolgreicher Build ist keine Veröffentlichung. Quellcode, Inhalte und erzeugte Website bleiben getrennt. Buildskripte aus fremden Quellen vor Ausführung prüfen; Laufzeit mit begrenzten Rechten und ohne unnötige Geheimwerte.

SFTP-Zugänge werden durch den Nutzer im vorgesehenen Dienstkonto eingerichtet. Ermittle die tatsächlich gespeicherten Verbindungsreferenzen und prüfe Hostidentität, Zielverzeichnis und Rechte. Keine Passwörter oder private Schlüssel in der öffentlichen Dokumentation hinterlegen. Lesender Zugriff kann unabhängig von Veröffentlichung angeboten werden.

### Kontrollierter Schreibvertrag

- Vorschau: konkrete Liste von Operationen, Ziel, Umfang, Hashes und vorhandene Originale. Vor Überschreiben/Löschen geschützte Sicherung der Zielbytes; neue Uploadbytes ebenfalls eindeutig festhalten.
- Erste Freigabe: Nutzer bestätigt den gezeigten Plan, nicht eine allgemeine Veröffentlichungsabsicht.
- Zweite Freigabe: vor Ausführung konkreten Ziel- und Operationsumfang erneut bestätigen. Upload/Ordneranlage und Löschungen in getrennten Plänen behandeln.
- Ausführung: Plan zeitlich begrenzen, unveränderlichen Planhash prüfen, Zielbestand unmittelbar vor Schreiben vergleichen. Pro Operation Ergebnis und Versuch protokollieren, Upload unabhängig rücklesen. Bei Konflikt oder Fehler stoppen.
- Unklarer Ausgang: dauerhaften Planstatus und tatsächlichen Remote-Bestand lesen; keine automatische Wiederholung. SFTP bietet nicht automatisch atomaren Vergleich-und-Schreiben oder atomaren Websitewechsel.

Sicherungen je Website logisch trennen, ungeklärte Vorgänge erhalten und Aufbewahrung bewusst gestalten. Wiederherstellung als neuen freigegebenen Upload behandeln. Keine rekursive Remote-Löschung als Komfortfunktion. In der Referenz wurden Upload und Löschen einer Testdatei mit Byte-/Hashprüfung nachgewiesen, aber kein vollständiger allgemeiner Veröffentlichungs- und Rollback-Prozess auf beliebigen Hosts.

### Rückleseprüfung bei unklarem Upload

Im erweiterten Synology-SFTP-Referenzadapter wurde für den strukturierten DSM-API-Fehlercode 1807 bei HTTP 200 eine eng begrenzte Ausnahme eingeführt: Der Upload kann trotz dieser Antwort bereits geschrieben worden sein. Deshalb den ursprünglichen Warnbefund protokollieren und exakt das freigegebene Ziel einmal rücklesen. Nur wenn Dateityp, Größe und SHA-256 vollständig mit der freigegebenen Datei übereinstimmen, darf der Vorgang als erfolgreich verifiziert fortgesetzt werden. Das gilt nicht pauschal für andere Fehlercodes oder für mkdir, Löschen oder sonstige Änderungen.

Tritt beim Rücklesen nach einem Upload ein technischer Lesefehler auf und ist die genehmigte Sitzung noch gültig, erlaubt die Referenz maximal einen zusätzlichen Leseversuch nach 750 ms. Protokolliere diesen im Rücklese-Journal (readback_retries). Das ist ausdrücklich keine Wiederholung des Uploads. Bei unzulässigem Pfad, falschem Dateityp, Größen- oder Hashabweichung, abgelaufener Sitzung oder erneutem Lesefehler nicht weiterarbeiten: Ausgang als unklar festhalten, betroffenes Profil sperren und menschliche Klärung verlangen. Keine weiteren automatischen Schreibversuche.

Die bestehenden Freigaben, Vorbedingungen, Sicherungen und Nachweise gelten unverändert. Implementiere die enge Ausnahme nur, wenn der konkrete Fehlervertrag des Zielsystems belegt ist. Die praktische Referenzprüfung des 1807-Falls und die noch offenen Prüfungen des aktuellen zusammengeführten Stands sind in [10_Abnahme.md](10_Abnahme.md) eingeordnet.

## Weitere Werkzeuge

Präsentationsrendering, native Dateiübergabe an Bildbearbeiter, andere Medienformate und zusätzliche Dienstadapter nach Bedarf entwickeln. Kennzeichne den Unterschied zwischen Planung, Implementierung und tatsächlicher Zielabnahme. Siehe Buch Kapitel 6.

## Gedankenraum – technische Vertiefung

Der Gedankenraum ist unsere visuelle Anwendung; die Wissenswolke ist eine ihrer Darstellungsformen. Die vollständige technische Vertiefung steht in [08a_Gedankenraum.md](08a_Gedankenraum.md): Katalogschema, begrenzte Quelladapter, unabhängiger MCP-Client, Webrouten, Zugriff, Originalabruf und beide Layouts. Der Gedächtniskatalog darf wegen des Limits der Suchschnittstelle nicht ungeprüft als vollständig bezeichnet werden.
