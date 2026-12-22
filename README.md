# attersee-level

Water level and temperature monitoring for Lake Attersee (Upper Austria), using official data from the Hydrographischer Dienst Oberösterreich and eHYD.

## `attersee_kammer_wasserstand.html`

Interactive graph — download the file and open it in any browser. No installation is required. The filename is retained for compatibility; the app now includes a **station selector** with three Attersee gauges:

- **Kammer** — HD 5290, HZB 205351
- **Unterach am Attersee** — HD 5210, HZB 205328
- **Weißenbach am Attersee (Seepegel)** — HD 5250, HZB 216002

Switching stations updates the metadata, historical series, reference levels, gauge zero, live station ID, charts, and CSV exports together.

- Live water level and temperature charts with mouse-wheel zoom down to hours, drag-to-pan, range buttons, and an overview navigation strip
- Latest 48 hours of 15-minute measurements fetched directly from the official Upper Austrian OGD service every 15 minutes
- Manual refresh and live/offline status; failed refreshes preserve the last successful data, and stale responses cannot overwrite a newly selected station
- Station-specific NW/MW/HW reference lines, crosshair tooltips, Y-axis fit, and CSV exports including live values
- Embedded validated history and 12-month daily snapshots as offline fallback

### Station data coverage

| Station | Validated water level history | Validated temperature history |
|---|---|---|
| Kammer | Daily means and monthly min/max, 01/1977 – 18/05/2016 | Monthly means, 1989 – 12/2023 |
| Unterach am Attersee | Daily means and monthly min/max, 01/1977 – 14/01/2016 | No eHYD monthly series; recent raw data and live values |
| Weißenbach am Attersee (Seepegel) | No historical eHYD water-level series; recent raw data and live values | Monthly means, 06/2018 – 12/2023 |

All three stations include an embedded 12-month raw daily snapshot and live 15-minute data. Coverage gaps are identified in the app and shaded where applicable.

### Live service

The browser directly fetches these CORS-enabled official ZRXP text exports and parses the segment for the selected station (`SANR 5290`, `5210`, or `5250`):

- Water level: `https://www.land-oberoesterreich.gv.at/files/ogd/hydro/HDOOE_Export_OG.zrxp`
- Water temperature: `https://www.land-oberoesterreich.gv.at/files/ogd/hydro/HDOOE_Export_WT.zrxp`
- Format documentation: `https://www.land-oberoesterreich.gv.at/files/ogd/hydro/ogw_beschreibung.pdf` (last 48 hours, 15-minute values, timestamps MEZ/UTC+1, `-777` means missing)

### Embedded snapshot sources

- eHYD station metadata and CSV exports: `https://ehyd.gv.at/services/Messstellen/info?hzbnr=<HZB>` and `https://ehyd.gv.at/services/MessstellenExtraData/owf?id=<HZB>&file=<N>`
- HD OÖ station data: `https://hydro.ooe.gv.at/daten/internet/stations/OG/<HD>/S/year.json`, `S/week.json`, `WT/year.json`, `WT/week.json`, and `S/ltv.json`

The eHYD CSV and HD OÖ JSON endpoints do not send browser CORS headers, so those series remain embedded rather than being fetched directly by the HTML file.

Data attribution: "Datenquelle: [ehyd.gv.at](https://ehyd.gv.at)" (CC BY 4.0, BMLUK/Bundesländer); raw data © Amt der Oö. Landesregierung – Hydrographischer Dienst OÖ.
