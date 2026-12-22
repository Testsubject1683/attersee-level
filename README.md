# attersee-level

Water level and temperature monitoring for Lake Attersee (Upper Austria), using official data from the Hydrographischer Dienst Oberösterreich, eHYD, and the Hydrographisches Jahrbuch.

## `attersee_kammer_wasserstand.html`

Interactive graph — download the file and open it in any browser. No installation is required. The filename is retained for compatibility; the app includes a **station selector** with three Attersee gauges:

- **Kammer** — HD 5290, HZB 205351
- **Unterach am Attersee** — HD 5210, HZB 205328
- **Weißenbach am Attersee (Seepegel)** — HD 5250, HZB 216002

Switching stations updates the metadata, historical series, reference levels, gauge zero, live station ID, charts, and CSV exports together.

- Live water level and temperature charts with mouse-wheel zoom down to hours, drag-to-pan, range buttons, and an overview navigation strip
- Responsive phone layout with adaptive chart geometry, 44-pixel touch targets, wrapping controls and legends, and screen-clamped tooltips
- Mobile +/− zoom buttons, one-finger horizontal panning, two-finger pinch zoom, touch overview navigation, and tap-to-show values; vertical swipes remain available for page scrolling
- Latest 48 hours of 15-minute measurements fetched directly from the official Upper Austrian OGD service every 15 minutes
- Manual refresh and live/offline status; failed refreshes preserve the last successful data, and stale responses cannot overwrite a newly selected station
- Station-specific NW/MW/HW reference lines, crosshair tooltips, Y-axis fit, and CSV exports including live values and per-series source labels
- Embedded validated history, yearbook daily tables, and 12-month daily snapshots as offline fallback

### Mobile use

On a phone, use one finger to pan horizontally and two fingers to pinch zoom. Tap a chart to inspect values; drag gestures do not open the popup. The overview strip supports touch as well, and the +/− buttons provide an alternative to pinch zoom. Charts and controls adapt at narrow widths, including 320-pixel screens, while vertical swipes can still scroll the page.

### Station data coverage

| Station | Water-level history | Temperature history |
|---|---|---|
| Kammer | eHYD daily means and monthly min/max, 01/1977 – 18/05/2016; Hydrographisches Jahrbuch daily means fill 19/05/2016 – 31/12/2023 | eHYD monthly means, 1989 – 12/2023; yearbook daily means, 2016 – 2023 |
| Unterach am Attersee | eHYD daily means and monthly min/max, 01/1977 – 14/01/2016; yearbook daily means fill 15/01/2016 – 31/12/2023 | No eHYD monthly or yearbook daily series; recent raw data and live values |
| Weißenbach am Attersee (Seepegel) | No historical water-level series in eHYD or the available yearbook PDFs; recent raw data and live values | eHYD monthly means, 06/2018 – 12/2023; yearbook daily means, 2021 – 2023 |

All three stations include an embedded 12-month raw daily snapshot and live 15-minute data. The remaining **2024–2025** gap is identified in the app and shaded where applicable; no values are interpolated.

Where eHYD and a yearbook PDF overlap in 2016, the existing eHYD value is retained and the yearbook value is not duplicated. Yearbook-filled water-level rows and all yearbook daily temperature rows carry the source label **Hydrographisches Jahrbuch** in tooltips and CSV exports. Monthly eHYD temperatures and daily yearbook temperatures are separate series, so their different time resolutions remain explicit.

### Hydrographisches Jahrbuch PDFs

The official entry points are:

- [Yearbook search and station selection](https://wasser.gv.at/hydjb/search/search.xhtml)
- [BMLUK explanation of the digital yearbook](https://www.bmluk.gv.at/themen/wasser/wasser-oesterreich/hydrographie/der-weg-zu-den-daten/digJBneu.html)
- Direct download pattern: `https://wasser.gv.at/hydjb/rest/messstelle?jahr=YYYY&hzbnr=STATION`

The following official PDFs were parsed from their embedded PDF text layer. The daily tables were checked for complete calendar rows, invalid-date cells, known checkpoint values, and consistency with the published monthly means (allowing for rounding).

| Station / contents | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 |
|---|---|---|---|---|---|---|---|---|
| Kammer — water level and temperature | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2016&hzbnr=205351) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2017&hzbnr=205351) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2018&hzbnr=205351) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2019&hzbnr=205351) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2020&hzbnr=205351) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2021&hzbnr=205351) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2022&hzbnr=205351) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2023&hzbnr=205351) |
| Unterach — water level | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2016&hzbnr=205328) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2017&hzbnr=205328) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2018&hzbnr=205328) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2019&hzbnr=205328) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2020&hzbnr=205328) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2021&hzbnr=205328) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2022&hzbnr=205328) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2023&hzbnr=205328) |
| Seepegel — temperature only | — | — | — | — | — | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2021&hzbnr=216002) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2022&hzbnr=216002) | [PDF](https://wasser.gv.at/hydjb/rest/messstelle?jahr=2023&hzbnr=216002) |

For Seepegel, the 2016–2020 station requests returned HTTP 500; the available 2021–2023 PDFs contain water-temperature tables, not a water-level series. Requests for all three stations for 2024 and 2025 also returned HTTP 500, so those years are not represented as yearbook data here.

For 2024–2025, higher-resolution exports, or additional stations, the official route is the [BMLUK data-request page](https://www.bmluk.gv.at/themen/wasser/wasser-oesterreich/hydrographie/der-weg-zu-den-daten/Datenbestand_Bezug.html). It describes free-of-charge ASCII exports from **HYDRAMS** on request, subject to conditions; requests should identify the station, parameter, temporal resolution, and period. The official contact listed there is `wasserhaushalt@bmluk.gv.at`. No request email has been sent by this project. The [September 2024 flood analysis](https://www.land-oberoesterreich.gv.at/Mediendateien/Formulare/Dokumente%20UWD%20Abt_WW/Analyse%20des%20Hochwasserereignisses_2024_Kurzfassung_ohne%20Anha.pdf) independently shows that Kammer measurements exist within the publication gap.

### Live service

The browser directly fetches these CORS-enabled official ZRXP text exports and parses the segment for the selected station (`SANR 5290`, `5210`, or `5250`):

- [Water level OGD export](https://www.land-oberoesterreich.gv.at/files/ogd/hydro/HDOOE_Export_OG.zrxp)
- [Water temperature OGD export](https://www.land-oberoesterreich.gv.at/files/ogd/hydro/HDOOE_Export_WT.zrxp)
- [Format documentation](https://www.land-oberoesterreich.gv.at/files/ogd/hydro/ogw_beschreibung.pdf) (last 48 hours, 15-minute values, timestamps MEZ/UTC+1, `-777` means missing)

### Embedded snapshot sources

- eHYD station metadata and CSV exports: `https://ehyd.gv.at/services/Messstellen/info?hzbnr=<HZB>` and `https://ehyd.gv.at/services/MessstellenExtraData/owf?id=<HZB>&file=<N>`
- HD OÖ station data: `https://hydro.ooe.gv.at/daten/internet/stations/OG/<HD>/S/year.json`, `S/week.json`, `WT/year.json`, `WT/week.json`, and `S/ltv.json`
- Hydrographisches Jahrbuch station PDFs: the direct links and REST pattern above

The eHYD CSV and HD OÖ JSON endpoints do not send the browser CORS headers needed for this self-contained file, so those series are embedded rather than fetched directly by the HTML file. The yearbook PDFs were parsed at build time and are embedded as well. Live OGD data is the exception and is fetched by the browser.

Data attribution: **Datenquelle: [ehyd.gv.at](https://ehyd.gv.at)** (CC BY 4.0, BMLUK/Bundesländer); yearbook PDFs via the official BMLUK/Umweltbundesamt yearbook portal; raw data © Amt der Oö. Landesregierung – Hydrographischer Dienst OÖ.
