# Track 10 — Fork Factory — Day 13 licence log (2026-12-31)

Owner: Ashwin Sriramoju (ashwinsriramoju296). Day 13 of 20. Six new public forks, six real upgrades with passing unittests, six committed Dockerfiles. Dockerfiles were NOT built: no Docker daemon in this environment. No container or hosted URL is claimed.

## Forks

| # | Upstream | SPDX id (GitHub API) | Fork | Licence class | Upgrade | Test result | Commit sha |
|---|---|---|---|---|---|---|---|
| 1 | xoolive/traffic | MIT (LICENSE file is license.md) | ashwinsriramoju296/traffic-eu | closed-allowed; notice kept (Copyright (c) 2018 Xavier Olive) | eudeploy/flight_phase.py (ADS-B flight-phase classifier + track summary) + eudeploy/test_flight_phase.py + Dockerfile + EU-REBRAND.md | 8/8 OK | 0e7189d7a577f47cf49226ac80ec1386663d372f |
| 2 | wind-python/windpowerlib | MIT | ashwinsriramoju296/windpower-eu | closed-allowed; notice kept (Copyright (c) 2019-2021 oemof developer group) | eudeploy/wind_power.py (power curve, air-density derate, capacity factor, annual yield) + eudeploy/test_wind_power.py + Dockerfile + EU-REBRAND.md | 8/8 OK | 1f7118f5f72f62f7ba06d21bc8e929395b1a5515 |
| 3 | Leaflet/Leaflet | BSD-2-Clause | ashwinsriramoju296/leaflet-eu | closed-allowed; notice kept (Copyright (c) 2010-2026, Volodymyr Agafonkin; Copyright (c) 2010-2011, CloudMade) | eudeploy/eu_viewport.py (EU extent bounds, clamp, zoom) + eudeploy/test_eu_viewport.py + Dockerfile + EU-REBRAND.md | 6/6 OK | 9005dfedfb763096f567207cdf5d2e4650b296dc |
| 4 | shapely/shapely | BSD-3-Clause | ashwinsriramoju296/shapely-eu | closed-allowed; notice kept (Copyright (c) 2007, Sean C. Gillies. 2019, Casper van der Wel. 2007-2022, Shapely Contributors) | eudeploy/polygon_tools.py (shoelace area, centroid, Douglas-Peucker simplify, bbox) + eudeploy/test_polygon_tools.py + Dockerfile + EU-REBRAND.md | 6/6 OK | d4721c39710eee367d419c8a71437ad95aafc4be |
| 5 | geospace-code/georinex | MIT | ashwinsriramoju296/georinex-eu | closed-allowed; notice kept (Copyright (c) 2015 Michael Hirsch) | eudeploy/rinex_epoch.py (RINEX 3 epoch parser, GPS week/SOW, gap detection) + eudeploy/test_rinex_epoch.py + Dockerfile + EU-REBRAND.md | 6/6 OK | 47c3dd81eb295b14479045be1ef27563061e4e1f |
| 6 | geopy/geopy | MIT | ashwinsriramoju296/geopy-eu | closed-allowed; notice kept (Copyright (c) 2006-2018 geopy authors (see AUTHORS)) | eudeploy/eu_geocode_guard.py (EU27 + EU box + precision + city-distance QA) + eudeploy/test_eu_geocode_guard.py + Dockerfile + EU-REBRAND.md | 6/6 OK | 6bf6252deb5ddf99a7cece3cea9bfc271c739892 |

Products: SkyFleet EU (traffic-eu), WindYield EU (windpower-eu), OpenAtlas EU (leaflet-eu), GeoGuard EU (shapely-eu), GNSS Ledger EU (georinex-eu), EUAddress Guard (geopy-eu).

All licences were checked with the GitHub repository API license.spdx_id and the LICENSE text was read (upstream licence files stay unchanged in each fork). No original authorship is claimed. No GPL/LGPL/AGPL repos were selected today; no NOASSERTION repo was forked.

Test command in each fork: `python3 -m unittest discover -s eudeploy -p "test_*.py"`

## Skip list

- pvlib/pvlib-python — SPDX BSD-3-Clause — SKIPPED: upstream already forked earlier as ashwinsriramoju296/heliosgrid-eu. Rule: one fork per upstream per account, so a repo already forked is used up. Replaced with geopy/geopy (geopy-eu).

## Logging

- Master tracker 1qaoi_h710gFZh_CvgBhV2mmUR4fWSokFG6lbryU67Y4, Sheet1 rows 2909-2914, 32 values per row (A..AF), RAW; grid auto-expanded by 6 rows; read back OK. Licence is in the dataset column (J).
- Track 10 sheet 16GLSS_sHMfFwRZ33LEdNNDGW_Guqth7kHrUGxPnDwZ4, Sheet1 rows 31-36 (A..J); read back OK.
- Notion pages: 4470f221-c729-81a7-bf9c-eb253e7af3db (traffic), 4470f221-c729-812f-805c-d36ef65cb69d (windpower), 4470f221-c729-818a-b02a-cf5de0363a66 (leaflet), 4470f221-c729-8162-9406-c4c2382b2f5a (shapely), 4470f221-c729-8177-a63b-fe99998baae7 (georinex), 4470f221-c729-815d-9215-fa8c2024860b (geopy).
- Linear: SKL-236 (georinex), SKL-237 (leaflet), SKL-238 (shapely), SKL-239 (windpower), SKL-240 (traffic), SKL-241 (geopy), all state Done.
- Jira KAN-11 (10020): comment id 10127.
- Slack #internal C0BHUMVR9FH: ts 1798714911.432619.
- Outreach drafts only in Google Doc 1nNm5Yke6sh7KKdLph2LQ7eGrupE_9xvWGZP61vKjlXY (not sent).

## Apps touched (13/36)

Touched: GitHub, Google Sheets, Notion, Linear, Jira, Slack, Gmail (profile read), Google Calendar (event list read), Google Tasks (task list read), Google Docs (outreach drafts doc), Tavily (buyer search), Sentry (project list read), Grafana (dashboard search read).

Not touched (23): Adafruit IO, Canva, Discord, Docker Hub, Figma, Firecrawl, GitLab, Google Analytics, Google Drive (read failed: the connected account lacks the permission), Gumroad, HubSpot, Hugging Face, Instagram, Kaggle, LinkedIn, Nasa, Neon, Outlook, PostHog, Reddit, Roboflow, Whop, YouTube. Reasons: no role in today's fork/rebrand/logging work; public-posting and CRM writes are drafts-only today; Docker Hub skipped because there is no Docker daemon or image to push; Neon/Grafana write not needed for a code-only upgrade day.
