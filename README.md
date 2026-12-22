# attersee-level

Water level monitoring for Lake Attersee (Attersee, Upper Austria), gauge **Kammer** (HZB-Nr. 205351, HD-Nr. 5290, Hydrographischer Dienst Oberösterreich).

## `attersee_kammer_wasserstand.html`

Self-contained interactive graph (no internet or installation required) — download the file and open it in any browser.

- Water level and water temperature charts with mouse-wheel zoom, drag-to-pan, range buttons (10/20/50 years/all) and an overview navigation strip
- Reference lines: Niederwasser NW 126 cm, Mittelwasser MW 146 cm, Hochwasser HW1–HW100 (175–255 cm)
- Crosshair tooltips, Y-axis fit, and CSV export buttons (water level / temperature) for Excel/LibreOffice
- Latest raw reading badge (gauge zero 467.75 m ü.A.)

### Data coverage

| Series | Coverage | Source |
|---|---|---|
| Water level, validated daily means | 01/1977 – 18/05/2016 | [eHYD](https://ehyd.gv.at) (CC BY 4.0) |
| Monthly min/max | 1977 – 05/2016 | eHYD |
| Water temperature, monthly means | 1989 – 12/2023 | eHYD |
| Raw daily mean/min/max | last 12 months | [HD Oberösterreich](https://hydro.ooe.gv.at) (ungeprüfte Rohdaten) |

Note: the official open data has a gap for the water level between 19/05/2016 and 22/12/2025 (eHYD archive series ends in May 2016; HD OÖ online raw data only rolls 12 months back). The gap is shaded in the graph.

### Data sources (re-pull)

- eHYD CSV exports: `https://ehyd.gv.at/services/MessstellenExtraData/owf?id=205351&file=2` (daily means), `file=3`/`file=4` (monthly min/max), `file=5` (water temperature monthly means)
- HD OÖ raw data: `https://hydro.ooe.gv.at/daten/internet/stations/OG/5290/S/week.json` (15-min, 8 days), `S/year.json` (daily, 12 months), `WT/year.json`, `S/ltv.json` (reference values)
- Station metadata: `https://ehyd.gv.at/services/Messstellen/info?hzbnr=205351`

Data attribution: "Datenquelle: [ehyd.gv.at](https://ehyd.gv.at)" (CC BY 4.0, BMLUK/Bundesländer); raw data © Amt der Oö. Landesregierung – Hydrographischer Dienst OÖ.
