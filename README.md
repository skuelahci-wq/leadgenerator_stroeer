# Ströer Leadgenerator Baden-Württemberg

Web-App zur Recherche, Bewertung und Verwaltung von B2B-Leads in Baden-Württemberg.

## Funktionen
- Volltextsuche, Stadt-/Branchenfilter und Akquise-Status
- Priorisierung nach Ströer-Werbepotenzial und Vorschläge für passende Werbeprodukte
- Einzelrecherche oder BW-Städtepaket über OpenStreetMap/Overpass
- Entscheidermanagement je Unternehmen: Name, Funktion, geschäftliche Durchwahl, geschäftliche E-Mail, Kontaktquelle, Quellen-URL und Prüfdatum
- Direkter öffentlicher Suchlink für Geschäftsführer-/Ansprechpartner-Recherche je Unternehmen
- CSV-Import und CSV-Export inklusive Entscheiderfeldern
- Manuelle Lead-Erfassung und Bearbeitung
- Lokale Speicherung im Browser (localStorage); kein Server und keine Zugangsdaten erforderlich

## Start
Öffne index.html lokal im Browser oder veröffentliche das Repository über GitHub Pages:
1. Repository → Settings → Pages
2. Deploy from a branch → main → / (root)
3. Speichern.

## Entscheiderdaten
Die App stellt Felder und Rechercheverknüpfungen zur Dokumentation von Entscheidern bereit. Sie sammelt oder verifiziert keine personenbezogenen Daten automatisch und enthält keine erfundenen Geschäftsführer oder Kontaktdaten. Nutze für jeden Eintrag eine belastbare öffentliche Quelle und speichere das Prüfdatum. Der Suchlink öffnet eine Websuche, deren Treffer du selbst prüfen musst.

## Datenabdeckung und Grenzen
Es gibt keine einzelne öffentlich zugängliche, vollständige Echtzeitliste sämtlicher Unternehmen in Baden-Württemberg. Das BW-Städtepaket fragt einen definierten Satz größerer Städte und ausgewählte OSM-Gewerbetypen nacheinander ab. Es erfasst damit ausdrücklich NICHT alle Gemeinden und NICHT alle Unternehmen. OpenStreetMap ist community-gepflegt; Abdeckung, Aktualität und Kontaktdaten variieren. Für eine umfassende Abdeckung sind zusätzliche rechtmäßig nutzbare Datenlieferanten oder Registerzugänge erforderlich.

Weitere Recherchequellen:
- https://www.openstreetmap.org/
- https://www.unternehmensregister.de/
- https://www.statistik-bw.de/volkswirtschaft-und-branchen/gesamtwirtschaft-und-konjunktur/unternehmensregister/

## Recht & Datenschutz
Öffentlich sichtbare Kontaktdaten sind nicht automatisch für jede Werbeansprache freigegeben. Vor Nutzung sind Quelle, Nutzungsbedingungen, DSGVO sowie die Regeln für Telefon- und E-Mail-Werbung (insbesondere UWG) zu prüfen. Die App führt keine automatische Kontaktaufnahme aus.
