# Lab 4 – Map Design and Tile Generation

## Web Map URL

[https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPOSITORY_NAME](https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPOSITORY_NAME)

---

## Study Area

This web map examines the Seattle metropolitan area in Washington State. The project focuses on urban infrastructure and transportation accessibility, specifically highlighting the distribution of public electric vehicle (EV) charging stations and their relationship to the surrounding built environment.

---

## Tile Sets Overview

### Tileset 1 – Basemap

This tileset is a customized basemap derived from Mapbox Streets. The basemap was styled to improve visual clarity by simplifying color schemes, adjusting road hierarchies, and refining label fonts. It provides geographic context for thematic overlays.

**Zoom Levels:** 11–15

---

### Tileset 2 – EV Charger Types

This thematic tileset visualizes public electric vehicle charging stations across Seattle. The dataset was symbolized using categorized styling based on the `ev_connect` attribute field, allowing different charger types—such as Level 2, DC Fast, and Tesla connectors—to be visually distinguished.

**Zoom Levels:** 11–15

---

### Tileset 3 – Combined Layer

This tileset integrates the customized basemap with the EV charging station dataset. By overlaying categorized charger types on geographic context, the map enables spatial interpretation of charging accessibility relative to roads, land use, and urban density.

**Zoom Levels:** 11–15

---

### Tileset 4 – Themed Basemap

The fourth tileset presents a themed basemap designed in Mapbox Studio. The design emphasizes sustainability through the use of green land tones, teal water features, adjusted iconography, and refined typography, supporting the broader narrative of clean energy infrastructure.

**Zoom Levels:** 11–15

---

## Screenshots

### Basemap

![Basemap](img/basemap.png)

### EV Charger Types

![EV Chargers](img/ev_chargers.png)

### Combined Layer

![Combined](img/combined.png)

### Themed Basemap

![Theme](img/theme.png)

---

## Data Sources

* Public EV Charging Stations — Seattle Open Data Portal
* Mapbox Studio Basemap Layers
* OpenStreetMap Contributors

---

## Tools and Technologies

* QGIS (Tile generation using QMetaTiles / QTiles)
* Mapbox Studio (Basemap styling)
* Mapbox GL JS (Web map visualization)
* GitHub Pages (Web hosting)
