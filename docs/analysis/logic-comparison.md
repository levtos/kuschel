# Vergleich und Übernahmepotenzial

| ID | Gegenstand | Bestand im untersuchten Ausschnitt | Empfehlung |
|---|---|---|---|
| L01 | Öffnungsfreigabe | Unterschiedliche Teilumsetzungen | Kombinieren |
| L02 | Thermisch wirksame Außentemperatur | Unterschiedliche Teilumsetzungen | Unterschiedlich, mit Anpassung vergleichen |
| L03 | Raumkomfort und Ziel | Unterschiedliche Teilumsetzungen | Kombinieren |
| L04 | Wärmebedarf und Haltezeit | Unterschiedliche Teilumsetzungen | Legacy-Regel beibehalten |
| L05 | Saison und Boost | Unterschiedliche Teilumsetzungen | Entscheidung offen |
| L06 | Schlaf und Anwesenheit | Unterschiedliche Teilumsetzungen | Unveränderte Ermittlung unvereinbar |
| L07 | Grundwärme im Bad | Legacy | Legacy adaptieren |
| L08 | Duschvorwärmen | Pilotregel in beiden unbelegt | Neue Fachregel plus adaptierbare Vorlaufzeit |
| L09 | Feuchte und Lüfter | Unterschiedliche Teilumsetzungen | Legacy plus Faktenadapter |
| L10 | Gebäudemasse und Wärmeverlust | ClimateAdvisor | Mit Datenadapter übernehmen |
| L11 | Heizkörperträgheit | ClimateAdvisor | Physikkern mit Abhängigkeiten übernehmen |
| L12 | Modellgüte und Schattenvergleich | ClimateAdvisor | Mit Anpassung übernehmen |
| L13 | Vorlauf und frühe Absenkung | Unterschiedliche Teilumsetzungen | Modell mit Legacy-Fallback prüfen |
| L14 | Manuelle Übersteuerung und Geräteschreiben | Unterschiedliche Teilumsetzungen | Fachintegration und Schreiber trennen |
| L15 | Readback und Diagnose | Unterschiedliche Teilumsetzungen | Mit Herkunft und Versuchsbezug ergänzen |
| L16 | Raumübergreifende Wärmeverteilung | Kopplung in beiden unbelegt | Zusätzlich entwickeln, falls messbar |
| L17 | Lüftung und Wiedereinstieg | Unterschiedliche Teilumsetzungen | Kombinieren |
| L18 | Wetterprognose und Tagesplanung | Unterschiedliche Teilumsetzungen | Mit Anpassung übernehmen |
| L19 | Tuning und gespeicherte Optionen | Unterschiedliche Teilumsetzungen | Kombinieren |
| L20 | Neustart und Archiv | Unterschiedliche Teilumsetzungen | Getrennte Restore-Regeln festlegen |
| L21 | Komfortstörung | ClimateAdvisor | Mit Zeit- und Aktivitätsadapter übernehmen |
| L22 | Effizienzbewertung | ClimateAdvisor | Auswertung adaptieren, Energie separat messen |
| L23 | Urlaub und Abwesenheit | ClimateAdvisor | Nur bei vereinbartem Profil übernehmen |
| L24 | Raumbedarf mit Hysterese | ClimateAdvisor, alternative Hysterese in Legacy | Reinen Kern mit strenger Prisma-Frische adaptieren |

Bei Codeübernahme aus ClimateAdvisor MIT-Vermerk einschließlich Copyright erhalten. Für die Legacy-Policy lieferte GitHub keine erkannte Lizenz. Vor Veröffentlichung kopierter Legacy-Teile die Rechte klären. Der Vergleich begründet keine pauschale Übernahme von Integrationscode.
