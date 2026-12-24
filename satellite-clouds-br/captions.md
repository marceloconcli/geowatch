# Screenshots: optional satellite cloud overlay for Brazil

Uncropped captures from headless Chromium and the standalone preview on 2026-12-24. "Before" is upstream main (736ab3a), which has no overlay. The others are layer/satellite-clouds-br (82256f2). Desktop images are 1440×900. Phone images use a 390×844 viewport at device pixel ratio 2, so the files are 780×1688. Markers and clouds are live and will differ later.

- `br-desktop-en-1-before.png`: Desktop, English. BEFORE: upstream main, no overlay. Captured 13:34:52 UTC.
- `br-desktop-en-2-menu.png`: Desktop, English. Basemap menu open. The last entry is the new control, still off. Captured 13:35:13 UTC.
- `br-desktop-en-3-after.png`: Desktop, English. AFTER: overlay on over the satellite basemap, with the dated label, the caveat and the credit. Captured 13:35:21 UTC. Label shown: "Clouds · 10:00 BRT · 35 min ago".
- `br-desktop-en-4-streets.png`: Desktop, English. Overlay on over the Streets basemap, drawn lighter. Captured 13:35:24 UTC. Label shown: "Clouds · 10:00 BRT · 35 min ago".
- `br-desktop-en-5-zoom-limit.png`: Desktop, English. Zoomed in past the limit at state scale: no clouds are drawn or requested. Captured 13:35:34 UTC. Label shown: "Clouds · zoom out to see clouds".
- `br-desktop-en-7-sources.png`: Desktop, English. The end of the Sources dialog for Brazil, with the acknowledgment NASA asks for. Captured 13:36:22 UTC.
- `br-desktop-pt-6-unavailable-simulated.png`: Desktop, Brazilian Portuguese. Nothing drawn, so no time is shown. SIMULATED: the test browser answered every request to the provider with HTTP 503. Captured 13:36:35 UTC. Label shown: "Nuvens · indisponível".
- `br-phone-en-6-unavailable-simulated.png`: Phone, English. Nothing drawn, so no time is shown. SIMULATED: the test browser answered every request to the provider with HTTP 503. Captured 13:36:47 UTC. Label shown: "Clouds · unavailable".
- `br-phone-pt-1-before.png`: Phone, Brazilian Portuguese. BEFORE: upstream main, no overlay. Captured 13:35:02 UTC.
- `br-phone-pt-2-menu.png`: Phone, Brazilian Portuguese. Basemap menu open. The last entry is the new control, still off. Captured 13:35:46 UTC.
- `br-phone-pt-3-after.png`: Phone, Brazilian Portuguese. AFTER: overlay on over the satellite basemap, with the dated label, the caveat and the credit. Captured 13:35:54 UTC. Label shown: "Nuvens · 10:00 BRT · há 36 min".
- `br-phone-pt-4-streets.png`: Phone, Brazilian Portuguese. Overlay on over the Streets basemap, drawn lighter. Captured 13:35:57 UTC. Label shown: "Nuvens · 10:00 BRT · há 36 min".
- `br-phone-pt-5-zoom-limit.png`: Phone, Brazilian Portuguese. Zoomed in past the limit at state scale: no clouds are drawn or requested. Captured 13:36:08 UTC. Label shown: "Nuvens · afaste o mapa para ver as nuvens".
