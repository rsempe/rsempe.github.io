# Gîtes Les Célestins — working notes

Static site for giteslescelestins.com (Carpentras, Provence): one villa for 6, two studios
run as chambres d'hôtes (**Le Cabanon**, pool view, 140 €/night; **La Roseraie**, garden view,
120 €/night; site prices 2027 outside July-August). GitHub Pages, no build step, no framework. Push to `main` deploys.

## Golden rules

- **Six languages, always all six**: `fr en de nl it es`. Any content change must land in the six
  copies of the page, plus `hreflang` (7 entries incl. `x-default`) and `sitemap.xml`.
- **`git pull --rebase -q origin main` before every push** — the availability bot commits to `main`.
- Commit messages: short, imperative, English, no `Co-Authored-By` (disabled globally).
- Never commit `.env` (the three private Booking iCal URLs) and never print those URLs.
- **No booking engine and no payment.** The site takes *requests* (NiceTouch forms) and the hosts
  confirm by hand. This is a deliberate decision, not a missing feature.

## Layout

36 content pages: `{fr,en,de,nl,it,es}/{index,villa/,chambres-hotes/,contact/,decouvrir/,velo-mont-ventoux/}`.
Calendar anchors differ: `#disponibilites-villa|studios` in French, `#availability-villa|studios` elsewhere.
`villa/`, `chambres-hotes/`, `contacts/new/` at the root are `noindex` redirect stubs for legacy URLs.

## Booking flow

Booking iCal → GitHub Actions (`update-availability.yml`, cron `17 */6 * * *` + manual) →
`assets/data/availability.json` → `assets/js/availability-calendar.js` renders, on all six
languages, a season accordion (2 months per page), click-to-select dates, a live estimate
(lodging + cleaning + tourist tax) and pre-fills the request form.

NiceTouch delivers a request **only after the visitor clicks the link in its confirmation e-mail**
(hence `.form-confirm-note` above every submit button). GA4 events, in `functions.js`:
`request_submitted` (form sent), `generate_lead` (back on `?sent=1`, i.e. confirmed), `contact_click`
(WhatsApp, phone, e-mail).

| File | Role |
|---|---|
| `assets/data/availability.json` | **generated** — never hand-edit |
| `assets/data/manual-closures.json` | hand-written closures Booking does not export |
| `assets/data/reservation-rates.json` | prices, opening seasons, min nights, restrictions, tax |

See `docs/availability/README.md` for the full pipeline.

## Business rules in force (in `reservation-rates.json`)

- Villa: 2 nights min; **26 June → 29 August 2027 = full weeks only, arrival Saturday or Sunday**;
  season 2026 ends 30 August (Booking closes it then), season 2027 = 30 April → 17 October.
  Exception: arrival Monday 9 August 2027 (5 nights min) or Tuesday 10 August (4 nights min), to
  fill the gap up to Saturday 14 after a Monday departure. Same on Booking (minimum 5 on the night
  of the 9th, 4 on 10-13) and Airbnb (minimum 5 on the 9th, 4 on the 10th).
- Studios: 2 nights min, **4 nights min in July and August, 7 nights 24 July → 14 August 2027**;
  seasons 2026 → 18 October, 2027 = 23 April → 18 October.
- **2027 peak = 24 July → 14 August** (huge demand). Site prices: villa 2 100 €/week, 2 250 €
  1 July → 28 August, 2 400 € in the peak; 2 nights 540 € (730 € peak), extra night 310 € (340 €
  peak); studios 140 / 120 €, 145 / 130 € in July-August, 165 / 150 € in the peak. `pricing.periods`
  overrides prices by date (end exclusive, last match wins; villa weeks priced by their first night).
- **Direct must always be cheaper for the guest than Booking with the Genius discount (−10 %)**, for
  every stay length and cleaning included (villa 80 € direct, none on Booking). Recheck all lengths
  before changing any price, on the site or on Booking; short villa stays are where it breaks.
- Platform prices 2027 (not in the repo): Booking villa 351 € (375 € Jul-Aug, 420 € peak), studios
  160 / 140 € (170 / 150 Jul-Aug, 190 / 170 peak); Airbnb villa 345 € (450 € Fri-Sat off-summer,
  370 € Jul-Aug, 415 € peak), studios 150 / 140 € (160 / 150 Jul-Aug, 180 / 170 peak).
- A season's `end` is the **last departure**: a night is open when `start <= night < end`.
- `"showCalendar": false` on a unit hides its calendar (status line "availability coming soon",
  request form still shown, estimate tagged "to be confirmed"). Used in December 2026 while the
  2027 dates were unknown; shown again since 23 December 2026.

## Booking gotchas (learned the hard way)

- The extranet's calendar export must be set to **"booked and closed dates"**, not "booked dates
  only" — otherwise closures set by hand never reach the site. Verified on all three units.
- Booking exports the months it has not opened for sale as one huge closure (493–543 nights).
  `generate-availability.js` drops any block over 60 nights (`--max-busy-nights`) so next season
  does not black out. Dropped blocks are logged in CI.
- GitHub disables the scheduled sync after 60 days without a commit (happened 3 December 2026, the
  site silently went stale). Fix: `gh workflow enable update-availability.yml`, then run it.
- The workflow fails fast if a secret is missing — an earlier run published empty calendars over
  real availability.

## Translations

`availability-calendar.js` holds a `STRINGS` table for the six languages; month names, weekday
initials, dates and currency come from `Intl` using the page's `<html lang>`.
**The e-mail sent to the hosts is always rebuilt in French** (subject, body, amounts, and a
"Langue du visiteur" line) whatever the visitor's language — it lands in a French inbox.

## Scripts

```bash
node scripts/generate-availability.js --help          # Booking iCal → availability.json
node scripts/update-review-awards.js --year 2026 --villa 9.3 --studios 9.6   # home page review cards
gh workflow run update-availability.yml               # force a sync
```

A scheduled task (`~/.claude/scheduled-tasks/refresh-booking-review-awards`) refreshes the review
cards three times a year (1 Jan / 1 May / 1 Sep).

## Verifying a change

The Browser pane reports a zero-width viewport here, so screenshots and layout measurements
through it are useless. What works:

```bash
python3 -m http.server 8777            # via preview_start, never Bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu \
  --hide-scrollbars --window-size=1280,1100 --screenshot=out.png --virtual-time-budget=6000 URL
```

For a section deep in a page, extract it into a temporary standalone page (site CSS + the section
only) and shoot that; for phone widths, load it in a 390px-wide `<iframe>` (headless Chrome ignores
the viewport meta). DOM assertions via `javascript_tool` are reliable and are the best way to test
the calendar (click cells, read `is-busy` / `is-too-soon`, submit the form and read the message).

After pushing: `gh run list --limit 1`, then `curl` the live URL — the CDN sometimes serves a stale
copy, so add a cache-busting query string.
