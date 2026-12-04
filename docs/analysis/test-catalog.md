# Prüfszenarien

Die folgenden Fälle sind Vorschläge für den Prüfstand. Die Fachregel im [Katalog](logic-catalog.md) liefert das Soll, offene Entscheidungen sind vor einem verbindlichen Golden Scenario zu klären.

| Fall | Logik | Eingabe oder Ereignisfolge |
|---|---|---|
| P01 | L01 | Eine offene Küche und ein geschlossenes Wohnzimmer, anschließend alle zuverlässig geschlossen. |
| P02 | L02 | Regen bei heller Sonne, fehlender Realwert, veraltete Prognose. |
| P03 | L03 | Gleiche Raumtemperatur bei kaltem Boden und heißem Heizkörper. |
| P04 | L04 | Aus, bestätigter Bedarf, Profil gerade freigegeben. Mit und ohne Öffnungssperre wiederholen. |
| P05 | L05 | Saisonwechsel mit aktivem Boost, anschließend Coordinator neu aufbauen. |
| P06 | L06 | Wach vor dem Wecker und eingeschalteter Wecker bei pre_sleep. |
| P07 | L07 | Nacht mit kaltem Bad sowie Überschreitung der Ausschaltgrenze. |
| P08 | L08 | Waking → Vorwärmen → Duschbeginn → reguläres Profil, danach erneute Wachmeldung. |
| P09 | L09 | Hohe relative Feuchte im kühlen Bad bei geringer absoluter Feuchtedifferenz. |
| P10 | L10 | Ausgekühlte Gebäudemasse und warme Raumluft bei Heizende. |
| P11 | L11 | Heizbeginn und Nachlauf nach Abschaltung. Grenzwert τ=0,06 h. |
| P12 | L12 | Neuer Sensor oder fehlende Heizstarts trotz ausreichender Datenzeit. |
| P13 | L13 | Knapp erreichbare Zieltemperatur vor Wachbeginn. Keine vorzeitige Pilotfreigabe. |
| P14 | L14 | Manueller Sollwertwechsel zwischen Wunsch und Rückmeldung. |
| P15 | L15 | Transport quittiert, Readback fehlt oder kommt vom vorigen Versuch. |
| P16 | L16 | Einzelnen Heizkörper anregen und Nachbarraum gegen unabhängige Prognose prüfen. |
| P17 | L17 | Fenster wieder zu, Raum fällt unter Einschaltgrenze, alte Sperre noch aktiv. |
| P18 | L18 | Prognose fehlt oder wechselt bei identischer aktueller Außentemperatur. |
| P19 | L19 | Upgrade mit explizitem altem Badwert und mit ungesetzter Option. |
| P20 | L20 | Neustart bei warmem Emitter, abgelaufener Anforderung und verspätetem Readback. |
| P21 | L21 | Kaltes Zimmer bei aktiv heizendem Gerät gegen gleich kaltes Zimmer ohne Aktivität vergleichen. |
| P22 | L22 | Vier kurze Heizläufe in einer überwiegend inaktiven Stunde mit Rohdaten vergleichen. |
| P23 | L23 | Rückkehr aus Urlaub mit unzuverlässiger Anwesenheitsmeldung und aktivem manuellen Eingriff. |
| P24 | L24 | Temperatur exakt an der Eintrittsgrenze und knapp darunter. Sensorausfall 14 und 16 min. |

Für L11–13 lassen sich die upstream geführten Golden Scenarios `emitter_preheat_starts_earlier_1775`, `emitter_setback_starts_before_bedtime_1775` und `emitter_setback_forced_air_control_1775` verwenden. Der letzte Fall ist die Negativkontrolle. [Simulationsdaten](https://github.com/gunkl/ClimateAdvisor/tree/bd787b3c90348c25fc17f47c4bfce307ddf92abd/tools/simulations/golden)

Für L04/L05 zuerst [Saisontests](https://github.com/Levtos/benni_climate_policy/blob/3bbe4fbcaf7015f13975721ff46bd35e11e53944/tests/test_seasonal_boost.py) und für L07/L09 [Badtests](https://github.com/Levtos/benni_climate_policy/blob/3bbe4fbcaf7015f13975721ff46bd35e11e53944/tests/test_bathroom.py) gegen die gewünschten Fachentscheidungen abgleichen. Für L12 Training zeitlich vor den Testzeitraum legen. Nur beim Start verfügbare Prognosen verwenden. Fehler in °C, Überschwingen und Zeit bis ins Komfortband getrennt auswerten. Für L15 vor jedem Live-Schritt Schattendurchlauf ohne Geräteaufruf. Der spätere Live-Test erfordert einen rücklesbaren Sollwert, korrelierten Beleg und bestätigten Rückweg.
