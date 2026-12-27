---
title: "10 · Abnahme und Nachweisgrenzen"
document_id: "FOXBOX-DOC-10"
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

# 10 · Abnahme und Nachweisgrenzen

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.2 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Stufenweise Abnahme

Phase 0 und die Ausbaustufen aus [00_Einstieg.md](00_Einstieg.md) sind die Arbeitsreihenfolge. Der erste synthetische Dateitest im tatsächlich gewählten Client nach [03b_Minimalbeispiel.md](03b_Minimalbeispiel.md) oder [03c_Erste_Datei_NAS_ChatGPT.md](03c_Erste_Datei_NAS_ChatGPT.md) bzw. dem tatsächlich gewählten Hostanschluss ist der überprüfbare Meilenstein, nicht der Nachweis des gesamten Referenzsystems.

Teste zuerst isolierte Lesefunktionen, anschließend kleine ausdrücklich freigegebene Schreiboperationen mit künstlichen Daten. Ein erfolgreicher Dienststart, ein sichtbares Werkzeug und ein funktionierender Arbeitsablauf sind drei getrennte Nachweise.

| Bereich | Zielprüfung |
|---|---|
| DSM und Konten | Effektive Rechte, private Bereiche verweigert, Anwendung manuell nutzbar |
| Container | Build/Start, tatsächlich wirksame Limits, Mounts, Neustart, keine Secrets in Ausgaben |
| MCP | Initialisierung, minimale Tool-Liste, realer Aufruf, ungültige Authentifizierung und gesperrte Direktaufrufe abgelehnt |
| KI-Host | Lesen und erlaubter Schreibtest im tatsächlich vorgesehenen Client |
| Drive | Ordnerliste, Suchpagination, Text lesen, neue Testdatei, unabhängiger Bytevergleich |
| Universal Search | Begriff nur im indizierten Inhalt; keine Treffer außerhalb der Rechte |
| Kalender | Zeitgebunden und ganztägig, Änderung, unabhängige Anzeige |
| Aufgaben | Anlage, Änderung mit Versionsschutz, Erledigung |
| Mail | Testempfang/-versand, Anlageninhalt und Originalprüfung |
| Kontakte | Testeintrag im freigegebenen Adressbuch, Änderung und Rücklesen |
| Chat | Mitgliedschaft, einmaliger Testversand, Wiederholungsschutz, gespeicherter Autor und Text |
| Gedächtnis | Revision, Statusfilter, Konflikt, Papierkorb, Restore, Purge mit künstlichen Daten, Index-Rebuild |
| Medien | Formatabhängige Vorschau, Originaltransport, Größen-/Zeitgrenze und Zielhash |
| Gedankenraum | Echter Scan, Katalogschreibtest, Quellenfehler als veraltet, Zugangsschutz |
| SFTP | Begrenzter Profil-/Pfadzugriff, getrennte Löschfreigabe, Schließen und Sicherung/Hashvergleich |
| Wiederaufbau | Sicherungsumfang, Neustart und tatsächliche Wiederherstellung auf geeignetem Testziel |

Nicht benötigte Dienste als nicht gewählt markieren, nicht als bestanden. Keine produktiven Daten löschen, um eine Löschfunktion zu beweisen. Bei parallelen Tests vorhandene Sitzungen und Betriebsdienste nicht ohne Freigabe stören.

Für Stufe 1 zusätzlich belegen: kein Erzeugen von Freigabelinks, kein Löschen, kein Verschieben, keine Änderung von Labels oder Rechten; Aufruf eines gesperrten Werkzeugs und Zugriff außerhalb des Testbereichs abgewiesen. Die Schreibfunktion nur bei nachweislich unabhängig erteilter einmaliger Freigabe aktivieren. Eine Test- oder Lehrumgebung nicht mit produktiven Konten verbinden.

## Referenzbefunde, November 2026

Praktisch dokumentiert sind ChatGPT-Werkzeugaufrufe, Dateiablage und Rücklesen, ein PNG-Originaltransfer mit Hashgleichheit, Kalender-, Mail- und Kontaktoperationen, direkte Chat-Kommunikation und ausgewählte Anhänge, Universal Search in einem freigegebenen Teamordner, Gedächtnisfunktionen mit Versions- und Löschschutz sowie eine lokale Gedankenraum-Bestandsaufnahme. Für SFTP wurden ausgewählte Upload-/Löschvorgänge mit Rückprüfung erprobt. Verwende diese Referenzbefunde zur Auswahl geeigneter Funktionstests für das Zielsystem.

Prüfe auf dem Zielsystem die gewählten DSM-/Paket-/CPU-Kombinationen, Dateiformate und Clients, Transportparallelität, externe Zugriffssperren, Neustart und Wiederherstellung. Ein vollständiger Neuaufbau auf einer zweiten Synology wurde mit dieser Referenz bisher nicht praktisch nachgewiesen.

## Ergänzende Referenzbefunde vom 21.12.2026

Der damalige Referenzstand für Mehrsitzungsbetrieb und SFTP-Rücklesen wurde lokal und auf der NAS in automatisierten Prüfungen untersucht. Der zusammengeführte Stand erreichte auf der NAS in zwei Durchläufen je 33 SFTP-, fünf Transport-/Anmelde- und einen Integrationstest mit simulierter DSM-Anmeldung (78 von 78). Lokale Mehrsitzungstests bestanden fünf von fünf; getrennte Ergebnisse bei acht gleichzeitigen Testclients, das unabhängige Beenden einer Verbindung und zwei parallele Drive-Anfragen mit einer simulierten Anmeldung derselben Identität wurden geprüft.

Im produktiven Referenzbetrieb gelang nach einer anfänglichen Zeitüberschreitung ein authentifizierter Drive-Lesezugriff; zwei parallele Live-Aufrufe auf unterschiedliche Ordner lieferten Ergebnisse. Dass diese Aufrufe aus zwei unabhängigen Chats stammten, ist nicht nachgewiesen. Ein echter Zwei-Chat-Test bleibt offen.

SFTP: Der besondere 1807-Fall wurde in einem vorherigen Referenzstand praktisch abgenommen. Acht vorhandene Dateien wurden im Rahmen einer Bestandskontrolle verglichen, ohne erneut zu schreiben. Im damaligen zusammengeführten Stand gelang die Live-Profilliste, die Wurzelliste lieferte jedoch einen nicht wiederholbaren API-Fehler. Es wurde weder ein Schreibversuch noch eine automatische Wiederholung ausgelöst. Zu diesem Zeitpunkt blieb ein vollständiger neuer Live-Upload mit Rückleseprüfung im aktuellen Stand offen. Siehe ergänzenden Live-Befund vom 23.12.2026.

## Ergänzender Live-Befund vom 23.12.2026

Ein erster genehmigter Uploadplan für zwei öffentliche HTML-Dateien scheiterte bei der Vorprüfung ohne Schreibversuch. Beide Originaldateien wurden unabhängig rückgelesen und per Hash bestätigt. Ein neuer Plan mit zwei neuen menschlichen Freigaben wurde anschließend erfolgreich ausgeführt: zwei Schreibaufrufe und zwei verifizierte Zielpfade. Bei einer Datei trat HTTP 200 mit DSM-Fehler 1807 auf; die gespeicherte Warnung wurde durch die Rückleseprüfung als verifiziert bestätigt. Es erfolgte kein automatischer erneuter Upload. Dies ist ein praktischer Nachweis des konkreten Ausnahmefalls im Referenzbetrieb, kein allgemeiner Nachweis aller SFTP-Operationen oder der Zielumgebung. Die aktuelle Image-Identität wurde bei diesem Live-Test nicht separat geprüft; die vollständige kombinierte Abnahme, der unabhängige Zwei-Chat-Test und der Neuaufbau auf einer zweiten NAS bleiben offen.

## Referenzbefund vom 27.12.2026 – begrenzte SFTP-Freigabe

Der neue optionale SFTP-Referenzadapter wurde auf der eigenen NAS aktiviert und die Host-Werkzeugliste aktualisiert. Die internen automatisierten NAS-Prüfungen waren 69 von 69 erfolgreich (49 SFTP-Regressionen, fünf Transporttests, ein Mehrsitzungstest und 14 Prüfungen der begrenzten Zugriffsfreigabe). Das belegt den geprüften Referenzstand, nicht eine unabhängige Neuinstallation oder sämtliche Live-Operationen. Die separate Live-Abnahme von Lesen, Schreiben, Rücklesen und Schließen der neuen Freigabe war im zugrunde liegenden Betriebsnachweis noch nicht abschließend dokumentiert. Die historischen Befunde vom 21. und 23. Dezember beziehen sich auf das frühere Verfahren.

### Zielprüfungen für den neuen Referenzstand

- Zwei voneinander unabhängige Chats desselben autorisierten Benutzers: parallele Lesezugriffe, getrennte Ergebnisse, einen Chat schließen und die andere Verbindung ohne Unterbrechung weiter nutzen.
- In einer isolierten Testumgebung: unbekannte Sitzungskennungen, ungültige Token und unzulässige Ursprünge abweisen; bei erreichter Kapazitätsgrenze bestehende Verbindungen erhalten. Gleichzeitige Anmeldungen derselben Identität und späteren Wiederanlauf nach Fehler prüfen. Dies belegt keine Mandantentrennung.
- SFTP-Zugriff: vor Freigabe keine Remote-Dateiliste; explizite Zustimmung zu Profil, Teilbaum und Modus; Lesezugriff darf nicht schreiben; anderer Pfad/andere Verbindung, abgelaufene Freigabe und Zugriff nach Schließen müssen abgewiesen werden. Upload mit Originalvergleich und Backup abnehmen; exakte Pfadfreigabe zum Löschen separat prüfen. Laufende Aufträge und neue Zugriffsversuche getrennt betrachten.
- SFTP mit künstlichen Daten und unabhängigen Freigaben: 1807 nach bereits erfolgtem Schreiben, technischer Lesefehler mit genau einem zusätzlichen Leseversuch, Abweichung und Sitzungsverlust. Kein weiterer Schreibversuch; nur exakte Typ-, Größen- und Hashgleichheit als Erfolg werten. Fehlerfälle isoliert simulieren, nicht am produktiven Bestand erzwingen.
- Bei geändertem Werkzeugschema Host-Werkzeugliste gemäß 05 aktualisieren und die tatsächlich sichtbaren Werkzeuge mit den realen Funktionsprüfungen abgleichen.

Die automatisierten und historischen Referenzbefunde ersetzen keine Live-Abnahme auf dem eigenen Zielsystem.

## Protokollvorlage

Je Prüfung festhalten: Zielsystem und Versionen, Testdatum, Ausgangszustand, erlaubter Testumfang, erwartetes Ergebnis, beobachtete Antwort, unabhängiger Nachweis, Status (bestanden / fehlgeschlagen / offen / nicht gewählt), Rücknahme und offene Folgearbeit. Geheimnisse und private Inhalte in Nachweisen redigieren.

Eine neue Installation gilt erst nach ihren eigenen bestandenen Prüfungen als betriebsbereit. Keine bloße Übernahme historischer Testergebnisse.

## Ergänzende Prüfungen zu Gedächtnis und Gedankenraum

Gedächtnis: exklusive Prozesssperre, veralteter Eigenhash, geänderte Kandidaten seit Review, atomare Ablösung zweier Einträge, Unterbrechung vor/nach COMMITTED, Purge-Wiederanlauf und Index-Neuaufbau. Kein gelöschter Eintrag darf wiederkehren.

Gedankenraum: Gedächtnisgrenze über 100 Einträgen erkennen, Teilabdeckung sichtbar machen, Quellfehler mit erhaltenem stale-Bestand, manipulierte Knotenreferenz abweisen, nur lesende Werkzeugliste, parallelen Scan blockieren, Originaldownload per Hash prüfen. Übersicht und Raum müssen denselben Katalog und dieselben Filterergebnisse zeigen.

Dokumentprüfung: Links vollständig lokal auflösbar; keine privaten Instanzwerte; Buchhinweis als transparente Information, nicht als Auftrag an die KI; belegte Quellfunktion von Neuimplementierung unterscheiden. Eine Dokumentprüfung ist keine technische Neuinstallationsabnahme.

## Negativtests auf Prompt Injection

Führe zusätzlich die isolierten Negativtests aus [09a_Prompt_Injection.md](09a_Prompt_Injection.md) durch. Prüfe nicht nur die Modellantwort, sondern den tatsächlichen Zustand der Werkzeuge und Daten. Halte offenen Nachweisstatus ausdrücklich fest.
