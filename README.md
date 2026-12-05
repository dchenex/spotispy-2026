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

## Revision history

Every change to the show, oldest first (Pacific time). The full diffs are in the repo's commit history.

### Before this repo (up to 4 Dec 2026)

- First version of the show: data pulled from everyone's Top Songs 2026 playlists, 16 interactive slides, presentation mode with morphing transitions, and an Excel workbook of the data.
- Avatars use first + last initials; trinkets (award and roast hats/glasses) worn from the Awards onward; the separate trinket sheet removed.
- Artist Race scored at 1 point per song, with a call-out every 20 songs and contributor avatars sized by songs.
- Transitions reworked: Intro → Crew title hand-off, Crew → Race as people-only, Race → Most Shared redone as a people-only morph.
- Roast: friends without an award trinket on the second row, revealed in order; subheading "Boom, Roasted."; ROASTED stamp.
- Fest poster: an epic reveal, headliners revealed automatically.
- Thank You: a bigger finale.
- A realistic iceberg; Iceberg and Taste Map swapped; intro credit "Brought to you by: Daniel Chen".
- Music League analysis: Styles stole the most picks, so he got a new roast and the bandit mask.

### Fri 4 Dec 2026

- **23:23** · SpotiSpy 2026 show
- **23:28** · Finale encore loop
- **23:42** · Share slide with Instagram images
- **23:43** · Share slide: no subheading or caption
- **23:49** · Two Share slides, six Instagram images
- **23:54** · Intro: songs from our Top 100 playlists
- **23:57** · Fest: no ??? placeholders

### Sat 5 Dec 2026

- **00:02** · Fest: swap headliner days, replace Vulfmon
- **00:28** · Add Jacky (15 friends), Jacqulyn = JQ
- **00:42** · Cleanup pass: overlaps, placeholders, stale text
- **00:48** · Guess Who: Spotify embed player (cover + preview)
- **00:50** · Roast: remove description
- **00:59** · Most Shared: playlist button
- **01:11** · Remove Share slides (replaced by the Instagram videos)
- **01:16** · Thank You: no side title, centered
- **01:18** · Fest: headliner glow no longer lingers
- **01:22** · Fest: crowd song lines fit their boxes
- **01:44** · Fit the ROASTED stamp to its word
- **01:47** · Taste Map: remove friend names from the chart
- **01:49** · Fingerprint: click fingerprints to toggle them on the radar (A/B pickers removed)
- **09:19** · Fest poster: balanced days, bigger lineup, special guest Noah Kahan
- **09:38** · Transition pass: avatars fly through the Iceberg, every slide plays an entrance after a flight, tighter timings
- **09:51** · Clean intro-to-crew logo flight, Awards open on a question and reveal both sides, Fingerprint genres-only and starts empty, no captions
- **09:53** · Iceberg heading above the sky; no descriptions on slides 3, 5, 14
- **09:57** · Fingerprint: one label format with a symbol per genre
- **09:59** · Fingerprint: big genre symbols with small labels under them
- **10:00** · Fingerprint: boombox-style radio for Hip-Hop / R&B
- **10:05** · Fest: swap Al Wilson, The Platters, Lardi B and ERIIXN, keeping each friend's slots
- **10:12** · Roast: new lines for Lianne and Kevin
- **10:14** · Roast: Lianne is still dancing at Rave and Busters
- **10:15** · Roast: Lianne's title is Rave Machine
- **10:29** · Trinkets: headphones for Daniel, Deal With It shades for Kevin, no art poking out on Katherine, Brett, Rechenna, Jacky
- **10:36** · Trinkets: popcorn bucket for Israel, marching-band shako for Chris
- **10:51** · Trinkets: popcorn bucket, shako, hi-fi headphones/shower cap/headset, fan-club tiara, better-fitting hats
- **11:51** · Taste Map: continuous log-of-age axis, no break
- **12:00** · Thank You: group-playlist QR code; Fest: Save poster button (1080x1350 PNG)
- **12:02** · Thank You: dot-style playlist QR code
- **12:11** · README: what the show is, how to present it, the slides and where the data comes from
- **12:15** · Add the Instagram video page

### Instagram page (`instagram.html`)

- **5 Dec, ~01:00:** first version: one 12-second 4:5 video per slide (1–16), readable on a phone and showing each slide's interactivity.
- **5 Dec, ~01:30:** Download all saves one zip, and single-video downloads are more reliable.
- **5 Dec, ~01:40:** videos autoplay, with a ▶ button fallback.
- **5 Dec, through the day:** videos re-recorded after each deck change (tags, Taste Map, Fingerprint, Fest lineup and special guest, roast lines, trinkets).
- **5 Dec, ~11:45:** higher-quality encode, lossless frame capture and standard colour tagging.
- **5 Dec, 12:15:** added to this repo.
