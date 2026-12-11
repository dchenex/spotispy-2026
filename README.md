# SpotiSpy 2026

**Our year in music, exposed.** An interactive party show built from 16 friends' Spotify *Your Top Songs 2026* playlists: 1,600 songs, pooled, charted and roasted.

**Live site:** https://dchenex.github.io/spotispy-2026/
**Instagram version:** https://dchenex.github.io/spotispy-2026/instagram.html (16 short 4:5 videos, one per slide, with Download all)

Brought to you by Daniel Chen.

For what the project is and how it was put together, see [PROJECT.md](PROJECT.md).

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
| Mouse to the bottom edge | Shows the page counter, so you can click to jump to any slide (it stays hidden over buttons and sliders) |
| `A` | Roast: reveal all cards |
| Skip quiz ⏭ (button) | Guess Who: end the quiz and go to the next slide |
| ▶ / ❚❚ (top left) | Slide music on / off; hover for the song |

**On a phone or tablet** (landscape works best): swipe left for next and right for back, or tap the ◀ ▶ arrows beside the slide (below it on a phone held upright); ✕ exits. Tap anything for details instead of hovering.

Slides with extra presses:

- **Artist Race:** start the countdown, then finish it instantly.
- **Awards:** each category opens on a question; the next press reveals both winners.
- **Roast:** one press per friend, or click **Reveal all** (or press `A`) to flip every card at once.
- **Guess Who:** each press opens the next clue, then reveals the answer, then moves to the next round.
- **Fest:** finishes the poster reveal.

## The slides

1. **Intro:** SpotiSpy 2026
2. **The Crew:** who's in it, and the totals
3. **Artist Race:** a #100 → #1 countdown of the group's most-played artists
4. **Most Shared:** the songs and artists that connect the group, plus a QR code to our shared playlist (scan it, or click it)
5. **Awards:** Old/New, Explicit/Clean, Long/Short and Taste Twins. Every #1 wins a trinket they wear for the rest of the show
6. **Roast:** all 16 friends get a gentle, music-only roast with receipts; the 8 without an award earn their trinket here
7. **Time Machine:** release dates of every song and each person's Listening Age
8. **Iceberg:** how deep the group goes, from 50M+ monthly listeners down to the abyss
9. **Taste Map:** older ↔ fresh vs. mainstream ↕ underground
10. **Fingerprint:** each person's genre radar, toggled on and off by clicking
11. **Taste Twins:** who matches who
12. **Fan Map:** who shares artists with who
13. **Network Graph:** the network of friends and shared artists
14. **Guess Who:** whose song is this?
15. **SpotiSpy Fest:** a two-day festival lineup built from our top artists, with a Download Poster button
16. **Thank You:** the finale, with everyone wearing their trinkets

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
| `PROJECT.md` | Project overview: the data, how the numbers work, awards and trinkets, how it was built |
| `preview-4.jpg` | The link-preview image (Fest poster) shown when the link is shared |
| `.nojekyll` | Tells GitHub Pages to serve the file as-is |

## Revision history

Every change to the show, oldest first (Pacific time). The full diffs are in the repo's commit history.

💡 marks the moments a **new idea** entered the show: a new chart, slide, feature, rule or kind of transition (everything else is a fix or polish).

### Before this repo

Times come from the project's file timestamps (Pacific time), so they're approximate to within a few minutes.

**Thu 3 Dec 2026: data, inspiration and the plan**

*Data*
- **20:41** · Daniel's *Top Songs 2026* playlist pulled: 100 ranked songs.
- **20:54** · Song details collected for those 100: album, release type and date, length, all-time global plays, explicit tag, record label, and each artist's monthly listeners.
- **20:55** · First build script joins the playlist and the details into one table.
- **21:32** · Search starts for more per-song data (tempo, key, mood) beyond what Spotify shows.
- **21:42** · Tran, Israel, Josh, Hanni and Styles' playlists imported.
- **21:47 – 22:00** · Their song details filled in, one friend at a time (Tran, Josh, Hanni, Israel, Styles). Every song gets every field.

*Inspiration*
- 💡 **~21:45** · Inspiration research written up (about 400 lines). The scope is set to **comparing friends with each other**, not one stats page per person.
  - About 23 real examples catalogued in six groups:
    - similarity and compatibility (Spotify Blend, a friend-group Wrapped analysis, ranking-similarity maths, mirrored overlap matrices, Last.fm's Tasteometer);
    - networks and hubs (a Music League "Fan Map" chord diagram, artist networks, a co-liking network);
    - set overlap (UpSet plots);
    - style without genre (Obscurify, Icebergify, Wrapped 2025's Listening Age, an attachment vs. popularity heatmap, research on mainstreaminess and diversity, streaming-trend charts);
    - era and rank layouts (a vinyl-record dot plot of the Top 2000, bump charts);
    - group formats (Wrapped Party awards, group superlatives, Instafest posters).
  - Each example graded **Easy**, **Needs tweaks** or **Not feasible**, depending on whether our fields cover it.
  - Anything needing genre or audio features was flagged, with a proxy or "skip".
  - Design notes collected from past Wrapped campaigns:
    - bold type on flat colour;
    - one stat per screen;
    - a signature colour and monogram per person, reused on every chart;
    - log scales for plays;
    - a clustered order for the matrix.
- **~21:47** · Reference decks reviewed: SpotiSpy 2024 and GTML Seasons 1 and 2. Their look is adopted:
  - black background;
  - bold Montserrat;
  - a vertical section title on the left edge;
  - Spotify green with hot pink as the second colour.
- 💡 **~21:50** · Top 8 ideas ranked:
  1. Taste Twins compatibility matrix
  2. "Who's the Hub?" friend–artist network
  3. UpSet overlap chart with "only you two" call-outs
  4. Taste Map (mainstream ↔ underground, fresh ↔ vintage)
  5. Style Fingerprint radar
  6. Time Machine release-year beeswarm with Listening Age
  7. Group Iceberg by monthly listeners
  8. Wrapped Party awards night

  Runners-up: a chord diagram of shared artists and a bump chart of shared songs' ranks.
- **21:53** · Mockups folder started.

*More data*
- **22:22** · Extra-data coverage report:
  - SongBPM covers tempo, key, mode, energy, danceability and mood for all 100 of Daniel's songs.
  - Chosic audio features are tried as well.
  - Both are later dropped because they can't cover everyone, so the show uses no audio-analysis data.
- **22:26 – 22:33** · Jacqulyn and Kevin imported with full details (8 friends, 800 songs).
- 💡 **22:40** · First festival-lineup algorithm:
  - tiers set by monthly listeners;
  - shared artists booked first;
  - the rest filled round-robin so everyone gets a fair share of the bill.
- **22:46** · Script to fetch audio features for the friends (later shelved with the rest of the audio data).
- **22:47** · Mockup data module: every chart draws from the same computed data.

*Choosing the charts*
- 💡 **~22:45** · Show plan written. It's one interactive, offline HTML file presented from Daniel's PC, with dramatic transitions where data moves from one chart into the next.
  - **Slide list (17):**
    - title, the group, Artist Race, most-shared songs;
    - Time Machine with Listening Age, Taste Map, Style Fingerprint, Group Iceberg;
    - Hub network, chord diagram, Taste Twins matrix;
    - a Sound slide only if audio data covers everyone;
    - SpotiSpy Fest poster, Guess Who quiz, Roast, Superlatives, Thank You.
  - **Cut:** the bump chart and the UpSet plots, as too hard to read across this many people.
  - **Kept as stand-ins:** the chord diagram, adapted from the Music League Fan Map with shared artists in place of votes, and the festival poster, adapted from Instafest with group-computed headliners.
- **23:00** · Chris and Katherine's playlists pulled.

**Fri 4 Dec 2026: mockups, chart selection and the build**

*Last friends' data*
- **07:15 – 07:20** · Chris, Katherine and Lianne's song details finished.
- **19:12** · Brett, Kelsey and Rechenna's playlists imported.
- **19:14 – 19:19** · Their song details filled in. That makes 14 friends and 1,400 songs.

*Mockup gallery*
- **19:47** · Mockup gallery rebuilt as a proper build (template, styles, build script), so every chart is a card in one page.
- 💡 **20:08** · First trinkets drawn: award hats and glasses that friends wear on their avatars.
- 💡 **20:10 – 20:21** · Four chart sets mocked up on the real data:
  - **Set 0:** intro and the participants.
  - **Set 1, the relationship core:** Taste Twins matrix, Who's the Hub network, Taste Map, Style Fingerprint radar, Time Machine beeswarm.
  - **Set 2:**
    - Group Iceberg;
    - 14 award cards, in pairs of opposites: Most Basic / Deepest Diver, Time Traveler / Day-One Listener, Singles Stan / Album Purist, Parental Advisory / Squeaky Clean, Marathoner / Short Attention Span, The Hub / Lone Wolf, Taste Twins and Kingmaker;
    - the shared-artist chord diagram;
    - the Artist Race.
  - **Set 3:** most-shared songs, SpotiSpy Fest poster, Guess Who quiz, the Roast and the Thank You finale.
- **20:15 – 20:16** · Apple Music genres matched for every song by exact title, artist and length. The few unmatched songs were resolved by hand rather than guessed.

*What made the cut*
- 💡 **~20:25** · Chart selection from the gallery:
  - The award cards fold into one **Awards** slide of head-to-head pairs plus a solo Taste Twins award.
  - Hub / Lone Wolf move onto the network slide.
  - The Style Fingerprint switches to **genres**, now that every song has one.
  - The Sound slide is dropped, since there's no audio data for everyone.
  - The **Roast** gets its own slide.
  - The final running order puts slides that share data next to each other, so avatars and marks can fly between them: Intro, Crew, Artist Race, Most Shared, Awards, Roast, Time Machine, Iceberg, Taste Map, Fingerprint, Taste Twins, Fan Map, Who's the Hub, Guess Who, Fest, Thank You.

*The build*
- **20:32** · Build rules written for each slide:
  - real data first;
  - layouts that work for 14 people;
  - headline numbers checked against the data in Python;
  - each slide screenshotted before it's called done.
- **20:46** · Show build script: every slide, the data, the d3 library and the font bundled into **one offline HTML file**.
- **20:49** · Thank You slide first rendered.
- **21:16** · Roast lines drafted (gentle and music-only) and sent for Daniel's approval.
- 💡 **21:29** · Animation pass planned and applied: every slide gets an entrance, and the avatars become the thread through the show.
- 💡 **21:46** · Transitions pass: avatars fly from slide to slide wearing their trinkets, and the page counter auto-hides.
- **22:01** · Genre groups refined (v1) for the radar.
- 💡 **22:05** · Guess Who rounds built and checked: songs only one friend has, with clues, then the reveal.
- **~22:40** · Iceberg redrawn from a reference photo so it looks like a real low-poly iceberg.

*Daniel's feedback, through the evening*
- Avatars show first and last initials.
- Artist Race scores 1 point per song, calls out the leader every 20 songs, and sizes contributor avatars by songs.
- The separate trinket sheet was removed.
- The Intro → Crew title hand-off and the Race → Most Shared morph were redone.
- **Roast:**
  - friends without trinkets sit on the second row, revealed in order;
  - subheading "Boom, Roasted." and the ROASTED stamp.
- Fest poster: an epic reveal with headliners picked automatically.
- Thank You: a bigger finale.
- Iceberg and Taste Map swapped places in the running order.
- Intro credit added.
- 💡 Music League analysis: Styles stole the most picks, so he got a new roast and the bandit mask.
- **23:23** · This repo created with the show as `index.html`. From here on, every change is a commit.

### Fri 4 Dec 2026

- **23:23** · SpotiSpy 2026 show
- 💡 **23:28** · Finale encore loop
- 💡 **23:42** · Share slide with Instagram images
- **23:43** · Share slide: no subheading or caption
- **23:49** · Two Share slides, six Instagram images
- **23:54** · Intro: songs from our Top 100 playlists
- **23:57** · Fest: no ??? placeholders

### Sat 5 Dec 2026

- **00:02** · Fest: swap headliner days, replace Vulfmon
- **00:28** · Add Jacky (15 friends), Jacqulyn = JQ
- **00:42** · Cleanup pass: overlaps, placeholders, stale text
- 💡 **00:48** · Guess Who: Spotify embed player (cover + preview)
- **00:50** · Roast: remove description
- 💡 **00:59** · Most Shared: playlist button
- 💡 **01:11** · Remove Share slides (replaced by the Instagram videos)
- **01:16** · Thank You: no side title, centered
- **01:18** · Fest: headliner glow no longer lingers
- **01:22** · Fest: crowd song lines fit their boxes
- **01:44** · Fit the ROASTED stamp to its word
- **01:47** · Taste Map: remove friend names from the chart
- **01:49** · Fingerprint: click fingerprints to toggle them on the radar (A/B pickers removed)
- 💡 **09:19** · Fest poster: balanced days, bigger lineup, special guest Noah Kahan
- **09:38** · Transition pass: avatars fly through the Iceberg, every slide plays an entrance after a flight, tighter timings
- 💡 **09:51** · Clean intro-to-crew logo flight, Awards open on a question and reveal both sides, Fingerprint genres-only and starts empty, no captions
- **09:53** · Iceberg heading above the sky; no descriptions on slides 3, 5, 14
- 💡 **09:57** · Fingerprint: one label format with a symbol per genre
- **09:59** · Fingerprint: big genre symbols with small labels under them
- **10:00** · Fingerprint: boombox-style radio for Hip-Hop / R&B
- **10:05** · Fest: swap Al Wilson, The Platters, Lardi B and ERIIXN, keeping each friend's slots
- **10:12** · Roast: new lines for Lianne and Kevin
- **10:14** · Roast: Lianne is still dancing at Rave and Busters
- **10:15** · Roast: Lianne's title is Rave Machine
- **10:29** · Trinkets: headphones for Daniel, Deal With It shades for Kevin, no art poking out on Katherine, Brett, Rechenna, Jacky
- 💡 **10:36** · Trinkets: popcorn bucket for Israel, marching-band shako for Chris
- 💡 **10:51** · Trinkets: popcorn bucket, shako, hi-fi headphones/shower cap/headset, fan-club tiara, better-fitting hats
- 💡 **11:51** · Taste Map: continuous log-of-age axis, no break
- 💡 **12:00** · Thank You: group-playlist QR code; Fest: Save poster button (1080x1350 PNG)
- **12:02** · Thank You: dot-style playlist QR code
- **12:11** · README: what the show is, how to present it, the slides and where the data comes from
- **12:15** · Add the Instagram video page
- **12:23** · Fest: Download Poster button, centred
- **12:25** · Privacy: first names only, no last names anywhere
- 💡 **12:35** · Phones: page fits the screen, arrows beside the slide, swipe to change slides, tap for details; link preview with the Fest poster
- **12:43** · Link preview: smaller JPEG image (works in WhatsApp too)
- **12:48** · Link preview: drop the fixed page address so Messenger/Facebook preview each shared link fresh
- 💡 **12:55** · Roast: Reveal all button (or press A) flips every card at once
- **13:20** · Most Shared: roomier Open the Playlist button; Instagram video 4: 3-way tie stamp sized to its text
- **13:22** · Slide 13 renamed Network Graph (deck and Instagram video 13)
- 💡 **13:30** · Chart pass: Most Shared calls the 3-way tie a 3-way tie; Network Graph labels no longer overlap; Time Machine uses the Taste Map's log time axis; Taste Twins leaves 0% cells blank; Fan Map ribbons brighten with how much a pair shares; Artist Race opens on a "Who takes #1?" teaser
- 💡 **13:30** · Taste match now blends in genre-mix similarity (15%) on top of shared songs and artists (85%)
- **13:30** · Fest poster: "Group Chat Valley" (no "The"); link preview image updated to match
- **13:35** · Taste match: pairs with nothing shared now score on genre mix alone (5–12%) instead of 0%
- 💡 **13:40** · Most Shared: click an artist to list their songs on our lists (who has each, best rank)
- **13:42** · Keyboard hint only on the opening slide, bottom-left; Most Shared highlights the row you clicked
- 💡 **13:50** · Iceberg: video-style entrance (berg bobs up, tiers fill top to bottom, then the abyss bars); click a tier for its spotlight card
- **13:50** · Most Shared: Group Wrapped playlist moved to the bottom-right corner
- **13:55** · Playlist QR code moved from Thank You to Most Shared (next to the Group Wrapped playlist)
- 💡 **13:55** · Fingerprint opens on the whole group's genre shape instead of an empty radar
- 💡 **14:00** · Most Shared: Open the Playlist button removed; the QR code itself opens the playlist (click or tap), tidier spacing
- 💡 **14:05** · Group Wrapped playlist rule: 2+ lists, but Noah Kahan songs need 3+ (124 → 113 songs; 11 Noah Kahan songs removed from the Spotify playlist)
- **14:10** · Most Shared: entrance retimed (rows land faster, side panel builds in order: anthem, 3-way tie, playlist count, then its small print)
- **14:20** · Pacing pass: Crew, Most Shared, Time Machine, Iceberg and the Fest bill all build ~20–30% faster
- 💡 **14:20** · Signature transitions: Time Machine → Iceberg (song dots sink, the berg rises), Taste Twins → Fan Map (strongest pairs light up, then fly into ribbons), Network Graph → Guess Who (camera dives into the Hub, the mystery card grows out of it)
- **14:20** · Fest: Tran's slots go to acts touring now: Woodkid (for The Drifters) and Alice Deejay (for Peggy March)
- **14:20** · Taste Map, Show all: one-list songs more visible, shared songs less loud
- 💡 **14:30** · Iceberg arrival: the whole berg rises as one piece, breaches out of the water, crashes back with a splash and settles
- **14:30** · Network Graph → Guess Who: slower 2-second dive into the Hub with artist dots and friends streaming past the camera
- **14:40** · Iceberg stays one solid piece whenever it moves (no gap at the waterline); Network dive heads into the middle of the graph, everyone streams past
- **14:45** · Network dive slowed to 4 seconds
- 💡 **14:50** · Network → Guess Who: one continuous dive that starts almost still and keeps speeding up, then Guess Who slams in with a jolt
- 💡 **14:50** · Artist Race → Most Shared: the friends line up along the bottom while the board fills in, then take their spots
- **14:55** · Time Machine: the Listening Ages play straight on, no extra press; lanes tightened so the last age clears the on-screen buttons
- **15:00** · Titles never move during transitions: side titles and subheadings only fade, and the old slide's titles are gone before the new ones appear (checked on every transition: no overlapping text)
- **15:00** · Taste Map → Fingerprint: avatars fly to their fingerprint cards and each one dissolves into its fingerprint as the shape grows out of it (and the reverse on the way out); Time Machine subtitle shortened so it clears the toggle buttons
- **15:10** · Avatar flights end with a real fade on landing, not a pop
- **15:25** · Iceberg: every artist name outlined and brightened so it reads on the deep water; The Tip's highlight frame steps around the toggle buttons
- **16:30** · Guess Who: the first song no longer starts by itself; press play on the player to start it (later rounds still start on their own)

**Sun 6 Dec 2026**

- **11:45** · Hover tooltips now show in presentation mode (they were hidden behind the full-screen layer)
- 💡 **12:00** · Independent audit: a fresh agent went through every slide and Instagram video looking for errors, mismatched numbers, typos and layout clashes (19 findings)
- 💡 **12:30** · Same song, different release: 18 songs that appeared under two track IDs (single vs album, remaster, etc.) are now counted as one. Unique songs 1,351 → 1,333; songs on 2+ lists 124 → 133; Most Shared is now a 6-way tie at 4 lists (DAISIES is still the anthem); Daniel's taste twin is now Kelsey
- **12:30** · Group Wrapped playlist updated to match: the duplicate Backseat single removed and 12 newly shared songs added (113 → 124 songs)
- **12:40** · Audit fixes: Time Machine award labels on the right people; A–Z sort truly alphabetical; Kevin's award pill readable; pills sized to their text; Network subtitle follows the Friends toggle; Most Shared artist lines no longer cut off; Guess Who and matrix tooltip wording; Rechenna's roast says 11 Ariana songs, matching the Race; Taste Map "Show all" notes how many songs are pinned to the edge; Iceberg Abyss rows clear the ◀ button
- **13:10** · All 16 Instagram videos re-recorded with the merged numbers
- **12:35** · Taste Map "Show all" info line shortened so it no longer runs under the People / Show all buttons
- **12:40** · Network Graph: artist names no longer sit on the dots. Click a friend to label their six most-shared artists; hover any dot for its name. Instagram video 13 matches: names appear only when the finger taps Hanni
- 💡 **12:56** · Music League Seasons 1 and 2 added to the Season 3 export, so the roasts now count all three seasons (Katherine = rin, Kevin = kcvalencia). Jacqulyn took 29 other people's picks into her top 100, so she becomes the Music League Bandit and gets the bandit mask (evidence lists the top 5). Styles now has the most of his own submissions in his top 100 (20), so he gets "most loyal voter: himself", the Own Biggest Fan title and a red foam #1 finger (clip art from Google's Noto Color Emoji ☝️, recoloured). Jacky's roast is no longer about Music League: "Already has the karaoke queue loaded" (25 Mandopop and anime songs), with a new handheld karaoke mic and the title Karaoke Headliner
- **12:58** · Instagram video 16 ends with "Full slides: link below ↓"
- **13:15** · Instagram video 10 (Fingerprint): genre icons pushed off the chart's edge, each genre name beside its icon (left side to the left, right side to the right), and the pair header makes room for trinkets that stick out
- **13:20** · All 16 Instagram videos re-recorded with the new trinkets
- **13:22** · Video 16: the friend grid moves up so "Full slides: link below" has room of its own above the bottom edge
- **20:25** · Artist Race: no more pauses on the call-outs or the slow-down through the top 20; the countdown now speeds up steadily from slow at #100 to fast at #1 (about 20 s in the deck, 10 s in video 3)
- **20:30** · Artist Race: the pop-up call-outs every 20 songs are gone; only the winner gets one at #1 (the deck's "Every 20 songs" log still fills in)
- **20:33** · Taste Map: plays axis widened to 30K–5B with lines at 30K, 100K, 300K and 3B, so only 19 songs are pinned to the edge (was 142). Show all now draws one-list songs in white and songs on 2+ lists in green, with no rings. Video 9 matches
- **20:36** · Artist Race: the "Every 20 songs" log on the right is gone; "Songs on the board" moves up into its place
- **20:40** · Network Graph → Guess Who: the dive no longer ends in a slam; Guess Who fades in as the dots stream past
- **20:48** · Iceberg: the tip and the underwater body now meet at the same width at the waterline, and the ice colour fades into the deep blue, so the berg reads as one continuous piece as it breaches (deck and video 8). Video 8 also shows more artists: three rows per depth band, 57 names in all
- **20:52** · Iceberg is now drawn as one faceted mesh from peak to bottom (no seam, step or outline at the waterline while it breaches), deck and video 8
- **20:54** · Network Graph → Guess Who: the lines stay attached to their nodes as the graph dives apart, and fade out with them
- **21:00** · Styles's foam finger moved in close to his avatar; all 16 Instagram videos re-recorded
- **21:02** · Taste Map Show all: every dot is hoverable now; white dots show the song and whose list it's on, green dots show everyone who has it
- **21:08** · Intro → The Crew: the people are now the last, slow beat of the transition. Once the title lands in the corner, each friend is lit one by one (a ring of their colour blooms, the avatar rises out of the dark, then the name), the row pulses together, and only then do the numbers build
- **21:10** · The Crew: reordered so the stats and the "Here's everything it says about you" line build first, and the people are revealed last
- **21:12** · The Crew, final order: the stats count up while the title flies into the corner, then the people one by one, then the row pulses, and the "Here's everything it says about you" line lands last
- **21:14** · The Crew: summary line removed (it repeated the tiles); "Here's everything it says about you." moves up to close the slide
- **21:15** · The Crew: the people reveal runs twice as fast (about 2.4 s for all 15)
- **21:16** · Fix: the corner SpotiSpy 2026 logo on The Crew stays put after the intro title lands on it (it had vanished after the reorder)
- **21:20** · Instagram video 2 (The Crew) now follows the deck's order: stats first, then the people one by one with a ring of their colour, one shared pulse, and the punchline last; the Tran and Kelsey taps follow
- **21:24** · Scrolling the website now plays the same entrances as the presentation for The Crew (stats, people, pulse, line) and the Iceberg (breach and splash)
- **21:26** · Network Graph drag feels elastic: pulling a friend tugs the friends they share artists with a little (more for closer ties); pulling an artist tugs its fans, and their other artists slightly
- **21:30** · Video 8 (Iceberg): no Shared-only switch; the finger taps The Abyss, then the card closes and the video ends on the whole iceberg
- **21:31** · Video 11 (Taste Twins): the second tap is now a low match (Tran + Katherine, 10%) between a strong pair (Lianne + Rechenna, 80%) and the closest (Hanni + Kelsey, 96%)
- 💡 **21:45** · Guess Who clue audit: the stats-heavy clues (median plays, % singles, average length, "pop up 75×") were too hard, so all 15 rounds now use hand-picked clues. Clue 1 is a vague read on the list ("The vibe"), clue 2 names something recognisable ("The tell"), clue 3 is still the trinket. Video 14 (Kelsey's round) re-recorded
- **21:50** · Guess Who: no international songs as the quiz song (they give the owner away on sight). Three rounds changed: Hanni → "Life Will Be" (Cleo Sol), Jacky → "All By Myself" (Eric Carmen), Katherine → "Drop a Pin" (Sylo)
- **21:55** · Guess Who: clue 3 is the trinket again ("This person is wearing the…"); clues 1 and 2 never mention a trinket. Video 14 re-recorded
- **21:57** · Guess Who: Kevin's quiz song changed from Yiruma's "River Flows In You" to "Breathing" by FLOTE
- **21:58** · Guess Who: the two-line note is now one line, "Only one of us has this song or artist" (deck and video 14)
- **22:00** · Guess Who: every quiz song now comes from one of its owner's two biggest genres. Four rounds changed (Brett, Hanni, Jacky, Katherine); the other eleven already qualified and are untouched
- **22:02** · Guess Who: the 15 quiz songs and their clues are locked in (fixed in the code, so later data or rule changes can't swap them)
- **22:05** · Added PROJECT.md, a write-up of the whole project
- 💡 **22:30** · Second audit round: an independent check plus an adversarial one on a different model. The Guess Who songs and clues stay as locked
- **23:00** · Fact fixes: songs now merge when they share any credited artist (one more merge, "Under the Sea": 1,332 unique songs, 134 on 2+ lists, 700 albums, 411.1B plays). Group Wrapped playlist now 125 songs. Music League counts in the Styles and Jacqulyn roasts redone with strict matching; Jacky's, Tran's, Lianne's and Chris's evidence corrected; Lianne's Guess Who clue now says six ODESZA songs
- **23:05** · Guess Who answers stay hidden: Kenny Rogers, Juelz and Josh Nelson no longer appear on any slide or video before Guess Who (Awards receipts, Iceberg, video 8)
- **23:15** · Breakage fixes: pressing Esc mid-transition leaves both slides intact; the page counter stays out of the way over buttons and sliders; selections and tooltips clear on slide change; the Artist Race no longer flickers new bars or drifts on fast scrubs; Guess Who steps clue by clue with the keyboard; the trophy case wraps five per row
- **23:30** · Smaller fixes: "lead artist" wording on Most Shared and the Network panel; Artist Race "Songs on the board" counts each song once; ties shown as ties (Awards =2, Tran's 44% twins, the two most-different pairs, Iceberg picks on several lists); Iceberg names outlined for contrast; phone arrows move below the slide when held upright; tap hints in capitals say TAP; Taste Map range is exactly 30K–5B; clicking an Awards tab while presenting waits on the question; matrix tooltips and credits tidied
- **23:40** · Instagram videos: wording matches the deck (video 2, 6, 8, 10, 14), video 1 gets its page number, and videos 2, 7 and 15 end on settled full frames; all 16 re-recorded
- **23:55** · Taste Twins: low match % cells fade to near-black so the strong pairs stand out (deck and video 11)
- **00:05 (Mon 7 Dec)** · Taste match % now weighs the genre mix at 25% (was 15%); Hanni + Kelsey stay the top twins at 96%, Daniel's twin is now Hanni (94%), lowest pair 8%; video 11's low-match tap is now Styles + Katherine (10%). Videos 2, 5 and 10–13 re-recorded
- **00:20** · Fest: Olivia Dean and Bruno Mars now slam onto the poster at the same moment, one shared flash and confetti burst (deck and video 15)
- **00:40** · Fest: the poster has a little idle life now; stars twinkle, the palm fronds sway in a light breeze and the sun's glow breathes (deck and video 15)

**Mon 7 Dec 2026**
- 💡 **19:35** · AJ joins as the 16th friend. Her *Top Songs 2026* playlist, play counts, album details and new artists' monthly listeners come from Spotify; genres from Apple Music album pages (title and length matched within 3 s; Chinese titles matched through Apple's English track names). Totals: 1,600 songs, 1,415 unique, 1,168 artists, 746 albums, 421.9B plays, 147 songs on 2+ lists
- **20:00** · AJ's roast: "Theater kid with a Medium Build." (13 Medium Build songs nobody else has, plus 8 Broadway cast songs). Her Guess Who round: "Don't Forget Me" by Maggie Rogers, clues "Eight songs from Broadway cast albums", "#1 artist is Medium Build (13 songs)", then her trinket
- **20:05** · Three locked texts AJ changed: Styles's quiz clue now says 79 songs on nobody else's list (AJ also has Sofa King); Jacky's roast says the rest of us have 14 Mandopop and anime songs; Jacqulyn's top 5 ends "then Chris and AJ on 9"
- **20:10** · Roast: with 16 cards the grid is full, so "Reveal all" moves to a pill beside the title
- **20:20** · AJ's trinket: front-facing opera glasses on a lorgnette handle, drawn from Daniel's reference (tried theater masks and a Phantom of the Opera mask first). Roast title "Theater Kid"
- **20:25** · Group Wrapped playlist: the 13 songs AJ newly shares added on Spotify (now 138). All 16 Instagram videos re-recorded with AJ. Side effects of AJ's list: Medium Build joins the Artist Race top 10, and the Fest's Sunday headliner is now Olivia Rodrigo
- **20:50** · Layouts for 16: Artist Race "Songs on the board" and the Fingerprint minis are 4 × 4; Time Machine's lanes tighten so the last lane and the axis stay on screen; the Fest's Download poster button moves up beside "The crowd" when the grid has no free cell; "Most different mixes" lists tied pairs on one line
- **20:55** · Network graph: dragging now has real physics. Every node is on a spring to its spot, links pull neighbours along, and everything bounces back when you let go (an evenly spaced ring was tried and dropped)
- **21:05** · Instagram videos 2, 6, 10 and 16 use 4 × 4 grids
- **21:10** · Network graph: far-off friends are pulled in (distances from the middle are softened, then the graph refills the space), so Katherine now sits with Chris and Tran instead of alone at the edge (deck and video 13)
- **21:15** · Network graph: Katherine and Brett trade places (deck and video 13)
- **21:20** · Network graph: a plain click shows a friend's artist names again (the physics drag had swallowed clicks; it now only wakes once the pointer actually moves)
- **21:10 (video)** · Instagram video 13 uses the deck's spring physics for the drag: Daniel is pulled out into open space, his artists and closest friends follow on their links, and he springs back when the finger lets go. Also fixed a few-frame blink where every avatar vanished as the highlight started
- **21:15 (awards)** · Awards, Taste Twins: the question sits mid-screen, and the shared-songs list shows one song per artist (one Noah Kahan song, 7 songs in all)
- **21:25** · Guess Who: a "Skip quiz ⏭" button beside Prev / Reveal / Next jumps straight to the next slide (in scroll mode it scrolls there)
- **21:28** · Instagram video 4: no "1-way tie" stamp; with AJ in, Olivia Dean leads alone on 7 of 16 lists

**Tue 8 Dec 2026**
- **23:00** · Awards: the roster splits evenly, 8 avatars each side of the tabs
- 💡 **23:10** · Slide music: one instrumental track per slide (the quiz stays silent), picked from our own lists and spread across friends, played by Spotify's embed through a small play / pause button in the top-left corner; hover it for the song and whose list it's from. Presenting, each slide's track starts as the slide comes up; scrolling, it follows the slide in view once you've pressed play. Needs internet; 30-second previews unless you're logged in to Spotify Premium in that browser. The Instagram videos stay silent
- **23:15** · Time Machine: Listening Ages are 4 years older (age = 2026 − (window start − 20)) to line up with Spotify Wrapped's own; Daniel 20 → Tran 43 (deck and video 7)
- **23:30** · Slide music fixed: Spotify won't play an embed that's off-screen, so the player now sits on-screen under the button, invisible; the page and the presentation each have their own player that never moves (moving one reloaded it and lost the pause). The button is drawn like the first slide's play-button O, with the same breathing glow while music plays. Tested live: autoplays per slide when presenting, Escape stops it
- **23:40** · Slide music re-picked for a chiller mood: To Ease You (Daniel), Find Your People (Kelsey), Man I Need (5 lists), Don't Worry Be Happy, love. (Hanni), Freelance (Israel), Some Days (Jacky & Daniel), This Must Be the Place (AJ & Jacqulyn), Somewhere Only We Know (Tran); kept Stardust Circuit, Harry's Wondrous World, Joy Spring, Un sospiro, A Moment Apart, Gestral Summer Party
- **23:45** · Artist Race: when the countdown crowns Noah Kahan, the music switches to The Great Divide (on Daniel's, Hanni's and Kelsey's lists); a replay goes back to Stardust Circuit
- **23:50** · Slide music loops: when a slide's song (or its preview) ends, it starts again; a pause from the button never counts as an ending. Fixed at 00:05: Spotify never reports a pause at the end of a song, so the loop now watches for the position reaching the song's length (tested live)
- **23:52** · Slide music, slides 8–13: A Moment Apart moves to Iceberg; Leave My Home (Katherine), ghosts (Kevin), Ride (Jacky & Lianne), Title and Registration (Brett), Dark into Light (Israel, Jacqulyn & Styles). Every friend now has a song
- **00:05** · Time Machine takes turns: Joy Spring (Chris), then seesaw (feat. IU) (Katherine), then back (tested live)
- **00:10** · Chord slide music: Rot – Nat Lefkoff (Brett & Kelsey) replaces Title and Registration
- **00:15** · The song's name pops open next to the music button for 6 seconds, in a narrow card under the button that stays in the left margin, clear of slide text whenever the song changes (new slide, the race's Noah Kahan switch, the Time Machine's turn-taking)
- **00:20** · Taste Twins: a picked cell is obvious — white ring on that cell only (not its mirror), its row and column stay bright, everything else dims; click it again or ← Back to unpick
- **00:22** · Festival: Download Poster button lines up with the crowd cards' right edge and sits centred on the header; arrow removed
- **00:06 (Wed 9 Dec)** · **Slide music locked.** 1 To Ease You (Daniel) · 2 Find Your People (Kelsey) · 3 Stardust Circuit (Josh) → The Great Divide when Noah Kahan wins (Daniel, Hanni, Kelsey) · 4 Man I Need (AJ, Hanni, Josh, Kelsey, Rechenna) · 5 Harry's Wondrous World (Chris) · 6 Don't Worry Be Happy (Hanni) · 7 Joy Spring (Chris) ⇄ seesaw (Katherine) · 8 A Moment Apart (Lianne, Rechenna) · 9 Leave My Home (Katherine) · 10 ghosts (Kevin) · 11 Ride (Jacky, Lianne) · 12 Rot (Brett, Kelsey) · 13 Dark into Light (Israel, Jacqulyn, Styles) · 14 quiz silent · 15 Gestral Summer Party (Josh) · 16 Somewhere Only We Know (Tran)
- **00:15** · The music button is now a small always-on player card: play/pause, song, artist, and whose list; the edge lights green when the song changes. Presenting: top-left in the margin, clear of slide text. Scrolling: bottom-left, clear of the page header
- **00:20** · Clear of the player: the left-side vertical titles now fit below it (Network Graph, Parental Advisory and a few others come out a little smaller), they re-fit once the font has loaded, and the Awards roster sits 28px apart so its first avatar clears the card
- **00:25** · Awards: both titles of a pair share one size, the smaller of the two (Squeaky Clean now matches Parental Advisory)
- **12:55** · Roasts no longer repeat the awards: Tran (Time Traveler) is now "Allergic to singles. Album tracks only." (5 singles, 87 album tracks, both group extremes); Daniel (Day-One Listener) is now "Newly found artists get the On Repeat treatment." (100 songs from 44 artists, the fewest; next Rechenna 51, Katherine 59, Chris and Kelsey 64)
- **13:15** · Roast evidence simplified for everyone to one short line with its key stat, facts re-checked: Josh now leads with 60 dance tracks (most by far), Hanni with 7 Disney movie songs (most), Kevin with his five-genre spread, Lianne with her festival lineup (ODESZA x5, Disclosure x3, ILLENIUM x2…). Instagram roast video re-recorded
- **19:30** · Listening Age re-fitted to 11 real Wrapped ages (avg error 15.8 → 4.5 years): era = the 5-year window (2+ songs) with the highest (your rank-weighted share)^1.5 ÷ (group's share); age = 2026 − era start + 16 (Spotify's own rule). Tran 84, Chris 75, Jacqulyn 65, Styles 53 …; the formula is printed under the Time Machine axis; Tran's quiz clue now says 84; Instagram Time Machine video re-recorded
- **19:40** · Listening Age eras are now 3, 4 or 5 years long (fitted: avg error 4.0 years): era = the window (2+ songs, ending by 2026) with the highest (your share)^1.25 ÷ (group's share); age = 2026 − era start + 18. Rows now run strictly newest era → oldest. Daniel & Brett 20 … Hanni 50 (1994–97 Disney), Styles 54, Jacqulyn 67, Chris 77, Tran 85. Formula on the slide updated; Tran's quiz clue says 85; Instagram Time Machine re-recorded
- **19:55** · Music League roasts list the next five: Styles (own picks) — Lianne 14, Jacky 12, Jacqulyn 10, then Tran, Kevin and Kelsey on 6; Jacqulyn (others' picks) — Styles 18, Kelsey 13, Lianne 11, Chris 9, AJ 9. Instagram roast video re-recorded
- **Thu 10 Dec 02:20** · Trinket fidelity pass: fine detail layered on every drawn trinket (quilted headphone cushions, top-hat sheen, kernel creases, confetti, hinge screws, cloth folds, shako braid, slat depth, stitched propeller seams, gem facets, mic mesh rim, engraved opera glasses). Placement and sizes unchanged; detail only draws on avatars big enough to show it. all 16 Instagram videos re-recorded
- **05:05** · Link preview regenerated from the current Fest poster (Olivia Dean / Olivia Rodrigo headlining, Noah Kahan special guest) with "16 friends · 1,600 songs"; new file name preview-4.jpg so apps fetch it fresh
- 💡 **19:45** · Most Shared: the right column follows the view. Artists shows the most-shared artist (moved up and tightened); Songs shows the group anthem. Everything about the playlist is grouped bottom-right under a **Group Wrapped playlist** heading: the 138, the QR and, on Artists, a new **Who filled it** chart of each friend's songs on the playlist (Hanni 35, Jacqulyn and Lianne 33 … Brett 5). "Not on the board" moves up under the callout. Clicking a row still swaps the column for that artist's songs or the rank breakdown.
- **20:10** · Awards: going back into the slide no longer loses the right-hand title (leaving a slide now restores both side titles). Both titles sit on one bottom line just above the ◂ / Next / Esc buttons and are a bit bigger (Parental Advisory / Squeaky Clean 42 → 46px, Time Traveler / Day-One Listener 58 → 62, Marathoner / Short Attention Span 40 → 48). Whole deck checked stepping backwards from Thank You to the opener
- **20:25** · Awards right title, properly fixed: leaving Awards backwards (◂ into Most Shared) and coming back also hid it. Every slide change now fades in and restores all side titles, not just the first. Checked every ◂ / ▸ path into and out of Awards at slow and very fast key presses, plus a full pass backwards and forwards

### Instagram page (`instagram.html`)

- 💡 **5 Dec, ~01:00:** first version: one 12-second 4:5 video per slide (1–16), readable on a phone and showing each slide's interactivity.
- **5 Dec, ~01:30:** Download all saves one zip, and single-video downloads are more reliable.
- **5 Dec, ~01:40:** videos autoplay, with a ▶ button fallback.
- **5 Dec, through the day:** videos re-recorded after each deck change (tags, Taste Map, Fingerprint, Fest lineup and special guest, roast lines, trinkets).
- **5 Dec, ~11:45:** higher-quality encode, lossless frame capture and standard colour tagging.
- **5 Dec, 12:15:** added to this repo.
- **5 Dec, 15:10:** video 10 (Fingerprint) shows the genre emojis with small labels, like the deck.
- **5 Dec, 15:45:** video 8 (Iceberg) gets the deck's arrival (the berg breaches, splashes and settles) and outlined, brighter artist names.
- **5 Dec, 15:50:** video 9 (Taste Map): "Greatest Hits" pinned to the top-left corner.
- **5 Dec, 15:55:** video 11 (Taste Twins): the matrix stays on screen for the whole video, with three pairs tapped (no cut to a top-5 list).
- **5 Dec, 16:00:** video 13 (Network Graph): The Hub and Lone Wolf tags are tied to Hanni and Brett with a pink ring and a stem.
- **5 Dec, 16:05:** video 16 (Thank You): the small "SpotiSpy 2026" line above the title removed, since the line under it already says it.
- **5 Dec, 16:10:** video 4 (Most Shared): the finger taps the top artist to list their songs on our lists, then switches to Songs for the group anthem. Video 6 (Roast): the second card flipped is Lianne's.
- **5 Dec, 16:20:** video 9 (Taste Map) ends on all 1,333 songs at once, shared ones in green. Video 10 (Fingerprint) opens on the whole group's average mix before the pairs.
- **5 Dec, 16:30:** video 15 (Fest): the finished poster holds for a beat before the finger taps Lianne. Video 16 (Thank You): no faint outline of the title before it slams in.
- **5 Dec, 16:40:** video 13 (Network Graph): ends by toggling to Friends only, where line thickness shows each pair's taste match.
- **5 Dec, 16:45:** video 7 retitled Time Machine, matching the deck.
