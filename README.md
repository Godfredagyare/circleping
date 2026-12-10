# CirclePing

A prototype family and device tracker that runs as a single web page (`index.html`).

**Live site:** https://godfredagyare.github.io/circleping/

## Features

- Live location sharing (browser GPS), or enter coordinates / a Google Maps link by hand
- Home Zone geofence with arrive/leave alerts
- Circle members with distance checks
- SOS mode with one-tap Call 911 and Text My Location
- Built-in map with no external map library; falls back to a grid if street tiles can't load

## Important

This is a prototype. Everything is stored only in your browser (localStorage).
**SOS does not contact anyone automatically.** In an emergency, call 911.

Real GPS needs the page to be opened from an `https://` address (like the GitHub Pages link above)
in Safari or Chrome. In-app previews block location access and map images.

Map tiles © Esri.
