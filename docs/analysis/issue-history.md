# Historische Befunde

| Legacy-Issue | Entscheidung und heutige Konsequenz | Nachweis |
|---|---|---|
| [#24](https://github.com/Levtos/benni_climate_policy/issues/24) | Doppelimport zu #26. Schließung durch Triage. Ein gemeinsamer thermischer Kontext war zurückgestellt. L01/L02 nur einmal führen. | Kommentar zur Triage, keine Verhaltensänderung |
| [#26](https://github.com/Levtos/benni_climate_policy/issues/26) | Kanonische Faktenquelle und Consumer-Cutover offen. Alle relevanten Öffnungen müssen zuverlässig geschlossen sein, eine Batteriewarnung allein sperrt nicht. Thermische Deutung bleibt bei der Policy. | Verweis auf [#21](https://github.com/Levtos/benni-core-state/issues/21) und [PR 23](https://github.com/Levtos/benni-core-state/pull/23). Keine Live-Abnahme des Cutovers belegt. |
| [#30](https://github.com/Levtos/benni_climate_policy/issues/30) | Öffnungs-Failsafe und Apply-Toggle ohne Reload. Freigabeverlust muss den normalen Hold überstimmen. | [PR 31](https://github.com/Levtos/benni_climate_policy/pull/31), 147 Tests im Issue berichtet. Installation v0.1.10 bestätigt, konkrete Verhaltensbeobachtung im letzten Kommentar offen. |
| [#33](https://github.com/Levtos/benni_climate_policy/issues/33) | Lastenheft v4 trennt Raumziel und Ventilstellwert und sieht Entfall des Boosts vor. U0 benötigt Freigabe. U1–U8 haben Vertrags- und Profilabhängigkeiten. | [PR 32](https://github.com/Levtos/benni_climate_policy/pull/32) ist Spezifikation. Der weiter gepflegte Boost in [PR 39](https://github.com/Levtos/benni_climate_policy/pull/39) widerspricht einer Lesart als bereits abgeschlossener Umbau. |
| [#35](https://github.com/Levtos/benni_climate_policy/issues/35) | Saisonverbot muss auch gespeicherte Boosttimer und Hysterese abräumen. Verbotener Boost überlebte vorher einzelne Übergänge. | [PR 36](https://github.com/Levtos/benni_climate_policy/pull/36), 11 der 33 neuen Tests scheiterten gegen die alte Basis. 180 Tests nach Korrektur bestanden, Live offen. [PR 39](https://github.com/Levtos/benni_climate_policy/pull/39) ergänzt Wiederaufbau und Saisonwechsel. |
| [#37](https://github.com/Levtos/benni_climate_policy/issues/37) | Zu kühles Bad. Grundwärme und frei wählbares Komfortfenster angehoben, gültige gespeicherte Optionen haben weiter Vorrang. | [PR 38](https://github.com/Levtos/benni_climate_policy/pull/38), 228 Tests laut CI-Bericht. Installation, Optionen und tatsächlicher Komfort offen. 22/23 °C sind Legacy-Defaults, keine beschlossenen Kuschel-Bänder. |

Weitere einschlägige Regressionen sind Selbstreferenz der Wetterauflösung ([PR 16](https://github.com/Levtos/benni_climate_policy/pull/16)), sicherheitsbedingte Absenkung beim Schreiben ([PR 21](https://github.com/Levtos/benni_climate_policy/pull/21)) und unnötiges Warten beim Übergang von Aus zu Spar trotz bestätigtem Bedarf ([PR 39](https://github.com/Levtos/benni_climate_policy/pull/39)). Letzterer berichtet 245 erfolgreiche Tests. Diese Zahlen sind historische CI-Belege.

ClimateAdvisor [#1775](https://github.com/gunkl/ClimateAdvisor/issues/1775) begann mit abweichenden realen v3/v4-Prognosen und Hybridheizung. Die Timeline verknüpft unter anderem [PR 1778](https://github.com/gunkl/ClimateAdvisor/pull/1778), [PR 1786](https://github.com/gunkl/ClimateAdvisor/pull/1786), [PR 1799](https://github.com/gunkl/ClimateAdvisor/pull/1799), [PR 1810](https://github.com/gunkl/ClimateAdvisor/pull/1810) und [PR 1811](https://github.com/gunkl/ClimateAdvisor/pull/1811). Für Kuschel bleibt der Gegenvergleich mit träger Sensorik wichtig. Eine Beobachtung aus einem anderen Haus ist keine Pilotabnahme.

## Entwicklungslinie von ClimateAdvisor #1775

| Integrierter PR | Änderung und Konsequenz für den Prüfstand |
|---|---|
| [1778](https://github.com/gunkl/ClimateAdvisor/pull/1778) | Kurze Öffnungen unter zwei Minuten verwerfen einen Heizzyklus beim Lernen nicht mehr. Die Toleranz gilt für Trainingsdaten. Eine Übernahme als Öffnungsfreigabe wäre fachlich falsch (L01/L12). |
| [1779](https://github.com/gunkl/ClimateAdvisor/pull/1779) | Fehlbeschriftete °F/h als °C/h korrigiert. Differenzen, Anzeigen und Diagnose mit Testwerten absichern (L10/L12). |
| [1780](https://github.com/gunkl/ClimateAdvisor/pull/1780) | V4 bewertet nur vom Gerät unterstützte Betriebsarten. Fehlende Kühlung darf eine reine Heizung nicht abwerten (L12). |
| [1781](https://github.com/gunkl/ClimateAdvisor/pull/1781) | Beobachtungsmodus prognostiziert die tatsächlichen Thermostatziele. Eine externe Sollwertänderung ist dort kein Override gegen einen eigenen Schreibversuch (L14/L15). |
| [1783](https://github.com/gunkl/ClimateAdvisor/pull/1783) | Nachweis eines höher auflösenden Begleitsensors überlebt Neustart. Quellenwechsel benötigt belegte Eignung (L03/L20). |
| [1784](https://github.com/gunkl/ClimateAdvisor/pull/1784) | Offline-Emitter und Backtest eingeführt. Erst gegen die unmittelbare Heizung vergleichen (L10/L11). |
| [1786](https://github.com/gunkl/ClimateAdvisor/pull/1786) | Systemart und paralleles Schattenlernen eingeführt (L12). |
| [1793](https://github.com/gunkl/ClimateAdvisor/pull/1793) | Anzeigenamen der Engine geändert. Dauerhafte Zuordnung über die Engine-ID führen (L19). |
| [1794](https://github.com/gunkl/ClimateAdvisor/pull/1794) | HA-Testumgebung mit Heizkörperhaus, reiner Heizung, Celsius und verschiedenen Auflösungen. Testinstallation und häuslicher Wirknachweis bleiben getrennte Belege (L11/L15). |
| [1799](https://github.com/gunkl/ClimateAdvisor/pull/1799) | Emitter als primäre oder vergleichende Engine wählbar. Keine automatische Ableitung des Heizsystems aus dem Fit (L11/L12). |
| [1804](https://github.com/gunkl/ClimateAdvisor/pull/1804) | Simulationsanlage mit optionaler Emitterzeitkonstante. Warmluft als Negativkontrolle behalten (L11). |
| [1808](https://github.com/gunkl/ClimateAdvisor/pull/1808) | Früherer Heizbeginn und eigene Startparameter für Fußbodenheizung (L13). |
| [1810](https://github.com/gunkl/ClimateAdvisor/pull/1810) | Zeitlinie trägt Restwärme weiter, frühere Nachtabsenkung berücksichtigt Ausrollen (L13). |
| [1811](https://github.com/gunkl/ClimateAdvisor/pull/1811) | Raumsensor veröffentlicht Bedarf für externe Ventilautomation. Beispiele für Ventile und Fußbodenkreise belegen keine interne Kopplungsregel (L16). |
