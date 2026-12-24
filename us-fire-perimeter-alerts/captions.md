# Screenshots: US fire alerts from a mapped perimeter

Taken with headless Chromium on 2026-12-24 (UTC), uncropped and unannotated. "Before" is the display change that this one is stacked on (now `0dc481b`; captured at an earlier revision whose signup dialog is identical). "After" and the emails are this branch at `4a19b0a`; the final `7750a24` changes none of the visible text. Desktop is 1440×900; phone is 390×844 at device scale 2.

Email images. No email was sent. Each image is the HTML that the branch's own code (`matchEvents` and `eventEmail`) produces for a synthetic subscriber in "Example City, CO", a synthetic incident named "Example Fire, CO" and a synthetic square perimeter mapped 8 hours before an incident update one hour old. Dates in the text are relative to the capture time.

- `email-inside-en-desktop.png` — Pin inside the perimeter, English: the incident name, perimeter wording, the incident update time, the perimeter date, "before the incident update", the lag sentence and the existing "Impact at your address is unconfirmed." Captured 13:44 UTC.
- `email-inside-pt-desktop.png` — The same email in Brazilian Portuguese. Captured 13:44 UTC.
- `email-near-en-desktop.png` — Pin 3.0 km outside the mapped edge, English. Captured 13:44 UTC.
- `email-inside-en-phone.png` — The first email on a phone viewport. Captured 13:44 UTC.
- `email-inside-pt-phone.png` — The Portuguese email on a phone viewport. Captured 13:44 UTC.

Signup dialog images. The standalone preview has no signup backend, so the request to `/api/signup/region` was answered in the browser with a fixed response for ZIP Code 10001 (New York City). Everything drawn in the dialog is the app's own code; the map behind it shows live data.

- `before-topic-note-desktop-en.png`, `before-topic-note-phone-en.png` — The fire topic note before this change: "Detections within 5 km". Captured 01:15:24 and 01:15:35 UTC.
- `before-topic-note-desktop-pt.png`, `before-topic-note-phone-pt.png` — The same in Brazilian Portuguese: "Detecções a até 5 km". Captured 01:15:47 and 01:15:58 UTC.
- `topic-note-desktop-en.png`, `topic-note-phone-en.png` — After: "Incident updated in the last 6 h within 5 km, or within 5 km of its perimeter if mapped at most 24 h before the update and the fire has a reported size". Captured 13:44:31 and 13:44:43 UTC.
- `topic-note-desktop-pt.png`, `topic-note-phone-pt.png` — After, in Brazilian Portuguese: "Incidente atualizado nas últimas 6 h a até 5 km, ou a até 5 km do perímetro, se mapeado no máximo 24 h antes da atualização e com tamanho do incêndio informado". Captured 13:44:56 and 13:45:08 UTC.

Not shown: a real delivered email, and the preferences dialog of an already verified subscriber, which uses the same topic list but needs a stored credential.
