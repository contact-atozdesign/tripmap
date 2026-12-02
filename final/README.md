# LA Landmarks Interactive Map — left-right version

The original left-right version of the LA Landmarks interactive map:
satellite map on the left, Highlighted Landmarks (15 places) on the right.
The highlighted-landmarks panel can be collapsed to a narrow tab to give
the map more room.
On first load, an opaque welcome screen covers the map until "Get Started"
is selected.
The "All landmarks" button and its drawer/list were removed at the
group's request. Only the 15 highlighted landmarks are plotted on the map;
nearby landmarks may cluster together. Clicking a marker or highlighted
card opens its details.

## Files

- `index.html` — the whole page (structure, styles, map logic, and the
  61-place data). Leaflet is inlined, so no separate JS/CSS files needed.
- `assets/` — the 15 highlighted-place photos, referenced from
  `index.html` as relative paths (`assets/universal.jpg`, etc.).

## How to put it on GitHub

1. Upload this whole folder to a GitHub repository (keep the
   `index.html` + `assets/` layout as it is).
2. In the repository, go to Settings → Pages, and set it to deploy from
   the branch you uploaded (root folder).
3. Open the page at the GitHub Pages URL it gives you.

## Notes

- You need internet when opening the page: the satellite map tiles
  load live from Google.
- Photos are local files in `assets/`, so they work offline from the
  repo — no separate download needed.
- Open it via GitHub Pages (or any web server), not by double-clicking
  `index.html` from your computer, so the map tiles and photos load
  reliably.
