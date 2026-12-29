# Gent's Salon — walk-in website (original version)

> This is the first version of the site — the scroll-driven street → chair walk-in film, before the redesign and the switch to the supplied haircut clip. It is archived here so you can compare or go back to it.

A single-page, scroll-driven "walk-in" site built with the **Barbershop Walk-In** reference from the Walk-In skill. The chair loop plays from the start with the buttons showing. No scrolling needed. The bone-coloured sheet then slides over the hero with the story, treatments and the price list, plus a booking-request dialog.

## Run it

Serve the folder:

```bash
cd gents-salon-first
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Make booking real

All shop settings sit in one place near the top of the `<script>` in `index.html`, under `GENT'S SALON — SETTINGS`:

```js
const BOOKING = {
  endpoint: '',                       // optional POST URL (Formspree, Basin, your API)
  email: 'bookings@gents-salon.example',
  phone: '[shop phone]'
};
```

- **Best:** set `endpoint` to a form endpoint that accepts JSON. Requests are POSTed there as JSON with `name`, `phone`, `email`, `treatment`, `chair`, `date`, `time`, `notes` and `subject`.
- **Or email:** replace `email` with the real booking inbox. The submit button opens the visitor's email app with the request filled in.
- **Or phone:** replace `phone` to show a working call link in the dialog.

Until one of these is real, submitting the form shows a clearly labelled **“Preview only — no booking has been sent”** card with the request summary. It never shows a fake confirmation.

## Replace the stand-in media

All media in `assets/` is stand-in imagery from the MIT-licensed `Motionsites-AI/barbershop-walk-in` reference (see `assets/CREDITS.txt`).

| File | What it is | Replace with |
|---|---|---|
| `assets/idle.mp4` | Chair idle loop, 4.0 s loop point, starts/ends on the film's last frame | A 4 s loop from the chair shot |
| `assets/razor.mp4` | Story card loop, 4.0 s loop point | A shave / detail loop for the story card |
| `assets/shave.webp` | Story card poster | Still matching the story loop |
| `assets/portraits.webp` | 2×2 treatment portraits | Four treatment photos on one consistent background |

After swapping the film, retune the loop point (`4.0` in `Twin(...)`) and the focus point in `render()` if the subject sits differently in frame. Do not re-encode unless necessary.

## Shot list for your own media

1. **Still — street front:** Gent's Salon facade at dusk, brass/glass doors open, salon visible inside. Also export this exact frame as `street.webp`.
2. **Clip — the walk:** 4–6 s, one steady forward camera move from the street through the doors, down the aisle, ending at the barber's chair. No cuts, no people crossing frame, no audio. 1920×1080, H.264, 25 or 30 fps, 100–150 frames. First frame must match the street still; last frame must match the idle clip.
3. **Clip — chair idle:** 4 s loop at the chair (barber finishing a shave, steam drifting), first and last frames matching the end of the walk. Export H.264.
4. **Still + clip — story card:** a close shave or detail shot, 1532×1248 crop; loop is 4 s. Poster still exported as `shave.webp`.
5. **Still sheet — four treatment portraits:** classic cut, skin fade, beard trim, hot towel shave (or your four signature treatments), shot on the same background and light, arranged 2×2 as `portraits.webp`.

## Placeholders to replace before publishing

- Story headline / copy are written as brand copy, not verified facts.
- Sample prices and durations in the price menus, treatment cards, calculator receipts and booking select (marked “Sample price list” on the page and “(sample)” in the booking select).
- Sample chair options: `Classic chair`, `Senior chair`, `Master chair`.
- Booking email `bookings@gents-salon.example` and phone `[shop phone]`.
- All stand-in imagery and film listed above.

## Files

- `index.html` — page, styles, scroll engine (WebCodecs frame scrub + Lenis) and booking logic
- `assets/` — media, `CREDITS.txt`, and `vendor/` (Lenis 1.1.13, with licence)
- `README.md` — this file

Lenis 1.1.13 is pinned and vendored in `assets/vendor/` so this archive runs offline; the original build loaded them from unpkg. Fonts (Big Shoulders, Libre Franklin) are embedded in `index.html`.
