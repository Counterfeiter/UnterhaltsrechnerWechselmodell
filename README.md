# Unterhaltsrechner (Paritätisches Wechselmodell)

Ein vollständig im Browser laufender, interaktiver Unterhaltsrechner für das **echte paritätische Wechselmodell (50/50 Betreuung)**. Die Berechnungslogik orientiert sich streng an der Rechtsprechung sowie den Vorgaben der Düsseldorfer Tabelle.

Die Anwendung ist als Single-Page-Applikation (SPA) in einer einzigen HTML-Datei konzipiert und erfordert weder einen Webserver noch einen Build-Prozess.

## Funktionen

* **Vollständige Bilanzierung:** Berechnet sowohl den saldierten Kindesunterhalt (Ausgleichszahlung) als auch den nachehelichen Ehegattenunterhalt.
* **Historische & aktuelle Daten:** Integrierte Düsseldorfer Tabellen und Selbstbehalte für die Jahre **2024, 2025** sowie eine Prognosetabelle für **2026**.
* **Dynamische Kinder-Anzahl:** Unterstützt die Berechnung für 0 bis 5 Kinder mit individueller Altersstufen- und Mehrbedarfszuweisung.
* **Mangelfallkontrolle:** Automatische Prüfung der Leistungsfähigkeit anhand des notwendigen und des Ehegattenselbstbehalts inklusive Warnsystem bei Unterschreitung.
* **Lokaler Datenaustausch:** * Export und Import von Fallprofilen via CSV.
  * Drag & Drop Unterstützung für CSV-Dateien direkt in das Browserfenster.
  * Teilen von anonymisierten Sitzungsdaten per speziell encodiertem URL-Link.
* **Druckansicht:** Ein aufgeräumtes, an juristische Dokumente angelehntes Print-Layout (schwarz-weiß) mit detaillierter Aufschlüsselung der einzelnen Rechenschritte.

## Nutzung / Installation

Da das Projekt komplett clientseitig läuft und alle Abhängigkeiten über CDNs (Content Delivery Networks) geladen werden, ist keine Installation erforderlich.

1. Das Repository klonen oder als ZIP herunterladen.
2. Die Datei `index.html` mit einem beliebigen Webbrowser öffnen.
3. Eingaben vornehmen. Alle Berechnungen erfolgen in Echtzeit.

## Technologien

* **HTML5 / CSS3**
* **React 18** (über CDN)
* **Babel** (In-Browser Transpilation via CDN)
* **Tailwind CSS** (via CDN für das Styling)

## Rechtlicher Hinweis

Dieses Projekt ist Open Source und dient rein informativen Zwecken zur Nachvollziehbarkeit von Unterhaltsberechnungen. Es stellt **keine rechtlich bindende Auskunft oder anwaltliche Rechtsberatung** dar. Die Nutzung der errechneten Werte geschieht auf eigene Verantwortung. Abweichungen zu offiziellen familiengerichtlichen Berechnungen sind möglich.

## Lizenz

Dieses Projekt ist unter der [MIT-Lizenz](LICENSE) lizenziert.
