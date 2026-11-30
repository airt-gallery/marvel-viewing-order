# Marvel viewing-order tracker

A simple on-device viewing tracker for families watching the Marvel Cinematic Universe in order. It lists 50 live-action films and Disney+ series (2008 to 2026) in the order they came out, grouped by phase, and lets you tick off what you've seen, with your progress and what's up next. Titles made for adults are left out.

Built by MSTR BLDR on **AiRT Official**. An unofficial fan reference, made for fun and written in our own words. Titles and release years are listed as facts. Marvel and all related names are trade marks of Marvel Characters, Inc., part of The Walt Disney Company. Not affiliated with, sponsored by or endorsed by Marvel or Disney.

## What it does

- **A family viewing order:** 37 films and 13 Disney+ series, Phases One to Six, in release order. Each shows Film or Series and its release year, with a one-line, spoiler-free note in our own words. No posters, stills, logos, official art or trademarked fonts.
- **Left out for families:** titles made for adults (rated R or TV-MA in the US, MA15+ in Australia): Deadpool & Wolverine, Echo and Daredevil: Born Again. Animated series and one-off specials are not included, to keep the list simple.
- **Tick off a title:** tap a title (or its tick box) to mark it watched; tap again to untick.
- **Progress:** watched out of 50, a percentage, a progress bar, films and series counted separately, a count for each phase, and the next title to watch.
- **Films only** and **Still to watch** filters.
- **Start again:** tap once, then tap again to clear every tick.
- **A note for parents:** many of the titles are rated M, with action violence and some scary moments. Check each title's classification before watching with younger kids.
- Saved in this browser only (key `marvel-viewing-order-tracker-data`). Works offline. One file, plain HTML, CSS and JavaScript. No libraries, web fonts, images, trackers or Ai features.

## The list

**Phase One**

- Iron Man · film · 2008
- The Incredible Hulk · film · 2008
- Iron Man 2 · film · 2010
- Thor · film · 2011
- Captain America: The First Avenger · film · 2011
- The Avengers · film · 2012

**Phase Two**

- Iron Man 3 · film · 2013
- Thor: The Dark World · film · 2013
- Captain America: The Winter Soldier · film · 2014
- Guardians of the Galaxy · film · 2014
- Avengers: Age of Ultron · film · 2015
- Ant-Man · film · 2015

**Phase Three**

- Captain America: Civil War · film · 2016
- Doctor Strange · film · 2016
- Guardians of the Galaxy Vol. 2 · film · 2017
- Spider-Man: Homecoming · film · 2017
- Thor: Ragnarok · film · 2017
- Black Panther · film · 2018
- Avengers: Infinity War · film · 2018
- Ant-Man and the Wasp · film · 2018
- Captain Marvel · film · 2019
- Avengers: Endgame · film · 2019
- Spider-Man: Far From Home · film · 2019

**Phase Four**

- WandaVision · series · 2021
- The Falcon and the Winter Soldier · series · 2021
- Loki (Season 1) · series · 2021
- Black Widow · film · 2021
- Shang-Chi and the Legend of the Ten Rings · film · 2021
- Eternals · film · 2021
- Hawkeye · series · 2021
- Spider-Man: No Way Home · film · 2021
- Moon Knight · series · 2022
- Doctor Strange in the Multiverse of Madness · film · 2022
- Ms. Marvel · series · 2022
- Thor: Love and Thunder · film · 2022
- She-Hulk: Attorney at Law · series · 2022
- Black Panther: Wakanda Forever · film · 2022

**Phase Five**

- Ant-Man and the Wasp: Quantumania · film · 2023
- Guardians of the Galaxy Vol. 3 · film · 2023
- Secret Invasion · series · 2023
- Loki (Season 2) · series · 2023
- The Marvels · film · 2023
- Agatha All Along · series · 2024
- Captain America: Brave New World · film · 2025
- Thunderbolts* · film · 2025
- Ironheart · series · 2025

**Phase Six**

- The Fantastic Four: First Steps · film · 2025
- Wonder Man · series · 2026
- Spider-Man: Brand New Day · film · 2026
- VisionQuest · series · 2026

## How it was tested

Checked in headless Chrome with the internet switched off (42 automated checks, all pass). All 50 titles, phases, film or series and release years match Wikipedia's Marvel Cinematic Universe phase articles (see [SOURCES.md](SOURCES.md)), the list is in release order, and every released live-action title not in the list was left out on purpose. Progress worked out by hand: 3 of 50 = 6%, 12 of 50 = 24%, 13 of 50 = 26%, 50 of 50 = 100%. Also checked: films and series counts, counts for each phase, up next moves on, Films only shows just the 37 films and up next skips series, Still to watch hides watched titles, ticks and the filter are kept after a reload, reset needs two taps and clears everything, keyboard ticking, bad saved data falls back safely, no sideways scroll on a phone (320 and 390 px wide), works at desktop width, no network requests and no console errors.

## How to run

**Use it free:** https://airt-gallery.github.io/marvel-viewing-order/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

## The ASTARR prompt used

PROBLEM: My family wants to watch the Marvel films and series in order, but there are dozens of them, we don't know which order to go in, and we keep losing track of which ones we've already seen.

ASTARR PROMPT

ACT AS: A long-time Marvel fan and family film guide who builds simple phone apps.

SPECIFIC TOPIC: A family-friendly viewing order for the Marvel Cinematic Universe live-action films and Disney+ series, in the order they came out, grouped by phase. Leave out anything made for adults, such as titles rated MA15+ or R. Use titles and release years only, checked against a trusted list, with a one-line, spoiler-free note for each in your own words. No posters, stills, logos, official art or official fonts.

ACTIONS: List the titles grouped by phase, each marked as a film or a series, with a big tick box for each and a count for each phase. Show how many we've watched, a progress bar and what's up next. Add a Films only filter, a Still to watch filter and a reset that asks before it clears. Test the titles and years against the list, and check the progress by hand.

RESULT&RULES: I want a mobile app with big buttons and a clean look, saved on this phone only. No connections to the internet or Ai tools. Family-friendly, and marked as an unofficial fan reference that isn't affiliated with Marvel or Disney.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code: MIT. See [LICENSE](LICENSE). Marvel and everything from the films and series belong to Marvel and Disney; the licence covers only our code and wording.

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
