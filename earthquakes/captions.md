# Earthquake layer screenshots

All images are full, unedited viewport captures from the standalone preview in headless Chromium, taken on 2026-12-24 between 15:19 and 15:21 UTC at commit `5347a54`. "Before" is `origin/main` at `d4adf38`; every other image is the branch. Desktop is 1440×900 and phone is 390×844.

Data: the US feeds were read live once through the preview, at 13:32 UTC, the browser clock was set to that time, and the same responses were replayed to every page, so "before" and "after" show identical data. The data will differ later. Six images, named `injected-…`, add test earthquakes to that list in the browser; their captions say so. No recorded fixture from the repository was used.

| File | What it shows | Captured (UTC) |
|---|---|---|
| `before-desktop-en.png` | Default US view on `origin/main`, English, desktop. | 15:19:05 |
| `after-desktop-en.png` | Same view on the branch: the Earthquakes row ("207 in 7 days · M 2.5+") and the 37 earthquakes in view as rings sized by magnitude. Every marker and place label of the other layers is where it is in the image above (133 elements, identical). | 15:19:11 |
| `before-phone-en.png` | Default US view on `origin/main`, English, phone. | 15:20:13 |
| `after-phone-en.png` | Same view on the branch, with the same 37 earthquakes. The layer row is the same as in the image above. The 38 other markers and labels are identical to the image above. | 15:20:18 |
| `icons-layer-on-desktop.png` | Lower-48 view with the Earthquakes layer on. | 15:19:15 |
| `icons-layer-off-desktop.png` | The same page with the layer switched off: the 133 markers and labels of the other layers are unchanged. | 15:19:19 |
| `layers-expanded-phone-en.png` | The panel opened on a phone: the Earthquakes toggle is the sixth, after Power outages. | 15:20:22 |
| `icons-layer-on-phone.png` | Lower-48 view on a phone with the layer on. | 15:20:27 |
| `icons-layer-off-phone.png` | The same page with the layer switched off: the 38 other markers and labels are unchanged. | 15:20:30 |
| `alaska-desktop-en.png` | Alaska view (the AK button): 135 earthquakes in view. The largest, M 5.5 west of Atka, is the largest ring, near the lower left. | 15:19:22 |
| `alaska-phone-en.png` | Alaska view on a phone: 106 earthquakes in view. The M 5.5 west of Atka lies outside this narrower view. | 15:20:34 |
| `aleutians-desktop-en.png` | Aleutians at zoom 7, centred on 51.7°N 179.5°E: 50 earthquakes in view, 21 at east longitudes and 29 at west longitudes, drawn together across the 180° line. | 15:19:50 |
| `aleutians-desktop-pt.png` | The same view in Brazilian Portuguese. | 15:20:04 |
| `injected-aftershocks-desktop-en.png` | **Injected test data.** The earthquake list replaced in the browser by an M 7.1 mainshock with USGS significance 2000 northwest of Los Angeles and 600 aftershocks, at zoom 8. The mainshock ring, with the heavier outline, is on top of the other rings. Wildfire and river icons and place labels stay visible above them. | 15:19:29 |
| `injected-aftershocks-phone-en.png` | **Injected test data.** The same 601 events on a phone at zoom 8. | 15:20:40 |
| `injected-strong-desktop-en.png` | **Injected test data.** Live list plus an M 6.0 in downtown Los Angeles without a significance value, default view. It is on top of the smaller rings and partly under the river icon there. | 15:19:34 |
| `injected-strong-phone-en.png` | **Injected test data.** The same event on a phone. | 15:20:45 |
| `injected-significant-on-fire-desktop-en.png` | **Injected test data.** Live list plus an M 7.1 with significance 2000 placed exactly on the largest wildfire icon (Aspen Acres, CO). The ring shows around the fire icon, and a click on the icon opens the fire. | 15:19:40 |
| `injected-significant-on-fire-phone-en.png` | **Injected test data.** The same on a phone. | 15:20:51 |
| `detail-desktop-en.png` | Detail panel for the largest live event, M 5.5 west of Atka, with the locator circle around its ring, English, desktop. | 15:19:54 |
| `detail-phone-en.png` | The same detail panel on a phone, English. | 15:20:56 |
| `detail-desktop-pt.png` | The same detail panel in Brazilian Portuguese, desktop. | 15:20:07 |
| `detail-phone-pt.png` | The same detail panel in Brazilian Portuguese, phone. | 15:21:02 |
| `sources-desktop-en.png` | Sources dialog scrolled to the USGS · Earthquakes entry, English. | 15:19:46 |
| `sources-desktop-pt.png` | The same entry in Brazilian Portuguese. | 15:20:00 |

Notes:

- Earthquake rings are drawn on a canvas beneath the icons and place labels. They never move or cover one.
- No live event was above USGS significance 600 during capture, so the heavier outline appears only in the injected images.
- The 24-hour trend chart under the Sources entry does not appear: the standalone preview keeps no history.
- Where an earthquake sits exactly on another layer's icon, the click opens the icon, and the earthquake opens from the records list or Highlights.
