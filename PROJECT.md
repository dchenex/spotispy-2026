# SpotiSpy 2026: project overview

**What it is:** a party show and a set of Instagram videos built from 16 friends' Spotify *Your Top Songs 2026* playlists. It pools 1,600 songs, charts them, hands out awards, and roasts everyone gently.

- **Live show:** https://dchenex.github.io/spotispy-2026/
- **Instagram videos:** https://dchenex.github.io/spotispy-2026/instagram.html
- **Shared playlist:** [SpotiSpy 2026: Group Wrapped](https://open.spotify.com/playlist/4pRRPJ44xtcjHfs52X5Cqt) (138 songs)

Brought to you by Daniel Chen. Built over four days, 3–6 December 2026, in conversation with Claude.

For how to run the show and the full change log, see [README.md](README.md). This file explains what the project is and how it was put together.

---

## The crew

Daniel, Tran, Israel, Josh, Hanni, Styles, Jacqulyn, Kevin, Chris, Katherine, Lianne, Brett, Kelsey, Rechenna, Jacky and AJ.

Each friend shared their top 100 songs of 2026. Together that is:

| | |
|---|---|
| Friends | 16 |
| Songs (100 each) | 1,600 |
| Unique songs | 1,415 |
| Artists | 1,168 |
| Albums and EPs | 746 |
| Hours to play every list | 95 |
| Years of music | 72 (1954 to 2026) |
| Global plays of the unique songs | 421.9 billion |

## What was made

1. **The show** (`index.html`): 16 interactive slides in one self-contained file. It can be scrolled like a web page or run in a full-screen presentation mode with animated transitions. It works on a laptop, a TV and a phone.
2. **The Instagram set** (`instagram.html`): 16 twelve-second videos in 4:5, one per slide, each acting out its slide with a finger tapping through it. They can be watched on the page or downloaded singly or as one zip.
3. **The shared playlist:** every song on two or more lists, on Spotify, reachable from a QR code on slide 4.
4. **A link preview:** the SpotiSpy Fest poster, shown when the link is shared.

## The 16 slides

| # | Slide | What it shows |
|---|---|---|
| 1 | Intro | The title builds over an equalizer and the play button gets pressed |
| 2 | The Crew | The totals count up, then the 16 friends are revealed one by one |
| 3 | Artist Race | A bar-chart race counting down from everyone's #100 to #1, speeding up as it goes |
| 4 | Most Shared | The songs and artists on the most lists, plus the playlist QR code |
| 5 | Awards | Old/New, Explicit/Clean, Long/Short and Taste Twins |
| 6 | Roast | One card per friend with a jab and the receipts |
| 7 | Time Machine | Every song by release date, and each person's Listening Age |
| 8 | Iceberg | Artists by monthly listeners, from 50M+ down to the abyss under 100K |
| 9 | Taste Map | Older ↔ fresh against mainstream ↕ underground |
| 10 | Fingerprint | Each person's genre mix as a radar shape |
| 11 | Taste Twins | A grid of how closely every pair matches |
| 12 | Fan Map | Who shares artists with whom |
| 13 | Network Graph | Friends and the artists that connect them, draggable |
| 14 | Guess Who | A 16-round quiz: whose song is this? |
| 15 | SpotiSpy Fest | A two-day festival poster built from the group's artists |
| 16 | Thank You | Everyone together, wearing their trinkets |

## Where the data comes from

- **Songs and ranks:** each friend's public *Your Top Songs 2026* playlist (title, artists, rank, explicit tag, length, release date, global play count).
- **Monthly listeners:** each lead artist's public Spotify page.
- **Genres:** Apple Music genre tags, grouped into seven buckets: Pop, Alternative/Indie, Electronic/Dance, Rock/Metal, Hip-Hop & R&B, International, and Country, Folk & Jazz.
- **Music League:** exports of the group's Gold Team Music League, Seasons 1 to 3, used for two roasts.

Every number in the show is computed from that data. Nothing is estimated or invented.

## How the numbers work

- **Same song, different release.** A song that appears as two releases (single and album version, remaster and so on) counts once. Two tracks merge when they share a credited artist (not necessarily the lead) and a title (ignoring brackets and " - …" suffixes), run within 2 seconds of each other and have play counts within 1%. This merged 21 songs.
- **Artist Race scoring.** Each song gives one point to every credited artist, features included. Ties go to the best rank reached, then A to Z.
- **Taste match %.** For any two friends: 75% from shared songs and artists, weighted by rank, plus 25% from how similar their genre mixes are. Pairs with nothing in common still get a score from genre alone.
- **Listening Age.** A person's age as implied by when their songs were released; older music means an older listening age.
- **The Hub and the Lone Wolf.** The Hub is the friend whose artists turn up most on everyone else's lists; the Lone Wolf is the one whose artists turn up least.
- **Taste Map.** Release date runs left to right on a scale that stretches recent years; global plays run bottom to top on a log scale from 30K to 5B. Songs outside that range are pinned to the edge.
- **The playlist.** Every song on two or more lists. Noah Kahan would have swamped it, so his songs need three or more lists to qualify.

## Awards, roasts and trinkets

Every friend ends the show wearing a trinket on their avatar. Eight are won on the Awards slide and seven are earned in the Roast.

| Friend | Title | Trinket |
|---|---|---|
| Daniel | Day-One Listener | Headphones |
| Tran | Time Traveler | Top hat |
| Kevin | Parental Advisory | Deal With It shades |
| Katherine | Squeaky Clean | Shower cap |
| Chris | Marathoner | Marching-band shako |
| Brett | Short Attention Span | Propeller beanie |
| Hanni and Kelsey | Taste Twins | Heart glasses |
| Israel | Soundtrack Hunter | Popcorn bucket |
| Josh | Club & Kids' Party DJ | Party hat |
| Styles | Own Biggest Fan | Foam #1 finger |
| Jacqulyn | Music League Bandit | Bandit mask |
| Lianne | Rave Machine | Shutter shades |
| Rechenna | Fan Club President | Fan-club tiara |
| Jacky | Karaoke Headliner | Karaoke mic |
| AJ | Theater Kid | Opera glasses |

The roasts follow two rules: they are about music only, and they stay gentle. Each one comes with its evidence, such as "33 Noah Kahan songs, and #1 to #5 are all him."

## Guess Who

One round per friend. Each round shows a song that only that friend has (nobody else has the song or the artist), then three clues revealed one at a time:

1. **The vibe:** a vague read on their list.
2. **The tell:** something recognisable, usually an artist.
3. **The giveaway:** the trinket they are wearing.

The 16 songs are hand-checked and locked (AJ's added on 7 Dec). None is an international pick that would give its owner away on sight, and each comes from one of its owner's two biggest genres. The clues are hand-written; the first two never mention a trinket.

## How it was built

- **One file, no server.** The show is a single HTML page holding the data, the charts (drawn with d3) and the animations. Only album art and song previews in Guess Who need the internet.
- **Shared pieces.** The avatars, trinkets, colours and data are common to every slide, so a change such as a new trinket appears everywhere at once.
- **Transitions.** In presentation mode, avatars and dots fly from their place on one slide to their place on the next. Four hand-offs are custom: the intro title lands in The Crew's corner logo, the Time Machine dots sink into the Iceberg's sea, the Network Graph dives apart into Guess Who, and the Fest crowd launches into the finale.
- **Videos.** The Instagram videos are the same charts re-laid out for a tall frame, played on a timeline and recorded frame by frame.
- **Checks.** Every change was rebuilt and re-run across all 16 slides on laptop and phone sizes. An independent audit pass on 6 December found 19 issues, all fixed.

The source files that generate `index.html` and `instagram.html` are kept outside this repository; the two HTML files here are the finished builds.

## Ground rules

- First names only, apart from the "Brought to you by" credit.
- Roasts are music-only and kind.
- No Spotify logo is drawn anywhere.
- No audio-analysis data (tempo, mood and the like) is used; everything comes from the playlists, public artist pages and genre tags.

## Timeline

| Day | What happened |
|---|---|
| Thu 3 Dec | First playlists in (the rest arrived through Saturday), gathered inspiration and planned the show |
| Fri 4 Dec | Mock-ups, chart selection and the first full build |
| Sat 5 Dec | Polish: phone support, transitions, the playlist, the Instagram videos |
| Sun 6 Dec | The audit and fixes, duplicate-song merge, Music League Seasons 1 to 3, new trinkets, the Guess Who clue rewrite, then a second pair of audits (one independent, one adversarial on a different model) and their fixes |
| Mon 7 Dec | AJ joins as the 16th friend: her playlist, genres, roast, opera-glasses trinket and Guess Who round; the Group Wrapped playlist grows to 138 |

The README's revision history lists every change in order.

## Files in this repository

| File | What it is |
|---|---|
| `index.html` | The show |
| `instagram.html` | The 16 Instagram videos, with download buttons |
| `README.md` | How to use the show, and the full revision history |
| `PROJECT.md` | This overview |
| `preview-3.jpg` | The link-preview image |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
