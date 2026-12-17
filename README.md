# Ströer Leadgenerator Baden-Württemberg

Web-App zur Recherche, Bewertung und Verwaltung von B2B-Leads in Baden-Württemberg.

## Funktionen
- Volltextsuche, Stadt-/Branchenfilter und Akquise-Status
- Priorisierung nach Ströer-Werbepotenzial und Vorschläge für passende Werbeprodukte
- Einzelrecherche oder BW-Städtepaket (mehrere größere Städte nacheinander)
- Übernahme öffentlich kartierter OSM-Gewerbeobjekte mit vorhandenen Website-/Telefon-/E-Mail-Tags
- CSV-Import und CSV-Export
- Manuelle Lead-Erfassung und Bearbeitung
- Lokale Speicherung im Browser (localStorage); kein Server und keine Zugangsdaten erforderlich

## Start
Öffne index.html lokal im Browser oder veröffentliche das Repository über GitHub Pages:
1. Repository → Settings → Pages
2. Deploy from a branch → main → / (root)
3. Speichern.

## Datenabdeckung und Grenzen
Es gibt keine einzelne öffentlich zugängliche, vollständige Echtzeitliste sämtlicher Unternehmen in Baden-Württemberg. Das BW-Städtepaket fragt einen definierten Satz größerer Städte und ausgewählte OSM-Gewerbetypen nacheinander ab. Es erfasst damit ausdrücklich NICHT alle Gemeinden und NICHT alle Unternehmen. OpenStreetMap ist community-gepflegt; Abdeckung, Aktualität und Kontaktdaten variieren. Entscheider-/Geschäftsführerdaten werden nicht aus OSM bezogen oder erfunden. Für eine umfassende Abdeckung sind zusätzliche rechtmäßig nutzbare Datenlieferanten oder Registerzugänge erforderlich.

Weitere Recherchequellen:
- https://www.openstreetmap.org/
- https://www.unternehmensregister.de/
- https://www.statistik-bw.de/volkswirtschaft-und-branchen/gesamtwirtschaft-und-konjunktur/unternehmensregister/

## Recht & Datenschutz
Öffentlich sichtbare Kontaktdaten sind nicht automatisch für jede Werbeansprache freigegeben. Vor Nutzung sind Quelle, Nutzungsbedingungen, DSGVO sowie die Regeln für Telefon- und E-Mail-Werbung (insbesondere UWG) zu prüfen. Die App führt keine automatische Kontaktaufnahme aus.
