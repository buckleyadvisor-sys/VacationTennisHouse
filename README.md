# VacationTennisHouse — Website

A complete, self-contained landing page. No build step, no dependencies.

---

## 1. Put it online (about 60 seconds)

**Easiest — Netlify Drop (free, no account needed to preview):**
1. Go to https://app.netlify.com/drop
2. Drag the whole `vacationtennishouse` **folder** onto the page.
3. You get a live URL instantly. Create a free account to keep it and to
   connect a custom domain (e.g. vacationtennishouse.com).

**Alternative — Vercel:**
1. Go to https://vercel.com/new
2. Drag the same folder in, or connect a GitHub repo containing it.

Either host will serve `index.html` automatically. Nothing to configure.

---

## 2. Everything you'll want to edit is in ONE place

Open `index.html` and find the block near the bottom marked:

```js
/* ============================================================
   CONFIG  —  EDIT EVERYTHING HERE
   ============================================================ */
```

Inside it you can change:

- **`email`** — where inquiries are sent.
- **`glance`** — the four "At a glance" feature boxes
  (currently: Pool, Theater, Jacuzzi, Chef's Kitchen).

### Changing availability — use the Booking Manager

**You never edit code to change dates.** Open **`admin.html`** in your browser.

1. **Click any open day** to block it. Click a booked day to free it up.
   Or set a first/last night on the right and press **Block these dates** —
   faster for a long stay. You can add a private label ("Dubai family") that
   only you see.
2. Press **⬇ Download bookings.json**.
3. Go to your Netlify site → **Deploys** → drag the new `bookings.json` on.
4. Done. The public calendar updates within seconds.

Blocked dates show as struck-through and cannot be selected by guests.

**Two ways to use admin.html:**
- **On your computer** (recommended) — keep a copy of the site folder locally,
  open `admin.html` from it. Simple, and the page is never public.
- **On the live site** — it works there too (`yoursite.com/admin.html`). It's
  marked `noindex` so Google won't list it, but the URL isn't secret. It can
  only *read* your dates and generate a file; it cannot change your live site
  on its own, so the risk is low. Don't publish the link.

> Why the download step? A static site has no database to write to. This is the
> honest trade: dead simple, free to host, nothing to break — at the cost of one
> drag-and-drop when your bookings change.

---

## 3. Adding more photos later

1. Drop the new `.jpg` into the `images/` folder.
2. In `index.html`, find the `PHOTOS` list and add a line:

```js
{src:"my-new-photo.jpg", cap:"Short caption", cats:["bedrooms"]},
```

Valid `cats` values: `tennis`, `pool`, `bedrooms`, `interior`, `theater`,
`gym`, `grounds`. A photo can belong to more than one.

---

## 4. The video tour

The tour video is **self-hosted** at `video/tour.mp4` (no YouTube). It uses
`preload="none"`, so the file only downloads when a visitor actually presses
play — the page loads fast for everyone else. The poster still is the aerial
drone shot.

To swap the video later, just replace `video/tour.mp4` with a new MP4 of the
same name (H.264 + AAC is the safe format).

Note: the video is ~33 MB, so the whole site folder is ~50 MB. Netlify and
Vercel both handle this fine on their free tiers.

---

## 5. The inquiry form

Right now the "Email my inquiry" button opens the visitor's own email app
with everything pre-filled. That works everywhere with zero setup.

If you'd rather inquiries land in your inbox **without** the visitor needing
an email app, sign up at https://formspree.io (free tier is fine) and I can
swap the form over in about two minutes.

---

## What's in the site

- Hero with video tour link
- Video tour (self-hosted MP4, click-to-play so the page stays fast)
- Amenities explorer — 8 categories
- Photo gallery — 49 photos, filterable, full-screen lightbox
- Availability calendar — reads bookings.json, feeds the inquiry form
- **admin.html** — private Booking Manager for blocking/unblocking dates
- Inquiry form → vacationtennishouse@gmail.com
