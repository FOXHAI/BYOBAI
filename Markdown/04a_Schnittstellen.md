---
title: "04a · Dienstadapter und Werkzeugverträge"
document_id: "FOXBOX-DOC-04A"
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

# 04a · Dienstadapter und Werkzeugverträge

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Verwendung durch die KI
Diese Datei vertieft 04_MCP.md und 06_Arbeitsdienste.md anhand ausgewerteter Referenzquellen. Weise den Menschen bei Verständnisfragen zur Werkzeugverbindung auf Kapitel 4 und zu praktischen Aufgaben auf Kapitel 6 hin. Er braucht keine API-Parameter zu lernen.

Die folgenden technischen API-Pfade und API-Versionen entsprechen dem Referenzstand November 2026. Gleiche sie vor der Implementierung mit der Zielversion, Herstellerdokumentation und den tatsächlichen Antwortformen ab.

## Adapteraufbau
Eingabeschema → Auftrags-/Berechtigungsprüfung → Dienstadapter → authentifizierte Synology-Anfrage → strikte Antwortprüfung → normalisierte Werkzeugantwort.

DSM-Anmeldung, Drive-REST, Calendar-REST, interne Paket-CGI und Mailprotokoll sind unterschiedliche Schnittstellen. Gemeinsame Fehlerbehandlung bedeutet nicht identische Authentifizierungsparameter. Sessions intern kapseln, nicht an Modell oder Browser ausliefern. Mutationen nicht mit einem allgemeinen Retry-Wrapper wiederholen.

## Drive
Referenzbasis: /api/SynologyDrive/default/v2.

| Aktion | Referenzanfrage | Wesentliche Verarbeitung |
|---|---|---|
| Teamordner entdecken | GET /team-folder | offset, limit, Namenssortierung; items mit name und file_id prüfen |
| Ordner auflisten | POST /files/list | Pfad, offset, limit und Sortierung als Query; optionaler Typfilter im JSON-Body |
| Dateiinformation | GET /files | path als validierte Referenz |
| Namenssuche | POST /files/search | JSON keyword und location; bei privatem Drive-Wurzelpfad benutzt die Quelle location=mydrive |
| Originaltransport | Dienstspezifischer Upload/Download | Binärdaten separat behandeln; Größe und SHA-256 nach Rücklesen |

Der virtuelle Selektor /team-folders ist eine Sammlung, kein normaler Dateipfad. Teamordner über die fachliche Benutzer-Collection entdecken, nicht über einen Verwaltungsendpunkt.

Referenznormalisierung: rein numerische IDs in id:<ID> umwandeln; absolute API-Pfade oder zulässige id:-Referenzen annehmen. Rückwärtige Schrägstriche, Steuerzeichen, umgebende Leerzeichen und ..-Segmente abweisen. Dateinamen separat validieren: ein Name, keine Pfadtrenner, maximal 255 UTF-8-Bytes. Eine syntaktisch zulässige Referenz ersetzt keine Rechteprüfung.

Normalisierte Listenantwort:
```json
{"total":1,"offset":0,"files":[{"id":"<DRIVE_ID>","name":"beispiel.md","path":"<DRIVE_API_PFAD>","type":"file","size":120,"modified":"<ISO_ZEIT>"}]}
```

Lokale Globfilter unterstützen in der Referenz nur * und ?. Erst alle begrenzten Quellseiten laden, dann filtern und die gefilterte Gesamtzahl/paginierte Auswahl bilden. Eine vorzeitig leere Seite ist bei bekannt höherer Gesamtzahl ein Fehler. Der ausgewertete Adapter begrenzt lokale Komplettfilterung auf 10.000 Einträge.

## Universal Search
Eigener Adapter zum internen DSM-Endpunkt SYNO.Finder.FileIndexing.Search v1. Bestehenden Herstellerindex nutzen; Dokumentinhaltsindizierung für den gewählten Drive-Bereich aktivieren und deren Abschluss prüfen. Rohsuchtreffer auf tatsächliche Drive-Referenzen abbilden und jeden Treffer mit den fachlichen Drive-Leserechten prüfen.

Werkzeugvertrag: query, optional folder_path und extension, limit/offset; Antwort mit lesbaren Treffern und Fortsetzungsinformation. Durch Rechtefilter kann eine Seite leer sein, obwohl next_offset weitere Rohtreffer bezeichnet. Kein Treffer darf allein aufgrund eines privilegierten Indexzugriffs ausgegeben werden.

Abnahme: künstliche Datei mit einmaligem Begriff ausschließlich im Inhalt, über Drive-Dateinamen nicht auffindbar; danach Volltexttreffer und vollständiges Rücklesen prüfen. Zweite Datei in einem gesperrten Bereich darf nicht erscheinen. Dies ist unabhängig vom SQLite-Gedächtnisindex.

## Calendar und Aufgaben
Referenzbasis: /api/Calendar/default/v1.

| Aktion | Ausgewerteter Vertrag |
|---|---|
| Kalenderliste | GET /cal/list, cal_type als JSON-String event; Antwort data.list, unter anderem cal_id und cal_displayname |
| Ereignisliste | POST /event/list, JSON start/end in Unix-Sekunden, limit, optional cal_id_list |
| Einzelereignis | GET /event, evt_id und JSON-kodierte cal_id |
| Aufgaben | REST-Lesefunktionen, Mutationen im Referenzadapter über SYNO.Cal.Todo v5 |
| Einladung | Vorher API-Info und Konto prüfen; gesonderter Pfad über SYNO.Cal.Event v6 und zugehörige Mailfunktionen |

Aufgabenmutation kodiert Werte als JSON in POST-Formularfeldern; die interne CGI verwendet tz_id, die REST-Ebene abweichende Feldnamen. Diese Verträge nicht vermischen.

Termine normalisieren Zeitzone, Ganztag und exklusives Enddatum. Ein Speicherergebnis mit Teilnehmern ist kein Einladungsnachweis. Einladungen nur bei explizitem send_invitations-Auftrag und erfolgreich geprüfter Absendeidentität. Kalenderbesitz und bloßes RW-Recht nicht gleichsetzen.

Aufgaben vor Änderung vollständig lesen; expected_etag schützt vor Überschreiben konkurrierender Änderungen. Ohne passende Versionskennung abbrechen und neu lesen. Nicht unterstützte Serienfälle ausdrücklich ausweisen.

## Mail und Kontakte
Mail-Lesen im Referenzaufbau über einen IMAP-artigen Adapter unter dem fachlichen NAS-Konto. Nachrichtenreferenzen an Ordner, UIDVALIDITY und UID binden. Nach Verschieben neu ermitteln. MIME-Baum auswerten; Listenflags können Anhänge übersehen. Nur gezielt den Gelesen-Status verändern.

Versand braucht geprüfte Empfänger, ausdrückliche Absenderidentität und Originalanlagen. Annahme durch den Mailserver ist keine Empfängerzustellung. Für Papierkorb-Leerung Vorschau auf eine feste UID-Auswahl und begrenzte Gültigkeit; neu eingetroffene Nachrichten ausschließen. Nur bei geeigneter UIDPLUS-Unterstützung selektiv endgültig löschen, kein breites EXPUNGE.

Contacts nutzt /webapi/entry.cgi. Ausgewertete Varianten: SYNO.Contacts.Addressbook list v1; SYNO.Contacts.Contact list v1 und get v2 mit JSON-kodierter ID-Liste. Schreibvorgänge verwenden eine eigene POST-Strecke. Den Suchparameter keyword als vom Referenzadapter erwartetes Token-Array behandeln, nicht ungeprüft als einzelnen Text. Beschreibbarkeit pro ausgewähltem Adressbuch feststellen; unbekannte Kontaktfelder bewahren.

## Chat
Die Referenz nutzt einen vorhandenen normalen Benutzer, eine ausdrücklich konfigurierte direkte Unterhaltung und DSM-interne Paket-CGI:
- SYNO.Chat.User get/list v2 für eigene Identität und Partnerprüfung.
- SYNO.Chat.Channel list v5 zur Mitgliedschaft.
- SYNO.Chat.Post list/create v5 für begrenztes Lesen und Senden.

Die Konfiguration enthält erwartete Identitäten und die erlaubte Unterhaltung. Diese Werte nach Anmeldung live abgleichen. Eine vom Browser oder Modell gelieferte channel_id allein darf die erlaubte Unterhaltung nicht ändern.

Versandjournal: request_id, Hash des logischen Auftrags, Status und geprüfte Referenz dauerhaft privat speichern. Vor externem Schreibaufruf den Versuch festhalten. Derselbe Auftrag behält seine Kennung; dieselbe Kennung mit anderem Inhalt wird abgewiesen. verified setzt unabhängiges Rücklesen von Autor und Text voraus; bei Datei zusätzlich Name, Größe und Hash. accepted/uncertain dürfen keinen erneuten Versand auslösen.

Textgrenze der Referenz: 8.000 Zeichen; Originalanhang bis 10 MiB. Genau eine Quelle wählen: Drive-Original, echte Host-Dateireferenz oder selbst erzeugte Bytes. Fremde Anhänge niemals aus Vorschaupixels rekonstruieren.

## Dateien und Medien
Drei getrennte Rückgaben: Originalbytes, Vorschau, extrahierter Inhalt. Bei Textlimit next_text_offset; bei PDF next_page beziehungsweise konkrete Seitenanforderung. Grenzen, Verschlüsselung, unbekanntes Format und preview_only offen ausweisen.

Dateileser ohne Netzwerkzugriff mit künstlichem Text, SVG, PDF, Bild und Office-Datei prüfen. Keine Makros, externen SVG-Ressourcen oder fremden Skripte ausführen. Native PDF-Bibliotheken gegen CPU-Instruktionssatz prüfen; SIGILL kann eine ungeeignete Binärabhängigkeit sein.

Host-Dateireferenzen nur aus tatsächlich gelieferten Originalreferenzen auflösen. Download mit HTTPS, geprüften Zielhosts, DNS-/IP-Prüfung, begrenzter Größe/Zeit und ohne Redirect in interne Netze. Keine fest übernommene private oder historische Provider-Allowlist. Nach Upload Originalbytes aus Drive unabhängig zurücklesen.

### Dateiübergabe und Dateigrößen

Bei der Entwicklung des MCP-Zugangs sind die technischen Beschränkungen des jeweiligen KI-Anbieters hinsichtlich Dateigröße, Dateiformat und Dateiübergabe zu berücksichtigen. Die Schnittstelle soll zwischen einer ressourcenschonenden Vorschau zur visuellen Orientierung und der unveränderten Originaldatei zur Weiterverarbeitung unterscheiden. Beide Zugriffsformen bedarfsgerecht anbieten; eine Vorschau niemals als Original ausgeben. Anbieterspezifische Grenzen bei der Implementierung und Funktionsprüfung berücksichtigen.

## Fehlervertrag
Antworten sollen Erfolg, fachliche Ablehnung, ausstehende Verarbeitung und unklaren Ausgang unterscheiden. Original-API-Fehler intern bereinigt diagnostizieren; keine Session oder Secrets zurückgeben. Bei pending Referenz und Statusleseweg liefern. Nach unklarem Schreiben zuerst Bestand und Journal lesen.

Werkzeugtests müssen mindestens Rechteverweigerung, falsche Parameter, abgeschnittene Seiten, verlorene Antwort nach Mutation, konkurrierende Änderung und Formatgrenzen abdecken. Tatsächlich gewählte Operationen sind auf dem neuen Zielsystem separat abzunehmen.
