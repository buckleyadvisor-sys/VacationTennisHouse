# VacationTennisHouse — Website

A complete, self-contained site. No build step, no dependencies.

**Live at:** www.vacationtennishouse.com
**Hosted on:** Vercel, connected to the GitHub repo `VacationTennisHouse`

---

## Changing availability (the thing you'll do most)

**You never edit code to change dates.**

1. Open **www.vacationtennishouse.com/admin.html** — the Booking Manager.
   It loads your current bookings automatically.
2. **Click any open day** to block it. Click a booked day to free it up.
   For a long stay, use **Block a stay** on the right — set the first and last
   night and press the button. You can add a private label ("Dubai family")
   that only you ever see.
3. Press **Download bookings.json**.
4. Go to your **GitHub** repo -> **Add file -> Upload files** -> drag the new
   `bookings.json` in. Same filename means it overwrites the old one.
5. Scroll down -> **Commit changes**.
6. **Vercel redeploys automatically in ~30 seconds.** Same URL, updated calendar.

Blocked dates show struck-through and can't be selected by guests.

### Faster shortcut for a small change

Skip the admin page. In GitHub, click `bookings.json` -> **pencil icon** -> edit
directly -> **Commit changes**. The format (both dates included in the block):

```json
{
  "updated": "2026-07-11",
  "bookings": [
    { "from": "2026-08-10", "to": "2026-08-17", "label": "Dubai family" }
  ]
}
```

An empty list means every date shows as open:

```json
{ "updated": "2026-07-11", "bookings": [] }
```

> **Why the download/upload step?** A static site has no database to write to.
> This is the trade: free hosting, nothing to break, no maintenance — at the
> cost of one file upload when your bookings change.

---

## A note on admin.html

It's reachable at `www.vacationtennishouse.com/admin.html`. It's marked
`noindex` so Google won't list it, and it **cannot change your live site on its
own** — it only reads dates and generates a file for you to upload. But the URL
isn't secret, so don't share it.

If you'd rather it not exist publicly at all: **delete `admin.html` from the
GitHub repo** and keep a copy on your Mac. It works fine opened straight from
your desktop — the only difference is it won't auto-load your current bookings,
so you'd start from a blank calendar.

---

## Other things you might want to change

Open `index.html` and find the block near the bottom marked:

```
CONFIG  —  EDIT EVERYTHING HERE
```

- **`email`** — where inquiry emails go (currently vacationtennishouse@gmail.com)
- **`glance`** — the four "At a glance" boxes
  (currently: Pool, Theater, Jacuzzi, Chef's Kitchen)

To add **bed/bath/sleeps** counts, swap any entry:

```js
glance: [
  { n: "4", l: "Bedrooms" },
  { n: "3", l: "Bathrooms" },
  { n: "8", l: "Sleeps" },
  { n: "Chef's", l: "Kitchen" }
]
```

These were left out deliberately rather than guessed — a wrong sleeps count is
the most common cause of a bad booking.

---

## Adding more photos

1. Add the `.jpg` to the `images/` folder in GitHub.
2. In `index.html`, find the `PHOTOS` list and add a line:

```js
{src:"my-new-photo.jpg", cap:"Short caption", cats:["bedrooms"]},
```

Valid categories: `tennis`, `pool`, `bedrooms`, `interior`, `theater`, `gym`,
`grounds`. A photo can be in more than one.

**Keep every file under 25 MB** — that's GitHub's web-upload limit.

---

## The inquiry form

The "Email my inquiry" button opens the visitor's own email app with everything
pre-filled (name, dates, guests, message) addressed to
vacationtennishouse@gmail.com. Works everywhere, zero setup.

If you'd rather inquiries land in your inbox **without** the visitor needing an
email app, sign up at formspree.io (free tier is fine) — it's a small change to
swap the form over.

---

## The video

Self-hosted at `video/tour.mp4` (no YouTube). It only downloads when a visitor
presses play, so the page stays fast. The poster still is the aerial drone shot.

To replace it: swap in a new MP4 with the same filename. Use H.264 + AAC, and
keep it **under 25 MB** for GitHub.

---

## What's on the site

- Hero + video tour (self-hosted, click-to-play)
- Amenities explorer — 8 categories
- Photo gallery — 49 photos, filterable, full-screen lightbox
- Availability calendar — reads `bookings.json`, feeds the inquiry form
- Inquiry form -> vacationtennishouse@gmail.com
- `admin.html` — private Booking Manager
