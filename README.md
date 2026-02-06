# Lab 4 – Map Design and Tile Generation

## Web Map URL

[https://ttsui123.github.io/ttsui123.SeattleEVCharging/](https://ttsui123.github.io/ttsui123.SeattleEVCharging/)

---

## Study Area

This web mapping project focuses on the Seattle metropolitan area in Washington State. The study area highlights urban transportation infrastructure, with a particular emphasis on the spatial distribution and accessibility of public electric vehicle (EV) charging stations across the city.

---

## Tile Sets Overview

### Tileset 1 – Basemap

This tileset is a customized basemap derived from Mapbox Streets. The basemap was styled to enhance visual clarity and reduce cartographic noise through simplified land colors, softened road hierarchies, and refined label fonts. It provides the geographic context necessary for interpreting thematic overlays.

**Zoom Levels:** 11–15

---

### Tileset 2 – EV Charger Types

This thematic tileset visualizes public EV charging stations throughout Seattle. The dataset was symbolized using categorized styling based on the `ev_connect` attribute field, allowing charger types—such as Level 2, DC Fast, and Tesla connectors—to be distinguished visually through color and symbol variation.

**Zoom Levels:** 11–15

---

### Tileset 3 – Combined Layer

This tileset integrates the customized basemap with the EV charging dataset. By overlaying categorized charging infrastructure onto the geographic context, the map enables spatial interpretation of charging accessibility relative to road networks, land use, and urban density.

**Zoom Levels:** 11–15

---

### Tileset 4 – Themed Basemap

The fourth tileset presents a themed basemap designed in Mapbox Studio. The design emphasizes sustainability and clean energy through the use of green land tones, teal water features, adjusted iconography, and refined typography. This thematic styling supports the environmental narrative of electric vehicle infrastructure development.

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

* Public EV Charging Stations Dataset — Seattle Open Data Portal
(https://hub.arcgis.com/datasets/3d6352112603498094aa694e7888ae86_0/explore?layer=1&location=47.278950%2C-120.853200%2C7)
* Mapbox Studio Basemap Layers

---

## Tools and Technologies

* QGIS (Tile generation using QMetaTiles)
* Mapbox Studio (Basemap styling and theme design)
* Mapbox GL JS 