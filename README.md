# Jeepney Routes Manila

A free, public, browser-based map of jeepney routes in Manila. Look up a route, plan a trip between two places, or add a route you know.

**Live site:** https://rickrismariano-dot.github.io/Jeepney-manila/

## What it does

- **Routes tab:** browse and search routes by name, street or landmark. Select one to see it on the map with its fare, operator and source.
- **Trip tab:** enter or pick a start (A) and a destination (B). It lists routes that pass within walking distance of both and run from A to B. A route that only runs from B to A is not listed. If no single route works, it looks for trips with one transfer: ride one route, change within about 150 m of walking, and ride a second route, with each leg running in its route's direction. The change point is marked **T** on the map. It does not do two or more transfers.
- **Add route tab:** drop points on the map, snap them to the roads, and submit the route as a GitHub issue so it can be added to the site.

Every route is its own direction, so a two-way route appears twice.

## Route data and how far to trust it

Route data lives in the `ROUTES` list at the top of the script in [`index.html`](index.html).

The current routes (3144 L. Guinto–Santa Ana, 3128 Guadalupe–L. Guinto via Pedro Gil, 3147 Libertad–MCU via Mabini and 3151 Libertad–Monumento via Taft) come from [OpenStreetMap](https://www.openstreetmap.org) relations. Each entry records its OSM relation id.

All routes are marked **Unverified**. That means nobody has ridden and checked them for this site yet. Routes can change, and OSM can be out of date. Set `verified: true` only after someone has ridden the route and confirmed it.

## Report a wrong route

Select a route and use **Report a wrong route**. It opens a GitHub issue with the route's name, id and source already filled in. Nothing is sent until you press Submit on GitHub. You can also [open an issue](https://github.com/rickrismariano-dot/Jeepney-manila/issues) directly.

## Add a route

1. Open the **Add route** tab, drop points along the route from start to end, and snap them to the roads.
2. Press **Submit as GitHub issue**. It opens a new issue with your route's details and its waypoints filled in, and nothing is sent until you press Submit on GitHub (you need a free GitHub account). If the route has too many points for a link, the data is copied instead and you paste it into the issue. You can also use **Copy data** and add the route to `ROUTES` yourself in a pull request.
3. A route is a JavaScript object with `id`, `name`, `from`, `to`, `fare`, `color`, `verified`, optional `via`, and either `path` (exact `[lat, lng]` points) or `waypoints` (a few points that the app snaps to roads). Leave `verified` as `false`.

## Run it locally

There is no build step. Open `index.html` in a browser. For a local server:

```
python -m http.server 8000
```

Then visit http://localhost:8000. The page loads Leaflet, map tiles and the services below from the internet, so it needs a connection.

## Optional: ArcGIS basemap

By default the map uses OpenStreetMap tiles. To use Esri's ArcGIS vector basemap instead, set `ARCGIS_API_KEY` near the top of the map setup in [`index.html`](index.html) (the starting style is `ARCGIS_BASEMAP`, `arcgis/streets` by default). With a key set, a style picker appears at the top right of the map: Streets, Navigation, Light gray, Dark gray, Community, Satellite and OpenStreetMap. The choice is remembered in the browser. With the key empty, or if the Esri scripts fail to load, the site falls back to OpenStreetMap.

An API key sits in the page where anyone can read it, so restrict it in your ArcGIS account:
- allow only the basemap service
- set the allowed referrer to your site's address, for example `https://rickrismariano-dot.github.io`

Never commit an OAuth client secret or a key that is not restricted. If the map goes blank after you set a key, open the browser console. A message about an invalid or expired key, or a missing basemaps privilege, means the key needs fixing in your ArcGIS account.

## Built with

- [Leaflet](https://leafletjs.com) for the map
- [OpenStreetMap](https://www.openstreetmap.org/copyright) tiles and route data, © OpenStreetMap contributors
- Optional: [ArcGIS](https://developers.arcgis.com) vector basemap via [esri-leaflet-vector](https://github.com/Esri/esri-leaflet-vector), shown when an API key is set (see below)
- [Nominatim](https://nominatim.org) for place search
- [OSRM](https://project-osrm.org) demo server for snapping drawn routes to roads

Nominatim and the OSRM demo server are free public services with usage limits. They are fine for a small site but not for heavy traffic.

## Contributing

Corrections are the most useful thing you can add. Report a wrong route, or open a pull request that changes `ROUTES`.
