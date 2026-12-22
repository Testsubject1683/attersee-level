# attersee-level

Water level monitoring for Lake Attersee (Attersee, Upper Austria), gauge **Kammer** (HZB-Nr. 205351, HD-Nr. 5290, Hydrographischer Dienst Oberösterreich).

## `attersee_kammer_wasserstand.html`

Interactive graph — download the file and open it in any browser. No installation is required. The app fetches the latest 48 hours of 15-minute measurements directly from the official Upper Austrian OGD service every 15 minutes; the validated history and 12-month daily series are embedded as an offline fallback.

- Live water level and water temperature charts with mouse-wheel zoom down to hours, drag-to-pan, range buttons (10/20/50 years/all) and an overview navigation strip
- Manual refresh button and live/offline status indicator; failed refreshes preserve the last successful data
- Reference lines: Niederwasser NW 126 cm, Mittelwasser MW 146 cm, Hochwasser HW1–HW100 (175–255 cm)
- Crosshair tooltips, Y-axis fit, and CSV export buttons (including live values) for Excel/LibreOffice
- Latest raw reading badge (gauge zero 467.75 m ü.A.)

### Data coverage

| Series | Coverage | Source |
|---|---|---|
| Water level, validated daily means | 01/1977 – 18/05/2016 | [eHYD](https://ehyd.gv.at) (CC BY 4.0) |
| Monthly min/max | 1977 – 05/2016 | eHYD |
| Water temperature, monthly means | 1989 – 12/2023 | eHYD |
| Raw daily mean/min/max (embedded snapshot) | last 12 months at generation time | [HD Oberösterreich](https://hydro.ooe.gv.at) (ungeprüfte Rohdaten) |
| Live 15-minute water level and temperature | latest 48 hours, refreshed every 15 minutes | [Land OÖ OGD](https://www.land-oberoesterreich.gv.at/files/ogd/hydro/) (ungeprüfte Rohdaten) |

Note: the official open data has a gap for the water level between 19/05/2016 and 22/12/2025 (eHYD archive series ends in May 2016; HD OÖ online raw data only rolls 12 months back). The gap is shaded in the graph.

### Live service and data sources

The browser directly fetches these CORS-enabled official ZRXP text exports and parses the `SANR 5290` (Kammer) segments:

- Water level: `https://www.land-oberoesterreich.gv.at/files/ogd/hydro/HDOOE_Export_OG.zrxp`
- Water temperature: `https://www.land-oberoesterreich.gv.at/files/ogd/hydro/HDOOE_Export_WT.zrxp`
- Format documentation: `https://www.land-oberoesterreich.gv.at/files/ogd/hydro/ogw_beschreibung.pdf` (last 48 hours, 15-minute values, timestamps MEZ/UTC+1, `-777` means missing)

Additional sources used for the embedded snapshot:

- eHYD CSV exports: `https://ehyd.gv.at/services/MessstellenExtraData/owf?id=205351&file=2` (daily means), `file=3`/`file=4` (monthly min/max), `file=5` (water temperature monthly means)
- HD OÖ raw data: `https://hydro.ooe.gv.at/daten/internet/stations/OG/5290/S/week.json` (15-min, 8 days), `S/year.json` (daily, 12 months), `WT/year.json`, `S/ltv.json` (reference values)
- Station metadata: `https://ehyd.gv.at/services/Messstellen/info?hzbnr=205351`

The eHYD CSV and HD OÖ JSON endpoints do not send browser CORS headers, so those series remain embedded rather than being fetched directly by the HTML file.

Data attribution: "Datenquelle: [ehyd.gv.at](https://ehyd.gv.at)" (CC BY 4.0, BMLUK/Bundesländer); raw data © Amt der Oö. Landesregierung – Hydrographischer Dienst OÖ.
