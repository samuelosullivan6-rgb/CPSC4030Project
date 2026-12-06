# Milestone 3: the D3 website

*Nov 17, 2026 · Claude Code desktop app · model: Claude (Anthropic)*

Edited for readability: only the most important exchanges are kept, prompts are lightly cleaned up for spelling and grammar (meaning unchanged), and Claude's progress messages are cut, leaving its final answer for each request, which is unedited apart from removed links to local files and private pages. Routine requests and small follow-ups (e.g. commit and push, wording tweaks) are left out.

---

## Prompt

> Yes, set it up. (Then gave the GitHub repo URL.)

### Claude

I built the site in a new folder, website/, and tested it in the browser. It's linked to your repo, but nothing is committed or pushed yet.

**Dashboard (index.html)**
- All six views from your Milestone 2 design are now in D3, using the real data. Together they fit on one screen.
- The views are linked:
  - Click a sequence to select it everywhere.
  - Drag across B's time axis to show only that window in the map (C).
  - Drag across E's speed axis to color those cells in the map.
  - Click an outlier dot in E, or a path in C, to open that cell's family tree in D.
  - Hovering a branch in D highlights its path in C and marks its time span in B.
  - Click a colored section of an F bar to show only cells with that ending.
  - There's also a raw/corrected positions toggle, the cell-line chips, and Reset.
- All of these worked in testing with no console errors. The numbers match your report: for example, 305 paths for MCF10A F102, and 37 divisions and 76 branches for lineage 1592.

**Process book (process-book.html)**
- It's built from your M1 and M2 write-ups: the questions, data cleaning, the M1 sketches and dropped alternatives, all six M2 failures with before/after figures, insights so far, and a section on the D3 implementation.
- Yellow boxes mark what the team still has to add: screenshots of the D3 version, the evaluation, and your AI-use statement. The draft says Claude wrote this milestone's code; edit that to match what your team actually did.

**Other files**
- **about.html:** project summary and a placeholder for the screencast embed.
- **README.md:** how to run, rebuild the data, and deploy.
- **scripts/export_data.py:** regenerates the JSON from your `Milestone 2/build/derived` tables. It needs pandas, which your system Python doesn't have; it's listed in `requirements.txt`.

**Things only you can do on GitHub** (no GitHub tools are available here):
1. Add `IuricichF` and your teammates as collaborators: **Settings → Collaborators**.
2. After the push, turn on Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**. The site will then be at `https://samuelosullivan6-rgb.github.io/CPSC4030Project/`.
3. Post the repo and site links in your group Slack channel and pin them.

The push adds about 14 MB, mostly the data files and process-book images. I kept your repo's existing LICENSE and added your original README line to the new one.

To preview locally, start the "website" server from the preview pane, or run this in the `website` folder:
```bash
python3 -m http.server 8000
```

**How we used it:** Claude generated the D3 code for all six views, the JSON export script, and the first draft of the process book from our Milestone 1–2 designs. We set up the repo and GitHub Pages and tested the site.

---

## Prompt

> Run a visualization review on the website.

### Claude

# Visualization review: CellTrack Explorer dashboard

I reviewed the dashboard's six views, which are linked to each other and meant for exploring cell-tracking data in a browser. I checked every color with the skill's contrast and palette scripts. The overall design holds up: there's no chart that suits the data poorly and no misleading scale. Most of what I found is accessibility and labeling.

## P0: must fix (3)

**1. No text alternative (rule 6).** None of the six charts has a description a screen reader can read; only the small sparkline in D does.
*Fix:* give each chart `role="img"` and an `aria-label` that states its main finding, not just what it shows. For example, for B: *"Heatmap of shared cell movement per frame for 25 sequences. Stage shifts appear as vertical stripes across whole cell lines at the same moment, e.g. all MCF10A fields at 86 h."*

**2. Text contrast fails on two header chips (rule 4).** White text measured 3.95:1 on the HEK293T chip and 4.05:1 on the U87 chip. The minimum is 4.5:1, and 12 px bold doesn't count as large text.
*Fix:* use the darker text versions of those colors for the chip backgrounds, which already exist in the code: `#a8601a` (4.82:1) and `#267a47` (5.31:1).

**3. Neighboring bar segments in F blend together (rules 3 and 5).** The pairs measured 2.13:1 (divided vs. until video end), 1.04:1 (until video end vs. left image) and 2.02:1 (left image vs. lost mid-image). A 0.8 px white gap is the only thing separating them. Each color passes against white, and the four colors are color-blind safe (ΔE ≥ 20). The real problem is that color is the only way to tell the endings apart.
*Fix:* widen the white gaps to 1.5–2 px. Also print the percentage inside any segment wide enough to hold it, so the legend isn't the only key.

## P1: strong warnings (4)

**4. Missing units and definitions (rule 12).**
- C's axes have no labels; they need "x (px)" and "y (px)".
- "Cell segment," the unit in E and F, isn't defined anywhere on the dashboard. Add one line, e.g. *"segment = one cell from birth or entry to division or exit"*.

**5. Unmarked guess (rule 13).** "Lost mid-image" is an inference, not something the data records. Your Milestone 1 plan said to flag it with a "?". Add *"(possible apoptosis or annotation gap)"* to F's legend and tooltip and to C's key.

**6. No clear takeaway (rule 10).** The view titles describe what's shown, not what to notice. Your strongest findings aren't marked on the charts. I'd add two or three light notes:
- B: "frame 345: all 9 MCF10A fields shift together"
- A: "MDA-MB-231 F3/F4 and U87 F4 barely grow"
- E: "U87 fastest (median 25.7 px/15 min)"

**7. Legend dependence (rule 11), minor.** F relies on a four-item legend. The percentage labels from fix 3 would mostly solve this.

## P2: polish (3)

**8. Gray context paths in C (rule 5 exception).** `#b9b6ae` measures 2.03:1 and is drawn at 65% opacity, so it's lighter still in practice. This is allowed because the gray is deliberately muted background. But when an ending filter is on, the opacity drops to 35% and the context nearly disappears; I'd keep it at 50% or more.

**9. Small text (rule 14).** Legends, end labels and the n counts are 9–9.5 px. That's readable at 1440 px wide but tight on a 1280 px laptop; raise the minimum to 10.5–11 px.

**10. Layout (rule 17).**
- Subtitles in the B, E and F headers get cut off ("drag to brush a…"). Shorten them or move the instructions into a help tooltip.
- With one cell line hidden, A leaves an empty quarter of its 2×2 grid; use a 3×1 layout for three panels.

**Passed with no issues:**
- Rule 1 (right chart for the task).
- Rule 2 (scales: A's log₂ axis is shared and labeled, C keeps square pixels, D uses the same 0–96 h time range as A and B, F runs 0–100%).
- Rule 8 (precise encodings: position-based throughout).
- Rule 16 (palette use: the heatmap's ordered scale suits ordered data).

Cell lines are always identified by panel or row position as well as by color. The cell-line palette is color-blind safe, with some close pairs for tritanopia, and those are already backed by labels.

**Not checked:** keyboard access, which belongs to the accessibility review, not this rule set. Right now every interaction needs a mouse.

**How we used it:** We chose to apply the P0 (must-fix) and P1 findings.

---

## Prompt

> Apply P0 + P1.

### Claude

I applied all the P0 and P1 fixes. They're only on your computer so far: nothing is committed or pushed, so the live site still shows the old version.

**P0 fixes (must-fix):**
1. **Alt text:** all six charts now have a screen-reader description that states the main finding, built from the live data. For example, E reads "U87 median 25.7, MDA-MB-231 median 12.0…". The descriptions update when you change the selection or hide a cell line.
2. **Chip contrast:** the cell-line buttons now use the darker version of each color. White text measures 4.82:1 on HEK293T and 5.31:1 on U87, up from 3.95 and 4.05. All four now pass.
3. **F's bar segments:** the white gaps are about twice as wide (1.8 px), and each segment wide enough to hold it shows its percentage. That text is dark on the two light colors (5.56:1 and 5.37:1) and white on the two dark ones (6.68:1 and 6.56:1).

**P1 fixes:**
- **C:** the map axes are now labeled "x (px)" and "y (px)".
- **E:** the top of the chart now defines a segment as "one cell from birth/entry to division/exit".
- **"Lost mid-image":** marked as a guess (possible apoptosis or annotation gap) in F's legend and tooltip, C's key and the alt text.
- **Annotations:** the charts now point out the findings on their own, all calculated from the data:
  - **B:** a ▼ above any frame where most fields of a cell line shift together, labeled like "9/9" (MCF10A at about 86 h) or "4/6" (MDA-MB-231). Where labels would collide, only the biggest shows; hover any ▼ for its details.
  - **A:** cultures that barely grow are labeled with their fold change: MDA-MB-231 F3 and F4, and U87 F3 and F4. U87 F3 shows "×1.4 slow". The Milestone 2 report didn't call it out, because the cutoff here is under 1.5×.

**Two bugs I fixed while testing:**
- D's summary table was overlapping the family tree.
- B, C, E and F could draw before the page finished sizing them; those draws are now skipped until the panes have a size.

A fresh browser tab loads the dashboard with no console errors.

The "review → fixes" step would also make a good process-book entry, with before and after screenshots of F and B. Grading counts the documented design process.

**How we used it:** The changes and the reasons for them are in the process book's design-review table (Section 6).

---

## Prompt

> Do everything you can do right now.

### Claude

I've done every to-do item I can do from here and tested the result locally. None of it is committed or pushed yet, so the live site still shows the previous version.

**The dashboard**
- **Keyboard access:** there are now Sequence, Lineage and Ending menus, and the row labels in B can be selected with Tab and Enter. One gap remains: the two drag ranges (time in B, speed in E) still need a mouse.
- **Shareable links:** every selection is saved in the page address. For example, [`?brush=25,70`](https://samuelosullivan6-rgb.github.io/CPSC4030Project/?brush=25,70) opens the site with fast cells highlighted. This also gives you a fallback during the demo if a drag goes wrong.
- **Polish fixes:**
  - When an ending is selected in F, the other paths in C stay visible.
  - A shows three panels side by side when one cell line is hidden.
  - The "slow" labels in A no longer run past the top of the panel.
- **Laptop and phone layouts:**
  - On a 1280×720 laptop, row text in the bottom views now shrinks to fit, so the 25 labels no longer overlap.
  - On a phone the page no longer scrolls sideways.
  - The C and D panels no longer overlap their own key and summary.
- **Old-file fix:** I found a bug where browsers mix old and new script files after an update, which can leave the page stuck on "loading data…". Every file is now loaded with a version tag. The README explains how to update the tag on each release.

**Code for the final delivery**
- Your Milestone 2 processing scripts are now in the repo under `scripts/pipeline/`. They read the raw data from your Milestone 2 folder by default, so they still work outside it.
- I re-ran the full pipeline from the raw files, and it reproduces the site's data files exactly.
- The raw dataset is still not committed because it's large.

**Process book**
- Six high-resolution screenshots of the dashboard, including raw vs. corrected positions side by side.
- A section on the design review: what it found and what changed, with before and after images.
- "Still open" now marks two items as team decisions: the cross-field stage-shift correction and the frame slider.

**Presentation**
- **Title slide:** CellTrack Explorer — Title Slide (private link, removed). It has the title, team, site address and a dashboard screenshot, plus a timed demo outline in the speaker notes. It downloads as PowerPoint from the Share menu. It's private, so teammates can't open the link until you share it from that menu.
- **Demo script:** presentation/demo-script.md has a five-minute plan with a backup link for each step, how to run the site offline, and answers to likely questions.
  - The speaker slots and the closing takeaway are placeholders for your team.
  - The demo needs a "lost mid-image" bar for a U87 row in F. To skip that click, use the backup link for U87 F2: `?seq=U87%20F2&track=none&ending=3`.

**Final checks:** every link on the three pages works, and all 26 process-book images load. A fresh tab shows no console errors.

**Still yours to do:**
- **GitHub and Slack:** add `IuricichF` and your teammates as collaborators, then pin the repo and site links in Slack.
- **Process book:** write the AI-use statement and the evaluation.
- **Team decisions:** decide the two "Still open" items, then act on the Milestone 3 feedback when it arrives.
- **Presentation:** assign speakers and rehearse.
- **Final delivery:** record the screencast and send me the link to embed. Each of you also has a peer assessment.

**How we used it:** Claude added keyboard access, shareable URLs, the pipeline code and process-book screenshots. We reviewed and pushed the changes.

---

## Prompt

> What are the two team decisions? What do you recommend?

### Claude

Both are in the "Still open" list in Section 6 of the process book. I checked the data for the first one, and that check changed my recommendation.

## Decision 1: correct stage shifts in fields with only a few cells

**The issue:** a frame is treated as a microscope shift only when three things hold:
- the cells move together (coherence > 0.9),
- the shift is more than 40 px,
- and **at least 10 cells** are present.

The 10-cell minimum was added in Milestone 2 to stop false alarms. But it also means some real shifts in sparse fields are never corrected. Those cells keep a fake jump in their paths in C, and that jump inflates their speed in E.

**What the data shows:** I listed every field that *wasn't* flagged at a frame where most fields of its cell line *were*:

| Field | Frame | Cells | Shift | Coherence | Real shift? |
|---|---|---|---|---|---|
| MDA-MB-231 F3 | 49–50 | 6–7 | 63–84 px | 0.99–1.0 | **yes, missed** |
| MDA-MB-231 F5 | 49–50 | 8–9 | 126–138 px | 1.0 | **yes, missed** |
| U87 F3 | 264 | 5 | 94 px | 0.99 | **yes, missed** |
| HEK293T F2, F5, F8 | 8–11 | 21–34 | ≤ 1.6 px | ≤ 0.43 | no, these fields didn't move |
| U87 F1 | 0–3, 278–287 | 17–42 | ≤ 14 px | ≤ 0.61 | no |

The process book's idea was to flag any field whenever most of its line is flagged. That rule would be **wrong**: it would "correct" the HEK293T and U87 F1 fields, which didn't move.

**My recommendation: implement a narrower rule.** Keep the coherence and shift tests. Drop only the 10-cell minimum, and only at frames where most fields of the same line are already flagged.

On this data, the narrower rule fixes exactly the 5 missed field-frames above and adds no false ones. It's a small change to `derive.py` plus a rebuild of the data. It also delivers what your Milestone 2 report promised, and it gives the process book a good story: the obvious rule would have been wrong, and the data showed why.

## Decision 2: a frame slider or play button for C

**The issue:** in Milestone 1 you planned a slider and play button that would animate the paths in C over time. In the D3 version, dragging across B's time axis does this job instead: only path pieces inside that window are drawn in C.

**My recommendation: don't add it. Keep the brush, and explain the choice in the process book.**
- **Your own design argument:** Milestone 1 dropped the "animation-only map" because of change blindness and because you never see a whole path at once. A play button brings that problem back.
- **The brush does more:** it picks any window, and it's tied directly to the stage-shift heatmap where the time questions come from. For example, you can drag around the 86 h stripe and compare raw against corrected.
- **The time is better spent elsewhere:** the evaluation and the screencast count toward the grade; another control mostly doesn't.

The process-book note can be two sentences: "We replaced the planned slider with a time brush in B. It shows whole path segments instead of animating them, which avoids the change blindness we cited in Milestone 1, and it ties the time window directly to the stage-shift view where time questions start."

If your team agrees, I can do both now: implement and verify the narrower shift rule, rebuild the data, and write both decisions into the process book.

**How we used it:** We agreed with both recommendations (correct sparse fields only when their own cells move together; keep the time brush instead of a frame slider).

---

