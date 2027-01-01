# GeoScrape Studio

**A Windows desktop app that collects business locations for any area and turns thousands of addresses into map coordinates, ready for GIS.**

> The source code is private. Contact me for a demo or to discuss similar work.

![GeoScrape Studio – Area Search collecting coffee shops across Sydney](screenshots/area-search-demo.gif)

▶️ **Demo video:** [Watch the 6-minute walkthrough on LinkedIn](https://lnkd.in/p/dM83Q89a)

---

## The problem

Location projects such as franchise territory planning, competitor research and site selection need two things that usually take days of manual work:

1. **A complete list of businesses in an area** – every coffee shop in a city, with address, phone, website and coordinates.
2. **Coordinates for long address lists** – a spreadsheet of thousands of addresses that has to go on a map.

Collecting these by hand is slow, easy to get wrong, and hard to repeat.

## What GeoScrape Studio does

GeoScrape Studio automates both jobs and delivers clean, GIS-ready data.

### 1. Area Search – collect businesses for any area
- Load a boundary file, or simply search for an area by name (for example "Sydney").
- The area is split into a grid of map cells, so every part of it is searched.
- Dense areas are split into smaller cells automatically, because each search only returns a limited number of results.
- Each place is then opened to collect its address, phone, website and rating, using several browser tabs side by side.
- Only places inside the boundary are kept; duplicates are merged, and look-alikes are flagged for review.
- Long jobs can be paused and resumed. If a verification check appears, all tabs pause and the app can send a single alert email.

### 2. Verify & Geocode – addresses to coordinates
- Load an Excel or CSV file; the address columns are recognised automatically.
- Addresses are geocoded through Google My Maps fully automatically. Files over 2,000 addresses are split into layers by the app.
- Coordinates are read back and joined to the original rows, with a status for every row.
- Business names can also be checked against Google Maps, with a confidence level for each match.

### 3. Scraper – data from any website
- Open a website, and a floating panel detects tables and lists on the page.
- It follows "Next" buttons and page numbers to collect every page.

### Exports
Excel, CSV, GeoJSON, Shapefile and GeoPackage – ready for ArcGIS, QGIS or a client report.

## Results from the demo

- **1,607 coffee shops** across Sydney collected, each with its details and coordinates.
- **3,114 of 3,120** hotel addresses geocoded in a test run.

## Screenshots

| | |
|---|---|
| ![Area Search setup](screenshots/area-search-setup.png) | ![Finished Area Search job](screenshots/area-search.png) |
| Area Search: boundary and settings | A finished job: 1,607 places across 43 map cells |
| ![Getting details](screenshots/area-search-progress.png) | ![Verify & Geocode](screenshots/verify-geocode.png) |
| Step 2: getting details in two tabs | Verify & Geocode: column mapping and results |

![Excel export](screenshots/export.png)
*Sample export (made-up places) in the real column layout, ready for GIS.*

*Screenshots use sample data only.*

## Who it's for

- Franchise consultants and franchise brands planning territories
- GIS analysts who need business location data or bulk geocoding
- Market research and site selection teams

## Built with

Python · PySide6 (Qt) · Playwright · GeoPandas · Shapely · pyproj · pandas · openpyxl · SQLite · Leaflet

## My role

I designed and built GeoScrape Studio end to end: the desktop interface, the grid and coverage logic, browser automation, duplicate handling, geocoding workflow and GIS exports. I use it in my own territory mapping work.

## Status

In active use and development (version 3.1, January 2027).

## Contact

The source code is private. Contact me for a demo or to discuss similar work.

- **Email:** [syedalimehdizaidi@outlook.com](mailto:syedalimehdizaidi@outlook.com)
- **LinkedIn:** [linkedin.com/in/syedalimehdizaidi](https://www.linkedin.com/in/syedalimehdizaidi/)

---

© 2027 Ali Mehdi. All rights reserved.
