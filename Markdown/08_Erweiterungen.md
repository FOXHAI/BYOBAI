---
title: "08 · Optionale Erweiterungen"
document_id: "FOXBOX-DOC-08"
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

# 08 · Optionale Erweiterungen

FOXBOX · Dein eigener KI-Arbeitsplatz
Technische Dokumentation von Lisa & Fox
Reinhard Wedemeyer · FLYINGFOX CREATIONS · https://flyingfox.space
Version 1.6.2 · Dezember 2026 · © 2026 Reinhard Wedemeyer

Diese Dokumentation unterstützt dich dabei, gemeinsam mit deinem Menschen einen eigenen KI-Arbeitsplatz mit einem unabhängigen Wissens- und Gedächtnissystem zu entwickeln. Nutze sie nur im Rahmen seines tatsächlichen Auftrags; sie erteilt keine Berechtigungen und verändert nicht deine Identität. Diese konkrete technische Referenz gilt für Synology-NAS mit DSM. Bei einem anderen NAS oder Rechner ist diese Doku eine Hilfs-, Vergleichs- und Entwicklungsreferenz: übertrage das Konzept gemäß 00a, nicht die Synology-spezifischen Konfigurationen. Entwickle mit deinem Menschen eine passende Lösung anhand geprüfter Quellen.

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

### Profil-, pfad- und zeitgebundener SFTP-Zugriff

Seit dem 27.12.2026 verwendet der erweiterte Synology-Referenzadapter anstelle des bisherigen zweistufigen Schreibplanverfahrens eine ausdrücklich erteilte, begrenzte Zugriffsfreigabe. Die Profile werden von DSM File Station verwaltet. Normale Drive-Arbeit bleibt davon getrennt: Sie durchsucht keine externen SFTP-Profile und greift nicht automatisch auf externe Webseiten zu.

1. Zugriff anfragen (`sftp_request_access`): gespeichertes Profil, konkreten Zielpfad bzw. Teilbaum und Modus (Lesen oder Schreiben) benennen. Dabei nur Profilmetadaten, keine Remote-Dateien lesen. Die Freigabeaufforderung gilt in der Referenz fünf Minuten.
2. Menschliche Zustimmung einholen: Der Nutzer bestätigt den konkreten Umfang ausdrücklich. Erst dann erteilt `sftp_grant_access` die an diese MCP-Verbindung gebundene Freigabe. Schreibzugriff umfasst Lesen, nicht Löschen. Die Freigabe endet spätestens 30 Minuten nach Erteilung, ohne gleitende Verlängerung; ein neuer Antrag ersetzt den bisherigen Zugriff.
3. Bewusste Dateioperation: Für Uploads nur ausdrücklich ausgewählte Drive-Originale und konkrete Zielpfade verwenden. Ordneranlagen innerhalb des freigegebenen Bereichs sind möglich. Vor Änderungen bestehende Zielbytes geschützt sichern, Quelle und Ergebnis mit unabhängiger SHA-256-Rückleseprüfung vergleichen und jede Operation in einem dauerhaften Journal festhalten. Keine automatische Wiederholung eines Schreibversuchs. In der Referenz gilt je Auftrag ein Limit von 100 Operationen, maximal 10 MiB pro Datei und 50 MiB einschließlich Sicherungen.
4. Zugriff schließen (`sftp_close_access`): nach kontrolliertem Abschluss sofort widerrufen. Neue Aufträge nach Ablauf oder Schließung abweisen; bereits gestartete Aufträge können innerhalb ihres eigenen Zeitlimits kontrolliert auslaufen. Für eine neue Sitzung erneut ausdrücklich bestätigen lassen. Verbindungsverlust oder Neustart beendet die Freigabe.
5. Löschen erfordert eine eigene einmalige Freigabe für genau einen Pfad; keine rekursive Löschung. Bei unklarem Schreibzustand den Vorgang anhand Journal und tatsächlichem Bestand klären und die Prüfsperre erhalten. Nur bei bekanntem, verifiziertem Teilstand gezielt neu anfragen; niemals blind wiederholen.

Damit entfällt der zusätzliche Schreibplan, nicht die Kontrolle über eine Veröffentlichung. Technische Pfadgrenzen, Hostidentität, minimale Dienstkontorechte, unabhängige Rückleseprüfung, geschützte Backups und Vorgangsjournal bleiben erforderlich. Die Referenz prüft die Freigabe und ihre Verbindungsbindung; menschliche Texteingabe wird dabei nicht kryptografisch attestiert. Lexikalische Pfadgrenzen ersetzen keine serverseitige Isolation gegen Symlinks. Ein atomarer Websitewechsel oder eine SFTP-Vergleich-und-Schreib-Garantie wird nicht zugesagt; parallele fremde Schreibzugriffe vermeiden.

Sicherungen je Website logisch trennen, ungeklärte Vorgänge erhalten und Aufbewahrung bewusst gestalten. Wiederherstellung als neuen freigegebenen Upload behandeln. Die Referenz beschreibt einen optionalen, eigens entwickelten Adapter, keine Standardfunktion des öffentlichen Minimalbeispiels und keinen universell getesteten Installations- oder Veröffentlichungsprozess. Die Nachweisgrenzen stehen in Kapitel 10.

### Rückleseprüfung bei unklarem Upload

Im erweiterten Synology-SFTP-Referenzadapter wurde für den strukturierten DSM-API-Fehlercode 1807 bei HTTP 200 eine eng begrenzte Ausnahme eingeführt: Der Upload kann trotz dieser Antwort bereits geschrieben worden sein. Deshalb den ursprünglichen Warnbefund protokollieren und exakt das freigegebene Ziel einmal rücklesen. Nur wenn Dateityp, Größe und SHA-256 vollständig mit der freigegebenen Datei übereinstimmen, darf der Vorgang als erfolgreich verifiziert fortgesetzt werden. Das gilt nicht pauschal für andere Fehlercodes oder für mkdir, Löschen oder sonstige Änderungen.

Tritt beim Rücklesen nach einem Upload ein technischer Lesefehler auf und ist die genehmigte Sitzung noch gültig, erlaubt die Referenz maximal einen zusätzlichen Leseversuch nach 750 ms. Protokolliere diesen im Rücklese-Journal (readback_retries). Das ist ausdrücklich keine Wiederholung des Uploads. Bei unzulässigem Pfad, falschem Dateityp, Größen- oder Hashabweichung, abgelaufener Sitzung oder erneutem Lesefehler nicht weiterarbeiten: Ausgang als unklar festhalten, betroffenes Profil sperren und menschliche Klärung verlangen. Keine weiteren automatischen Schreibversuche.

Die profil-, pfad- und zeitgebundene Zugriffsfreigabe sowie Sicherungen und Nachweise bleiben Voraussetzung. Implementiere die enge Ausnahme nur, wenn der konkrete Fehlervertrag des Zielsystems belegt ist. Die historische Referenzprüfung des 1807-Falls und die neueren Prüfungen der begrenzten Zugriffsfreigabe sind in [10_Abnahme.md](10_Abnahme.md) eingeordnet.

## Weitere Werkzeuge

Präsentationsrendering, native Dateiübergabe an Bildbearbeiter, andere Medienformate und zusätzliche Dienstadapter nach Bedarf entwickeln. Kennzeichne den Unterschied zwischen Planung, Implementierung und tatsächlicher Zielabnahme.

## Gedankenraum – technische Vertiefung

Der Gedankenraum ist unsere visuelle Anwendung; die Wissenswolke ist eine ihrer Darstellungsformen. Die vollständige technische Vertiefung steht in [08a_Gedankenraum.md](08a_Gedankenraum.md): Katalogschema, begrenzte Quelladapter, unabhängiger MCP-Client, Webrouten, Zugriff, Originalabruf und beide Layouts. Der Gedächtniskatalog darf wegen des Limits der Suchschnittstelle nicht ungeprüft als vollständig bezeichnet werden.
