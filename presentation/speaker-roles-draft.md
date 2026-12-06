# Milestone 4 presentation — speaker roles (rough draft)

**Target length:** about 4.5 minutes, leaving room under the 5-minute limit.
**Format:** one title slide, then the live site: https://samuelosullivan6-rgb.github.io/CPSC4030Project/

| Part | Who | Time | Screen |
|---|---|---|---|
| 1. Intro: what the project is | Speaker 1 (Levi or Mir) | 0:00–0:45 | Title slide |
| 2. Layout: how the site is organized and why | Speaker 2 (Levi or Mir) | 0:45–2:00 | Dashboard, no clicking |
| 3. Live demo: interactions | Speaker 3 (Samuel) | 2:00–4:30 | Dashboard, Samuel drives |

Lines in quotes are a suggested script; say them in your own words. *Point:* lines are what to gesture at on screen.

---

## Before we start (all)

- Open the site in a fresh tab and press **Reset** (default state: MCF10A F102, lineage 1592 open).
- Samuel's laptop drives the mouse for the whole talk, so there's no switching computers.
- Backup if the wifi fails: run `python3 -m http.server 8000` in the repo and open http://localhost:8000.
- Zoom the browser so the back row can read the labels (try 110–125% and check that all six views still fit).

---

## Part 1 · Speaker 1 — Intro (about 45 s)

**Screen:** title slide (CellTrack Explorer · Levi Dyer, Mir Patel, Samuel Sullivan · CPSC 4030).

> "Hi, we're Levi, Mir and Samuel, and our project is **CellTrack Explorer**."

> "We picked Use Case 1, exploring cell behavior. The data is 25 time-lapse microscopy videos of four cell lines
> (MCF10A, HEK293T, MDA-MB-231 and U87), with one frame every 15 minutes for up to about four days. Every cell in
> every frame was hand-annotated, so that's about 230,000 cell positions in all."

> "We wanted a dashboard that answers four kinds of questions:
> how fast do cultures grow, how fast do cells move, which cells are unusual, and where did the experiment itself
> go wrong? That last one turned out to matter a lot, and you'll see why in a minute."

> "Mir/Levi will walk you through how the site is laid out."

**Points to hit:** team, use case, the dataset in one sentence, the questions we answer.
**Hand off:** switch to the browser tab.

---

## Part 2 · Speaker 2 — How the site is laid out, and why (about 1 min 15 s)

**Screen:** the dashboard, untouched. Speaker 2 points; Samuel doesn't click yet.

**The big idea: overview → zoom and filter → details.**
> "The dashboard follows overview first, then zoom and filter, then details on demand. There are six views,
> lettered A through F."

**Top row: the single video you've selected.** *Point:* A, C, D left to right.
> "**A, Growth**: how many cells are in the frame over time, one panel per cell line. The y-axis is log scale,
> so steady growth is a straight line and a steeper line means faster growth. Cultures that barely grow get a
> 'slow' label."
> "**C, Track map**: the actual paths each cell took in the selected video."
> "**D, Lineage**: a family tree. One starting cell and every cell it divides into, with time running down."

**Bottom row: all 25 videos compared.** *Point:* B, E, F, and run your finger across one row.
> "The bottom three views share the same rows: one row per video, grouped by cell line. So you can read one video
> straight across."
> "**B, Stage shifts**: a heatmap of moments when every cell moved the same way at once. Cells don't do that, so it
> means the microscope stage moved."
> "**E, Speed**: a box plot of how fast cells move in each video."
> "**F, How cells end**: whether each cell divided, lasted until the end of the video, left the image, or
> disappeared mid-image."

**Why it's laid out this way** (pick two or three):
- Shared rows in B, E and F let you compare across views without hunting for the same video.
- Color always means cell line; red always means 'what you selected', in every view.
- We tried simpler designs first and they failed on the real data. All 25 growth curves on one chart was unreadable,
  and the raw track map was full of long streaks that turned out to be the stage moving, not cells. That's why the
  growth view has panels and a log axis, and why stage shifts got their own view.
- The header has the cell-line toggles, a sequence menu and Reset, and everything can be done from the keyboard too.

> "Samuel's going to show how it all connects."

---

## Part 3 · Speaker 3 (Samuel) — Interacting with the site (about 2 min 30 s)

Do these in order. Each step is about 25–30 seconds. If a drag goes wrong, paste the backup URL instead
(add it after the site address).

**1. Pick a video (linking).**
- Click the **MCF10A F102** row label in B (or use the Sequence menu).
> "Clicking a video selects it everywhere. It turns red in A, B, E and F, and its 305 cell paths load in C."

**2. Hover to link time.**
- Hover over a growth line in A, then over B.
> "Hovering shows a tooltip, and the same moment in time is marked in both A and B."

**3. Stage shift and the raw toggle (our main finding).**
- *Point* at the dark vertical stripe in B around 86 h with the **9/9** marker.
> "All nine MCF10A videos jump at the same frame. That's the whole plate moving under the microscope."
- Tick **raw positions** in C, then drag across B from about 80 to 92 h.
> "With raw positions, every cell gets dragged sideways in long streaks."
- Untick raw positions.
> "With our correction, the streaks are gone. We subtract that shared movement from every cell."
- Backup URL: `?win=320,370&raw=1`

**4. Filter fast cells (brushing).**
- Clear the window if needed, then brush **25–70** on E's speed axis.
> "Brushing a speed range colors only those cells in C. The fast ones mostly sit in one group on the right edge."
> "U87 is clearly the fastest cell line."
- Backup URL: `?brush=25,70`

**5. Unusual endings.**
- Click the red **lost mid-image** segment in a U87 row in F.
> "These are cells whose tracks stop in the middle of the image. C shows only those, with an ✕ where each one stops.
> They could be cells dying or gaps in the annotation, so we mark them with a question mark instead of calling them
> deaths."
- Backup URL: `?seq=U87%20F2&track=none&ending=3`

**6. One cell family (details on demand).**
- Press **Reset**. Lineage 1592 opens in D.
> "This is one cell that becomes 76 branches through 37 divisions over about four days."
- Hover a branch in D.
> "Hovering a branch lights up that exact path in C and marks its time span in B. The panel underneath gives the
> numbers."
- Click any path in C to show that it opens that cell's family.

**7. Wrap-up.**
> "One more thing: every selection is saved in the URL, so any view can be bookmarked or shared."
> "Our main takeaway: before you compare how cells behave, you have to separate the cells from the microscope.
> Stage shifts hit whole plates at once, and correcting them changes what fast and lost cells look like.
> Thanks, we're happy to take questions."

**If running long:** skip step 2 and the click in step 6.

---

## Likely questions (anyone)

- **How do you know it's the stage and not the cells?** A frame is flagged when almost every cell moves the same
  distance in the same direction (coherence above 0.9, shift above 40 px, at least 10 cells). Real cells don't move
  together like that.
- **Is "lost mid-image" death?** Not necessarily. The data has no apoptosis label, so it could be death or an
  annotation gap.
- **Why pixels and not microns?** The dataset doesn't give a microns-per-pixel value.
- **Why D3 and a static site?** It's hosted on GitHub Pages, so the data is precomputed in Python and loaded as JSON.

---

## To fill in before tomorrow

- [ ] Decide who is Speaker 1 and who is Speaker 2.
- [ ] Make the title slide (project name, team names, course, one dataset line, optional screenshot of the dashboard).
- [ ] Do one timed run-through together; trim Part 3 if the total is over 4:45.
