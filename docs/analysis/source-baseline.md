# Quellenstand am 04.12.2026

- [Levtos/prisma · e2745c11b3db4629ae7fdbd03fbc3271156c9fae](https://github.com/Levtos/prisma/tree/e2745c11b3db4629ae7fdbd03fbc3271156c9fae)
- [gunkl/ClimateAdvisor · bd787b3c90348c25fc17f47c4bfce307ddf92abd](https://github.com/gunkl/ClimateAdvisor/tree/bd787b3c90348c25fc17f47c4bfce307ddf92abd)
- [Levtos/cosmo · 6d4d8ae0950a348ec49910b38b1fc9b1a81188d3](https://github.com/Levtos/cosmo/tree/6d4d8ae0950a348ec49910b38b1fc9b1a81188d3)
- [Levtos/benni_climate_policy · 3bbe4fbcaf7015f13975721ff46bd35e11e53944](https://github.com/Levtos/benni_climate_policy/tree/3bbe4fbcaf7015f13975721ff46bd35e11e53944)
- [Levtos/traber · 1c8083f763197365ab7f38f0cfeacd8e2068733f](https://github.com/Levtos/traber/tree/1c8083f763197365ab7f38f0cfeacd8e2068733f)

Kuschel hatte beim Abruf keine Referenzen. Reproduktion mit `git checkout --detach <SHA>` im jeweiligen Klon. `gh issue list -R Levtos/benni_climate_policy --state all --limit 500` ergab sechs Issues. Issue-Kommentare sind veränderlich. Quellenbelege zu Tests bezeichnen vorhandene Tests oder im jeweiligen PR berichtete Läufe. Es gab keinen neuen Lauf gegen HA. Die Bestandsaufnahme deckt die Legacy-Issue-Liste vollständig ab. Die Entwicklungsdiskussionen in ClimateAdvisor und die Live-Veröffentlichung einzelner Prisma-Verträge sind nur teilweise geprüft.

## Grenzen der Prüfung

Issue-Labels bestätigen Testing mit Testbeleg für #35 und #37, Live mit Testbeleg für #30 sowie fehlende Evidenz für #24/#26. Der separate Abruf der aktuellen GitHub-Project-Felder war mit dem vorhandenen Leserecht nicht möglich (`read:project` fehlt). Die hier verwendeten Statusangaben stammen aus Issue-Labels und Kommentaren. Das [Modulregister](modulregister.md) führt statisch inventarisierte Dateien, Symbole und direkte Testbezüge auf. Die fachliche Tiefenprüfung konzentriert sich auf Wohnbereich, Bad, Temperaturmodell, Pilot und Ausführungsgrenze. UI, KI-Funktionen, alle indirekten Testpfade und die gesamte Upstream-Historie sind nicht vollständig semantisch geprüft.
