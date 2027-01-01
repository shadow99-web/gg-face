# SUSHANT_SIMPLY — new site

A single-file rebuild of the artist site, in the motion-driven, type-first style of
jesperlandberg.com: huge serif display type, a loader, smooth scroll, scroll reveals,
a cover that follows the cursor over the release list, and an about text that lights up
word by word as you scroll.

## Files

    index.html      the whole site (HTML + CSS + JS, no build step, no dependencies)
    covers/*.jpg    placeholder cover art — replace with the real artwork
    robots.txt      so Google can crawl it (the old site 404'd on this)
    sitemap.xml     same
    README.md       this

## Live at

    https://shadow99-web.github.io/gg-face/

GitHub Pages serves this repo from `main` / root (Settings → Pages). Push to `main` and
the site updates. The canonical, og:url, og:image, JSON-LD, robots.txt and sitemap.xml
all point at that URL - if the site ever moves, those are the six places to change.

## What to fill in

1. **Links** — at the bottom of the `<script>` in `index.html`:

       const LINKS = {
         spotify:   'https://open.spotify.com/...',
         ytmusic:   'https://music.youtube.com/...',
         instagram: 'https://instagram.com/...'
       };

   Every "Spotify ↗" / "YouTube Music ↗" / "Instagram ↗" button uses these. While a
   value is `#` the button does nothing (nothing breaks).

2. **Cover art** — replace `covers/*.jpg` with the real artwork (700×700, under ~100 KB
   each is ideal). The filenames are referenced in two places: the featured image and
   each `data-cover` on the release rows.

3. **Releases** — the three rows in `#releases` and the three lines in `#timeline`.
   Add a row, add a timeline line, done.

4. **Featured release** — the `#featured` block: title, blurb, cover.

5. **JSON-LD** — the `<script type="application/ld+json">` at the top: put the real
   Spotify / YouTube Music artist URLs in `sameAs`, and add each release as a
   `MusicRecording` (name, datePublished, url).

## What it already has

- `robots.txt` + `sitemap.xml` (both were 404 on the old site)
- Open Graph + Twitter card tags, so a shared link shows the cover art
- `MusicGroup` structured data (name, genre, image, tracks) for Google
- a custom loader, grain overlay, animated aurora background
- smooth scroll on desktop (wheel only — touch scrolling stays native), reveal on
  scroll, a cursor-following cover preview on the release list
- `prefers-reduced-motion` respected: everything is static for those users
- responsive down to a phone (the cursor preview and the hover states switch off)

## Notes

- Fonts come from Google Fonts (Instrument Serif + Inter). If that host is blocked the
  page falls back to Georgia / system sans — it still reads fine.
- No external JS libraries: the smooth scroll, reveals and cursor are ~60 lines of
  vanilla JS, so there is nothing to break or update.
