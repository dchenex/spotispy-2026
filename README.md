# SpotiSpy 2026

**Our year in music, exposed.** An interactive party show built from 15 friends' Spotify *Your Top Songs 2026* playlists: 1,500 songs, pooled, charted and roasted.

**Live site:** https://dchenex.github.io/spotispy-2026/
**Instagram version:** https://dchenex.github.io/spotispy-2026/instagram.html (16 short 4:5 videos, one per slide, with Download all)

Brought to you by Daniel Chen.

---

## How to use it

Open `index.html` in a browser (Chrome or Safari). It is a single self-contained file, so it also works offline. Only the Guess Who album art and song previews need internet.

- **Browse:** scroll through all 16 slides. Hover anything for details, and click a friend to highlight them across a chart.
- **Present:** click **▶ PRESENTATION MODE** in the top-right corner. It goes full screen with animated transitions between slides.

### Presentation controls

| Key | Action |
|---|---|
| `→`, `Space`, `Enter`, `Page Down` | Next (some slides use extra presses for their reveals) |
| `←`, `Backspace`, `Page Up` | Back |
| `Esc` | Exit presentation mode |
| Mouse to the bottom edge | Shows the page counter, so you can click to jump to any slide |

Slides with extra presses:

- **Artist Race:** start the countdown, then finish it instantly.
- **Awards:** each category opens on a question; the next press reveals both winners.
- **Roast:** one press per friend.
- **Time Machine:** reveals everyone's Listening Age.
- **Fest:** finishes the poster reveal.

## The slides

1. **Intro:** SpotiSpy 2026
2. **The Crew:** who's in it, and the totals
3. **Artist Race:** a #100 → #1 countdown of the group's most-played artists
4. **Most Shared:** the songs and artists that connect the group, plus a link to our shared playlist
5. **Awards:** Old/New, Explicit/Clean, Long/Short and Taste Twins. Every #1 wins a trinket they wear for the rest of the show
6. **Roast:** everyone else gets roasted, with receipts, and earns their trinket
7. **Time Machine:** release dates of every song and each person's Listening Age
8. **Iceberg:** how deep the group goes, from 50M+ monthly listeners down to the abyss
9. **Taste Map:** older ↔ fresh vs. mainstream ↕ underground
10. **Fingerprint:** each person's genre radar, toggled on and off by clicking
11. **Taste Twins:** who matches who
12. **Fan Map:** who shares artists with who
13. **Who's the Hub:** the network of friends and shared artists
14. **Guess Who:** whose song is this?
15. **SpotiSpy Fest:** a two-day festival lineup built from our top artists, with a Save poster button
16. **Thank You:** the finale, with a QR code to our group playlist

## Where the data comes from

- **Songs and ranks:** each friend's public *Your Top Songs 2026* playlist on Spotify (title, artists, rank, explicit tag, length, release date and global play count).
- **Monthly listeners:** each lead artist's public Spotify artist page.
- **Genres:** Apple Music genre tags, grouped into 7 buckets (Pop, Alt/Indie, Electronic, Rock/Metal, Hip-Hop/R&B, International, Country/Folk/Jazz).

All stats are computed from that data. Nothing is estimated or made up. The roasts are music-only and all in good fun.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole show: data, charts and animations in one file |
| `instagram.html` | The Instagram version: 16 twelve-second 4:5 videos to watch or download (single files or one zip) |
| `.nojekyll` | Tells GitHub Pages to serve the file as-is |
