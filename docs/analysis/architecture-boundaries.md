# Zuständigkeiten und Entwicklungsfolge

Prisma bewertet Fakten, Zeitbezug, Konflikte, Herkunft und beobachtete Wirkung. Traber projiziert veröffentlichte Verträge, transportiert die Herkunftsanmeldung und liefert Wirkungsbelege. Kuschel übersetzt belastbare Fakten in Bedarf, Profil, Ziel und befristeten Wunsch. Kuschel-Cosmo prüft technische Zulässigkeit, führt aus, begrenzt Wiederholungen und ordnet Readback dem Versuch zu. Ein bestätigter Transport oder passender Istwert allein beweist keine Kausalität. [#2](https://github.com/Levtos/cosmo/issues/2) · [PR 8](https://github.com/Levtos/cosmo/pull/8) · [#263](https://github.com/Levtos/prisma/issues/263) · [#2](https://github.com/Levtos/traber/issues/2)

Das Epic stellt Cosmo technisch zuerst bereit und schließt anschließend die bestehende Policy an. Nach der Entscheidung vom 04.12. wird zuerst Kuschels Fachlogik stabilisiert. Cosmo folgt aus den tatsächlichen Anforderungen. Gemeinsamer Entwurf und spätere Anpassung bleiben möglich. Die Bauform bleibt offen. Der Pilot durchläuft anschließend Schattenbetrieb, kontrollierten Schreiberwechsel und Live-Abnahme. [#1](https://github.com/Levtos/cosmo/issues/1) · [#9](https://github.com/Levtos/cosmo/issues/9)

| Benötigter Fakt | Beleg und Grenze |
|---|---|
| Schlafphase und Weckbeginn | [0033-wake-planning-staged-evaluation.md](https://github.com/Levtos/prisma/blob/e2745c11b3db4629ae7fdbd03fbc3271156c9fae/docs/adr/0033-wake-planning-staged-evaluation.md) und [#61](https://github.com/Levtos/prisma/issues/61) dokumentieren die Semantik. Live-Qualität pro Phase offen. |
| Raumtemperatur, Frische, Öffnungsgruppe | [ha-interface.md](https://github.com/Levtos/prisma/blob/e2745c11b3db4629ae7fdbd03fbc3271156c9fae/docs/ha-interface.md) beschreibt die Schnittstelle. Zugeordnete Pilotverträge und ihr veröffentlichter Stand sind einzeln zu belegen. |
| Duschbeginn | Die Legacy-Integration konsumiert eine konfigurierte Erkennung. Durchgängiger veröffentlichter Prisma-/Traber-Vertrag offen. [#9](https://github.com/Levtos/cosmo/issues/9) |
| Ausführungswirkung | [#263](https://github.com/Levtos/prisma/issues/263) und [#2](https://github.com/Levtos/traber/issues/2) sind Abhängigkeiten. Versuch, Ziel und beobachteter absoluter Sollwert müssen zusammenpassen. |

Technische Wiederholung oder manuelle Schreibsperre gehören zu Kuschel-Cosmo. Ob nach Ende einer Sperre weiterhin Wärmebedarf besteht, entscheidet Kuschel neu. Ein konfigurierter Alarm am Vorabend darf keine unabhängige Schlafphasenermittlung durch Kuschel auslösen.

## Implementierungsbelege an der Schnittstelle

Das Prisma-Schema ordnet `climate.thermostat` die Temperatur, `opening_zone.facts` den Hauptwert `unclear` und `sleep.state_view` den Hauptwert `value` zu. Die HA-Spezifikation führt die Ventilstellung als Nebenfeld und den Status von `wake.plan_view` auf. Die Existenz des Schemas beantwortet weder die Belegung für einen bestimmten Raum noch die Qualität einer einzelnen Meldung. [Schema](https://github.com/Levtos/prisma/blob/e2745c11b3db4629ae7fdbd03fbc3271156c9fae/src/core_contracts/schema.py) · [HA-Schnittstelle](https://github.com/Levtos/prisma/blob/e2745c11b3db4629ae7fdbd03fbc3271156c9fae/docs/ha-interface.md)

Trabers `Projection` trennt Verfügbarkeit und Frische. Nach Verbindungsabbruch kann der Cache innerhalb der standardmäßigen 120 Sekunden weiter verfügbar sein. `fresh` setzt bereits eine bestehende Verbindung voraus. Eingehende Publikationen werden unter anderem auf Installationsidentität, gültige Epoche und Sequenz geprüft. Eine noch sichtbare Entität während der Nachfrist darf deshalb für den Pilot keine neue Wärmefreigabe auslösen. Veröffentlichung, belegte Herkunft und Live-Wirkung je Pilotziel bleiben offen. [Projektionscode](https://github.com/Levtos/traber/blob/1c8083f763197365ab7f38f0cfeacd8e2068733f/custom_components/traber/projection.py)
