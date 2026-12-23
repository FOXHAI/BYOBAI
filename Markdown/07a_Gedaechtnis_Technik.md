---
title: "07a · Gedächtnis: Datenmodell, SQLite und Dienstprotokoll"
document_id: "FOXBOX-DOC-07A"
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

# 07a · Gedächtnis: Datenmodell, SQLite und Dienstprotokoll

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.1 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Wenn dein Mensch sie erstmals als Arbeitsgrundlage auswählt, stelle ihm kurz Herkunft und Zweck vor. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

## Auftrag an die KI
Lies zuerst 07_Gedaechtnis.md. Erkläre dem Menschen bei Bedarf anhand von Kapitel 5 des Buches, warum Arbeitsdateien, bewusste Erinnerungen und Suchindex getrennt bleiben. Verwende die folgenden technischen Angaben zur Umsetzung; das Buch ist dafür keine technische Abhängigkeit.

Technische Grundlage: Gedächtnisdienst 0.1.2-rc1 (Python) und dessen MCP-Adapter. Bestimme alle Instanzwerte auf dem Zielgerät.

## Maßgeblicher Bestand
Unter <MEMORY_DATA>:
- Eintraege/<id>.md: aktuelle Materialisierung.
- Versionen/<vorgang>/<id>.md: unveränderliche Fassungen.
- Versionen/<vorgang>/transaction.json und COMMITTED: bestätigter Vorgang.
- System/Templates/<typ>/v<version>.md: versionierte Struktur.
- System/Purges/: minimales Löschjournal.
- System/initialized: einmalige Templateinitialisierung.
- suchindex.sqlite: abgeleiteter SQLite-FTS5-Index.
- .owner.lock: exklusive Prozesssperre.

Anhaenge und Roharchiv sind in der ausgewerteten Fassung reserviert, keine implementierten Importfunktionen. Der Bestand liegt außerhalb gewöhnlicher Drive-Schreibrechte.

Ein Prozess hält per Dateisperre die alleinige Verwaltung. Innerhalb des Prozesses serialisiert eine wiedereintrittsfähige Sperre Änderungen. Ein zweiter Schreiber muss abgewiesen werden. Keine Symlink-Datenverzeichnisse; Eintragsdateien maximal 256 KiB. YAML mit sicheren Datentypen lesen und doppelte Schlüssel ablehnen.

## Metadaten und gespeicherter Text
Die Referenz serialisiert YAML-Kopf plus Markdown-Body. Das folgende Beispiel zeigt die Feldstruktur, keine vorhandene Erinnerung:

```yaml
schema_version: 1
id: "<VOM_DIENST_ERZEUGTE_ID>"
type: "entscheidung"
template_version: 1
revision: 1
title: "Beispielentscheidung"
topic: "beispiel/ablage"
tags: ["ablage"]
validity: "draft"
evidence: "unverified"
source: "<BELEGTE_INHALTLICHE_QUELLE>"
created_at: "<ISO_ZEIT>"
updated_at: "<ISO_ZEIT>"
changed_by: "<AUTHENTIFIZIERTER_AKTEUR>"
change_reason: "Erster Entwurf"
supersedes: null
superseded_by: null
fields: {}
```

Der Dienst setzt ID, Revision, Zeit und Akteur; der Client darf keinen beliebigen Autor einschleusen. Felder müssen zum ausgewählten Template passen.

| Achse | Gespeicherte Werte | Menschliche Bedeutung |
|---|---|---|
| validity | draft, current, review, superseded, outdated | Entwurf, aktuell, zur Prüfung, ersetzt, veraltet |
| evidence | unverified, observed, plausible, confirmed | unbestätigt, beobachtet, plausibel, bestätigt |

superseded wird durch eine explizite Ablösung erzeugt, nicht als frei wählbare Reaktivierung. trashed und zugehörige Löschmetadaten bilden den versionierten Papierkorbstatus.

Templateversion, Eintragsrevision und fachliche Modulversion sind drei verschiedene Angaben. Modul-Template v2 ergänzt unter fields unter anderem name, description, module_version, purpose, activation, load_policy, tools, authors, triggers und dependencies. Abhängigkeiten sind Textlisten ohne automatisch abgenommene Auflösung; gespeicherte Trigger schalten nichts selbst ein.

## SQLite genau
SQLite ist eine lokale Datei, kein zusätzlicher Datenbankserver. Das ausgewertete Programm erzeugt diese Tabelle:

```sql
CREATE VIRTUAL TABLE entries USING fts5(
  id UNINDEXED,
  title,
  topic,
  body,
  tags,
  validity UNINDEXED,
  type UNINDEXED
);
```

Eine Zeile pro jüngster, nicht im Papierkorb liegender Erinnerung. body kombiniert Markdown-Body und JSON-Darstellung von fields; tags werden als Text verbunden. id, validity und type bleiben für Ausgabe/Filter verfügbar, sind aber nicht volltextindiziert.

Der Index wird in einer neu erzeugten temporären Datei aufgebaut, vollständig geschrieben, geschlossen, auf private Dateirechte gesetzt und atomar an die Stelle von suchindex.sqlite verschoben. Keine SQL-Änderung ist die maßgebliche Erinnerung. Wiederaufbau erfolgt ausschließlich aus geprüftem Original- und Versionsbestand.

Die Referenzsuche extrahiert Unicode-Worttokens, bildet daraus zitierte Präfixausdrücke mit AND und bindet den MATCH-Ausdruck als SQL-Parameter. Ohne all=true ergänzt sie validity='current'. Leere Suche listet nach Titel, Suchanfrage nach FTS-Rang. Maximal 100 Treffer, Auszug 240 Zeichen; relevanten Eintrag vollständig lesen.

all=true enthält nur jüngste Fassungen einschließlich Entwürfen und überholten Einträgen, niemals Papierkorb und niemals automatisch sämtliche historischen Bodies. Die vorhandene Suche liefert keine allgemeine Pagination und keinen sicheren Vollständigkeitsnachweis oberhalb des Limits. Eine neue vollständige Listen-/Seitenschnittstelle ist als eigene Erweiterung zu implementieren und zu prüfen.

Bei SQLite-Datenbankfehler baut die Referenz den Index neu und wiederholt die lesende Suche. Das rechtfertigt keine Wiederholung von Speicher- oder Löschvorgängen.

## Transaktion und Wiederanlauf
1. Aktuellen Dateibestand gegen verwaltete Hashes prüfen.
2. Template und Eingaben validieren; erwarteten Eigenhash sowie vollständige Themenprüfung vergleichen.
3. Neue Fassungen erzeugen. Bei Ablösung auch den Vorgänger in demselben Vorgang ändern.
4. Eindeutiges, monoton geordnetes Vorgangsverzeichnis anlegen. Die Referenz kombiniert eine 24-stellig aufgefüllte Sequenz mit zufälliger UUID; Rücksprung der Systemzeit darf die Reihenfolge nicht umkehren.
5. Fassungen und transaction.json mit ID-/SHA-256-Zuordnung dauerhaft atomar schreiben; Verzeichnisse synchronisieren.
6. Erst danach COMMITTED dauerhaft schreiben.
7. Bestätigte Versionsfolge rekonstruieren, aktuelle Fassungen materialisieren und Suchindex neu bauen.
8. Gespeicherten Eintrag samt Hash zurückgeben.

Beim Start zuerst begonnene Purges abschließen, dann nur COMMITTED-Vorgänge auswerten. Hashes, IDs und lückenlose Revisionen prüfen. Unbestätigte Vorgänge nicht als Erfolg lesen. Fehlende Materialisierung aus bestätigten Versionen herstellen. Unbekannte manuelle Änderungen erhalten und als Konflikt blockieren; nicht still überschreiben.

Nach COMMITTED kann die Antwort verloren gehen. Dann ist der Schreibausgang aus Clientsicht unklar: suchen, lesen und Historie prüfen, niemals automatisch neu anlegen.

## Review und Parallelität
memory_review(topic, exclude) liefert vollständige Kandidaten desselben normalisierten Themas und eine Zuordnung ID → aktueller Hash. Zusätzlich selbst verwandte Begriffe suchen; exakter Themenvergleich ist keine semantische Prüfung.

memory_save braucht diese aktuelle review-Zuordnung, Quelle, Änderungsgrund und confirm=true. Bearbeitung zusätzlich mit id und expected_hash. Jede inzwischen veränderte, fehlende oder neu hinzugekommene Kandidatenfassung muss zur erneuten Prüfung führen. Die eigene bearbeitete ID bevorzugt per exclude ausschließen.

Eine neue aktuelle Entscheidung desselben Themas darf nicht still neben einer vorhandenen stehen: explizit ablösen oder den Geltungsbereich präzisieren. Ablösung erhält eine neue ID mit supersedes; der alte Eintrag erhält superseded_by und validity=superseded. Beide Änderungen gemeinsam bestätigen.

## Lokale HTTP-Fachlogik und MCP-Zuordnung
Die private Dienst-API ist kein öffentliches DSM-API. Der MCP-Adapter übersetzt:

| MCP-Werkzeug | Dienstmethode und Pfad | Eingaben |
|---|---|---|
| memory_bootstrap | GET /api/bootstrap | keine |
| memory_search | GET /api/search | q, all |
| memory_read | GET /api/read | id, optional revision |
| memory_history | GET /api/history | id |
| memory_review | GET /api/review | topic, optional exclude |
| memory_list_trash | GET /api/trash | keine |
| memory_save | POST /api/save | Typ, Template, Titel, Thema, Body, Status, Quelle, reason, review, confirm; optional ID/Hash/Ablösung |
| memory_delete | POST /api/trash | id, expected_hash, reason, confirm |
| memory_restore | POST /api/restore | id, expected_hash, reason, confirm |
| memory_preview_purge | POST /api/purge-preview | ids ODER all=true |
| memory_purge | POST /api/purge | preview_id, confirmation, confirm |

Lesen liefert meta, body und hash. Suche liefert entries mit meta, excerpt, hash und full_read_required. Review liefert candidates, review und den Hinweis auf exakten Themengeltungsbereich. Fehler liefern error=true und eine bereinigte Nachricht; der Adapter muss HTTP-Fehler und fachliche Fehlerrückgaben prüfen.

MCP authentifiziert mit eigenem Bearer-Token; Host-Header und erlaubte Origin müssen zur expliziten Konfiguration passen. Keine Weiterleitungen, fremden URLs, Cookies oder automatischen Schreibwiederholungen. Die Referenz begrenzt Adapterantworten auf 512 KiB; normale Anfragezeit 15 Sekunden, Purge 60 Sekunden.

## Browserzugang und Löschung
Menschliche Anmeldung nutzt einen getrennten Webschlüssel und eigene Sitzung, nicht den MCP-Schlüssel. Die Referenz hat acht Stunden Sitzungsdauer; Neustart beendet Sitzungen. Secure, HttpOnly und SameSite=Strict, Herkunfts-/Hostprüfung und X-Memory-CSRF für Browseränderungen verwenden. Templates über die menschliche Oberfläche pflegen; keine beliebige Templateänderung aus einem normalen Gedächtniswerkzeug.

Papierkorb ist versionierte Metadatenänderung. Direkter Abruf und Historienabruf sind während Papierkorbstatus gesperrt. Wiederherstellung erzeugt normalerweise Entwurf; eine bereits ersetzte Erinnerung bleibt ersetzt.

Purge-Vorschau enthält ausgewählte Titel/IDs, Eintrags-/Versionszahlen und bekannte Verweise. Gültigkeit in der Referenz fünf Minuten, maximal 200 Einträge, zugangsgebunden und bestandsabhängig. Erst nach tatsächlicher Zustimmung zur gezeigten Vorschau löschen. Begonnenen Vorgang vor Entfernung minimal journalisieren und beim Start sicher abschließen. Verwaltete Fassungen sowie Indexreste entfernen, Index neu bilden. Gelöschte IDs nicht neu verwenden. Backups und fremde Zitate bleiben erhalten.

## Prüffolge
Mit künstlichen Daten: Entwurf anlegen → normal nicht finden → erweitert finden → aktuell setzen → vollständig lesen → stale Hash ablehnen → neue Revision → explizite Ablösung → Papierkorb → Restore → bestätigter Purge → Neustart → Index-Neuaufbau. Zusätzlich Unterbrechung vor/nach COMMITTED und nach begonnenem Purge simulieren. Unbeteiligte Erinnerungen müssen erhalten bleiben.

Automatisch erzeugte Synonyme, semantische Suche, selbständige Wissensanreicherung und Mehrbenutzerrechte pro Eintrag waren in den ausgewerteten Unterlagen nicht implementiert. Diese Ideen dürfen nicht als vorhandene Funktionen dargestellt werden.
