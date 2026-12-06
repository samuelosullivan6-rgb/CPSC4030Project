# Milestone 5 screencast script (target 4:00, must be 3:00–5:00)

The assignment asks for: narration, a focus on **what we found and why the design works** (not how the code works),
the best part of the project, our insights, and the **one main takeaway up front, not at the end**.
So this script opens with the takeaway and shows the proof right away.

Site: https://samuelosullivan6-rgb.github.io/CPSC4030Project/

| Part | Who | Time | Screen |
|---|---|---|---|
| 1. Takeaway + what this is | Speaker A | 0:00–0:50 | Dashboard (default state) |
| 2. The proof: stage shifts | Speaker B | 0:50–2:00 | Dashboard, B + C |
| 3. What else the data shows | Speaker C | 2:00–3:30 | Dashboard, E + F + D |
| 4. Design + wrap-up | Speaker A | 3:30–4:15 | Dashboard, then process book |

Fill in names: A = ______  B = ______  C = ______

Say the lines in your own words. *Do:* lines are what to click.

---

## Part 1 · Speaker A — Takeaway first (~50 s)

*Do:* dashboard open at default state (press Reset). Don't click yet.

> "We're Levi Dyer, Mir Patel and Samuel Sullivan, and this is CellTrack Explorer."

> "Here's the most important thing we learned: **before you can compare how cells behave, you have to separate the
> cells from the microscope.** In this data, the microscope stage moves, and when it does, it drags every cell in the
> whole plate with it. If you don't catch that, the 'fastest cells' in the data aren't cells at all."

> "The data is 25 time-lapse videos of four cell lines, one frame every 15 minutes for up to four days, with about
> 230,000 hand-annotated cell positions. We built this dashboard to answer four questions: how fast cultures grow,
> how fast cells move, which cells are unusual, and where the experiment itself went wrong."

> "B is going to show you the proof."

## Part 2 · Speaker B — The proof: stage shifts (~70 s)

*Do:* point at view B (the heatmap, bottom left).
> "Each row here is one video. Dark marks are frames where nearly every cell moved the same distance in the same
> direction at once. Cells don't do that. The stage did."

*Do:* point at the dark vertical stripe with the **9/9** marker (~86 h).
> "This stripe is all nine MCF10A videos jumping at the exact same frame. That's the whole plate moving. MDA-MB-231
> does the same thing at about 12 hours, all six videos. In all, 22 of the 25 videos have at least one shift."

*Do:* tick **raw positions** in C, then drag across B from about 80 to 92 h.
> "Here's what that does to the data. These are the raw cell paths during that window: long sideways streaks. Every
> cell looks like it suddenly sprinted."

*Do:* untick **raw positions**.
> "And here they are after our correction, where we subtract the shared movement. The streaks are gone. We kept the
> toggle so anyone can check our correction for themselves instead of trusting it."

> "This is the part we're proudest of. We didn't plan it. We found it in Milestone 2 when our first track map was full
> of streaks, and it changed the whole design: it's why stage shifts got their own view."

*Backup if the drag fails:* add `?win=320,370&raw=1` to the site URL.

## Part 3 · Speaker C — What else the data shows (~90 s)

*Do:* press **Reset** first if a window is still brushed.

**Speed (E).**
> "Once the microscope is out of the way, we can compare the cells. E shows how fast cells move in each video.
> U87 is clearly the fastest line and MDA-MB-231 the slowest, and both are consistent from video to video. MCF10A
> and HEK293T vary a lot more between videos, so one average per cell line would hide that."

*Do:* brush **25–70** on E's speed axis.
> "Brushing fast speeds lights up only those cells in the map. In this video, the fast ones are mostly one group on the
> right edge." *(Backup: `?brush=25,70`)*

**Endings (F).**
*Do:* press Reset, then click the red **lost mid-image** segment in a U87 row.
> "F shows how each cell's track ends: it divided, lasted to the end, left the image, or was lost in the middle.
> U87 cells mostly leave the image, which fits how fast they are. These red ones stop mid-image. They might be cell
> deaths, or gaps in the annotation, and the data can't tell us which, so we mark them with a question mark instead
> of calling them deaths." *(Backup: `?seq=U87%20F2&track=none&ending=3`)*

**One family (D).**
*Do:* press Reset. Hover a branch in the tree (D).
> "And this is one cell's family tree: one cell becomes 76 branches through 37 divisions over four days. Hovering a
> branch shows exactly where that cell went in the map."

## Part 4 · Speaker A — Why it's designed this way + wrap-up (~45 s)

*Do:* stay on the dashboard; gesture at the top row, then the bottom row.
> "The layout goes from overview to detail. The bottom row compares all 25 videos, and B, E and F share the same rows,
> so you can read one video straight across. The top row zooms in on the one video you picked. Color always means cell
> line, and red always means your selection."

> "We got here by failing first. Putting all 25 growth curves on one chart was unreadable, so growth became small
> panels on a log scale. The raw track map was full of streaks, so stage shifts got their own view. Our process book
> has every version."

*Do:* (optional) click **Process book** in the header for two seconds.

> "So again: separate the microscope from the cells before you compare them. Thanks for watching."

---

## Recording checklist

- **Tool:** Zoom (record a meeting with all three of you and share one screen) is easiest, since everyone can talk
  from their own laptop. QuickTime (File → New Screen Recording, pick your mic) works if you record together in one room.
- **Audio:** use a headset or earbuds mic, not the laptop mic, in a quiet room. Do a 10-second test recording first and
  listen back.
- **Screen:** browser full screen, zoom 110–125% so labels are readable, bookmarks bar hidden, notifications off
  (Do Not Disturb). Start from Reset.
- **Time:** aim for 4:00. If over 5:00, cut the brushing in Part 3 first, then the family tree.
- It doesn't have to be one take: record each part separately and join them in iMovie / Clipchamp if that's easier.
- **Upload:** YouTube (Unlisted is fine) or Vimeo. Copy the video ID from the link (the part after `v=` or `youtu.be/`)
  and send it to whoever is updating the site.
