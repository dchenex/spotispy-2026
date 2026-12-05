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

**On a phone or tablet** (landscape works best): swipe left for next and right for back, or tap the ◀ ▶ arrows beside the slide; ✕ exits. Tap anything for details instead of hovering.

Slides with extra presses:

- **Artist Race:** start the countdown, then finish it instantly.
- **Awards:** each category opens on a question; the next press reveals both winners.
- **Roast:** one press per friend, or click **Reveal all** (or press `A`) to flip every card at once.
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
13. **Network Graph:** the network of friends and shared artists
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
| `preview-3.jpg` | The link-preview image (Fest poster) shown when the link is shared |
| `.nojekyll` | Tells GitHub Pages to serve the file as-is |

## Revision history

Every change to the show, oldest first (Pacific time). The full diffs are in the repo's commit history.

### Before this repo

Times come from the project's file timestamps (Pacific time), so they're approximate to within a few minutes.

**Wed 3 Dec 2026: data and planning**
- **~20:40** · Project kickoff. Daniel's *Top Songs 2026* playlist pulled, with album, release type and date, global plays, explicit tag, label and each artist's monthly listeners.
- **~21:40** · Tran, Israel, Josh, Hanni and Styles imported, with the same fields for every song.
- **~21:45** · Inspiration notes written: about 400 lines of chart ideas focused on comparing friends rather than one stats page per person. Reference decks reviewed: SpotiSpy 2024 and GTML Seasons 1 and 2.
- **~22:00** · First chart mockup gallery started.
- **~22:20** · Extra song data researched: SongBPM covered tempo, key and mood for Daniel's 100 songs. Later dropped, so the show uses no audio-analysis data.
- **~22:30** · Jacqulyn and Kevin imported (8 friends, 800 songs).
- **~22:40** · First festival lineup algorithm: tiers by monthly listeners, shared artists first, then round-robin so everyone is represented.
- **~23:00** · Chris and Katherine playlists pulled.

**Thu 4 Dec 2026: the show gets built**
- **~07:15** · Chris, Katherine and Lianne song details finished.
- **~19:15** · Brett, Kelsey and Rechenna imported (14 friends, 1,400 songs).
- **~20:00** · Mockup gallery rebuilt with four chart sets and the first trinkets (award hats and glasses).
- **~20:15** · Apple Music genres matched for every song. Each one is an exact match on title, artist and length; no genre is guessed. They're grouped into radar genres.
- **~20:30** · Real build starts: one interactive slide per topic on the real data, assembled into a single offline HTML file. This is the 16-slide structure: Intro, Crew, Artist Race, Most Shared, Awards, Roast, Time Machine, Iceberg, Taste Map, Fingerprint, Taste Twins, Fan Map, Who's the Hub, Guess Who, Fest and Thank You.
- **~20:50** · Thank You slide first rendered.
- **~21:15** · Roast lines drafted and approved (gentle and music-only).
- **~21:30** · Animation pass: every slide gets a dramatic entrance, and avatars become the thread through the show.
- **~21:45** · Transitions pass: avatars fly from slide to slide wearing their trinkets, and the page counter auto-hides.
- **~22:00** · Genre groups refined.
- **~22:05** · Guess Who rounds built: songs only one friend has, with clues, then the reveal.
- **~22:40** · Iceberg redrawn to look like a real iceberg, from a reference photo.
- **Through the evening** · Daniel's feedback applied:
  - Avatars show first and last initials.
  - Artist Race scores 1 point per song, with a call-out every 20 songs and contributor avatars sized by songs.
  - The separate trinket sheet was removed.
  - Intro → Crew title hand-off and the Race → Most Shared morph were redone.
  - Roast: friends without trinkets on the second row, revealed in order; subheading "Boom, Roasted." and the ROASTED stamp.
  - Fest poster: an epic reveal with automatic headliners.
  - Thank You: a bigger finale.
  - Iceberg and Taste Map swapped.
  - Intro credit added.
  - Music League analysis: Styles stole the most picks, so he got a new roast and the bandit mask.
- **23:23** · This repo created with the show as `index.html`. From here on, every change is a commit.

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
- **12:23** · Fest: Download Poster button, centred
- **12:25** · Privacy: first names only, no last names anywhere
- **12:35** · Phones: page fits the screen, arrows beside the slide, swipe to change slides, tap for details; link preview with the Fest poster
- **12:43** · Link preview: smaller JPEG image (works in WhatsApp too)
- **12:48** · Link preview: drop the fixed page address so Messenger/Facebook preview each shared link fresh
- **12:55** · Roast: Reveal all button (or press A) flips every card at once
- **13:20** · Most Shared: roomier Open the Playlist button; Instagram video 4: 3-way tie stamp sized to its text
- **13:22** · Slide 13 renamed Network Graph (deck and Instagram video 13)
- **13:30** · Chart pass: Most Shared calls the 3-way tie a 3-way tie; Network Graph labels no longer overlap; Time Machine uses the Taste Map's log time axis; Taste Twins leaves 0% cells blank; Fan Map ribbons brighten with how much a pair shares; Artist Race opens on a "Who takes #1?" teaser
- **13:30** · Taste match now blends in genre-mix similarity (15%) on top of shared songs and artists (85%)
- **13:30** · Fest poster: "Group Chat Valley" (no "The"); link preview image updated to match
- **13:35** · Taste match: pairs with nothing shared now score on genre mix alone (5–12%) instead of 0%
- **13:40** · Most Shared: click an artist to list their songs on our lists (who has each, best rank)
- **13:42** · Keyboard hint only on the opening slide, bottom-left; Most Shared highlights the row you clicked
- **13:50** · Iceberg: video-style entrance (berg bobs up, tiers fill top to bottom, then the abyss bars); click a tier for its spotlight card
- **13:50** · Most Shared: Group Wrapped playlist moved to the bottom-right corner
- **13:55** · Playlist QR code moved from Thank You to Most Shared (next to the Group Wrapped playlist)
- **13:55** · Fingerprint opens on the whole group's genre shape instead of an empty radar
- **14:00** · Most Shared: Open the Playlist button removed; the QR code itself opens the playlist (click or tap), tidier spacing
- **14:05** · Group Wrapped playlist rule: 2+ lists, but Noah Kahan songs need 3+ (124 → 113 songs; 11 Noah Kahan songs removed from the Spotify playlist)
- **14:10** · Most Shared: entrance retimed (rows land faster, side panel builds in order: anthem, 3-way tie, playlist count, then its small print)
- **14:20** · Pacing pass: Crew, Most Shared, Time Machine, Iceberg and the Fest bill all build ~20–30% faster
- **14:20** · Signature transitions: Time Machine → Iceberg (song dots sink, the berg rises), Taste Twins → Fan Map (strongest pairs light up, then fly into ribbons), Network Graph → Guess Who (camera dives into the Hub, the mystery card grows out of it)
- **14:20** · Fest: Tran's slots go to acts touring now: Woodkid (for The Drifters) and Alice Deejay (for Peggy March)
- **14:20** · Taste Map, Show all: one-list songs more visible, shared songs less loud
- **14:30** · Iceberg arrival: the whole berg rises as one piece, breaches out of the water, crashes back with a splash and settles
- **14:30** · Network Graph → Guess Who: slower 2-second dive into the Hub with artist dots and friends streaming past the camera
- **14:40** · Iceberg stays one solid piece whenever it moves (no gap at the waterline); Network dive heads into the middle of the graph, everyone streams past
- **14:45** · Network dive slowed to 4 seconds
- **14:50** · Network → Guess Who: long slow subtle push, then a sudden rush and Guess Who slams in with a jolt
- **14:50** · Artist Race → Most Shared: the friends line up along the bottom while the board fills in, then take their spots

### Instagram page (`instagram.html`)

- **5 Dec, ~01:00:** first version: one 12-second 4:5 video per slide (1–16), readable on a phone and showing each slide's interactivity.
- **5 Dec, ~01:30:** Download all saves one zip, and single-video downloads are more reliable.
- **5 Dec, ~01:40:** videos autoplay, with a ▶ button fallback.
- **5 Dec, through the day:** videos re-recorded after each deck change (tags, Taste Map, Fingerprint, Fest lineup and special guest, roast lines, trinkets).
- **5 Dec, ~11:45:** higher-quality encode, lossless frame capture and standard colour tagging.
- **5 Dec, 12:15:** added to this repo.
