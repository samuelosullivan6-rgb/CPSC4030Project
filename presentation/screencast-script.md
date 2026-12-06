# Milestone 5 screencast script (target 4:30, must be 3:00–5:00)

The professor's guidance: focus on our main contributions rather than technical details, and answer three questions,
with the takeaway **front and center rather than at the end**:

| Question | Our answer | Where it's said |
|---|---|---|
| **Single most important takeaway** | Before you compare how cells behave, separate the cells from the microscope. | First 20 seconds (Part 1), repeated at the close |
| **Best part of the project** | Finding the stage shifts in the data, and the raw/corrected toggle that lets anyone check our correction | Part 2 |
| **Presenting the website and use case** | Use Case 1 (exploring cell behavior), the four questions, and a quick tour of the six views and how to interact with them | Part 1 |
| **Insights we gained** | Stage shifts hit whole plates at once; speed depends on the cell line; some cultures barely grow; "lost" cells can't be called deaths; and designs that fail on real data teach you the most | Part 3 and Part 4 |

Site: https://samuelosullivan6-rgb.github.io/CPSC4030Project/

| Part | Who | Time | Screen |
|---|---|---|---|
| 1. Takeaway, use case, tour of the site | Speaker A | 0:00–1:20 | Dashboard (default state) |
| 2. The proof: stage shifts | Speaker B | 1:20–2:20 | Dashboard, B + C |
| 3. What else the data shows | Speaker C | 2:20–3:35 | Dashboard, A + E + F |
| 4. Design + insights + takeaway | Speaker A | 3:35–4:30 | Dashboard, then process book |

Fill in names: A = ______  B = ______  C = ______

Say the lines in your own words. *Do:* lines are what to click.

---

## Part 1 · Speaker A — Takeaway, use case, tour of the site (~80 s)

*Do:* dashboard open at default state (press Reset). Don't click yet.

> "We're Levi Dyer, Mir Patel and Samuel Sullivan, and this is CellTrack Explorer."

> "If you remember one thing from this video, make it this: **before you can compare how cells behave, you have to
> separate the cells from the microscope.** In this data, the microscope stage moves, and when it does, it drags every cell in the
> whole plate with it. If you don't catch that, the 'fastest cells' in the data aren't cells at all."

> "Our project is Use Case 1, exploring cell behavior. The data is 25 time-lapse microscope videos of four cell lines,
> with about 230,000 hand-annotated cell positions. The dashboard is built to answer four questions: how fast do
> cultures grow, how fast do cells move, which cells are unusual, and where did the experiment itself go wrong?"

**Quick tour of the site.**
*Do:* gesture at the bottom row, then the top row, then the header.
> "Here's how the site works. The bottom row compares all 25 videos, one row per video, lined up across all three
> charts: B is stage shifts over time, E is how fast cells move, and F is how each cell's track ends."
> "The top row zooms in on one video: A is growth, C is the actual paths the cells took, and D is one cell's family
> tree."
> "Click a video to select it everywhere, drag across a chart to filter, and hover for details: overview, then
> filter, then one cell. The header links to our process book and About page."

> "Next: the proof, the best part of our project, and what else we learned. [Speaker B]?"

## Part 2 · Speaker B — The proof: stage shifts (~60 s)

*Do:* point at view B (the heatmap, bottom left).
> "Each row here is one video. Dark marks are frames where nearly every cell moved the same distance in the same
> direction at once. Cells don't do that. The stage did."

*Do:* point at the dark vertical stripe with the **9/9** marker (~86 h).
> "This stripe is all nine MCF10A videos jumping at the exact same frame: the whole plate moving. In all, 22 of the
> 25 videos have at least one shift."

*Do:* tick **raw positions** in C, then drag across B from about 80 to 92 h.
> "These are the raw cell paths in that window: long sideways streaks. Every cell looks like it suddenly sprinted."

*Do:* untick **raw positions**.
> "And here they are after our correction, where we subtract the shared movement. The streaks are gone. We kept the
> toggle so anyone can check our correction for themselves instead of trusting it."

> "This is the best part of our project. We didn't plan it. We found it in Milestone 2 when our first track map was full
> of streaks, and it changed the whole design: it's why stage shifts got their own view."

*Backup if the drag fails:* add `?win=320,370&raw=1` to the site URL.

## Part 3 · Speaker C — What else the data shows (~75 s)

*Do:* press **Reset** first if a window is still brushed.

**Growth (A).**
*Do:* point at a "slow" label in A (e.g. MDA-MB-231 "F4 ×1.0 slow").
> "Once the microscope is out of the way, we can actually learn about the cells. Here are the other insights we
> gained. First, growth: most cultures multiply many times over, but a few barely grow, and A labels those 'slow'."

**Speed (E).**
> "E shows how fast cells move in each video.
> U87 is clearly the fastest line and MDA-MB-231 the slowest. MCF10A and HEK293T vary a lot between videos, so one
> average per line would hide that."

*Do:* brush **25–70** on E's speed axis.
> "Selecting fast speeds lights up only those cells in the map: here, mostly one group on the right edge." *(Backup: `?brush=25,70`)*

**Endings (F).**
*Do:* press Reset, then click the red **lost mid-image** segment in a U87 row.
> "F shows how each cell's track ends. U87 cells mostly leave the image, which fits how fast they are. These red ones
> stop mid-image. They could be deaths or annotation gaps, and the data can't tell us which, so we mark them with a
> question mark instead of calling them deaths." *(Backup: `?seq=U87%20F2&track=none&ending=3`)*

## Part 4 · Speaker A — How we got here, what we learned, takeaway (~55 s)

> "We got to this design by failing first. All 25 growth curves on one chart was unreadable, so growth became small
> panels. The raw track map was full of streaks, so stage shifts got their own view. Our process book has every
> version."

*Do:* (optional) click **Process book** in the header for two seconds.

> "So, what we learned: stage shifts hit whole plates at once, speed depends on the cell line, some cultures barely
> grow, and you can't call a lost cell a dead one. And about design: the versions that failed on real data taught us the
> most."

> "But the one thing to take away is the one we started with: separate the microscope from the cells before you compare
> them. Thanks for watching."

---

## Recording checklist

- **Tool:** Zoom (record a meeting with all three of you and share one screen) is easiest, since everyone can talk
  from their own laptop. QuickTime (File → New Screen Recording, pick your mic) works if you record together in one room.
- **Audio:** use a headset or earbuds mic, not the laptop mic, in a quiet room. Do a 10-second test recording first and
  listen back.
- **Screen:** browser full screen, zoom 110–125% so labels are readable, bookmarks bar hidden, notifications off
  (Do Not Disturb). Start from Reset.
- **Time:** aim for 4:30. If over 5:00, cut the speed selection in Part 3 first. Never cut the
  opening takeaway, the tour, or the closing summary.
- It doesn't have to be one take: record each part separately and join them in iMovie / Clipchamp if that's easier.
- **Upload:** YouTube (Unlisted is fine) or Vimeo. Copy the video ID from the link (the part after `v=` or `youtu.be/`)
  and send it to whoever is updating the site.
