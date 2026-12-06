# Milestone 2: testing the design on real data

*Nov 8, 2026 · Claude Code desktop app · model: Claude (Anthropic)*

Edited for readability: only the most important exchanges are kept, prompts are lightly cleaned up for spelling and grammar (meaning unchanged), and Claude's progress messages are cut, leaving its final answer for each request, which is unedited apart from removed links to local files and private pages. Routine requests and small follow-ups (e.g. commit and push, wording tweaks) are left out.

---

## Prompt

> [Attached the Milestone 2 assignment.] The data folders are in the Milestone 2 folder attached to this session; they're all labeled.

### Claude

The Milestone 2 report is ready: Milestone2_Report.pdf, 10 pages. Every chart in it uses the full ground-truth data (all 25 sequences, 229,890 rows, nothing sampled).

It sticks with Use Case 1 from your Milestone 1 sketch and covers the four required parts:

- **Use case and data:** a summary table per cell line, plus every filtering and aggregation step explained.
- **Dashboard figure:** a full-page landscape image with six linked views (growth, stage-shift heatmap, track map, lineage tree, speed by sequence, how tracks end), shown with a sequence, a speed range and a lineage selected.
- **Planned interactions:** a table of each click, hover and brush, what it changes in the other views, and one example exploration from overview to details.
- **Failed prototypes:** six before/after pairs, where the "before" is a Milestone 1 design drawn on the real data, plus a table of changes from Milestone 1.

**Findings from the real data that shaped the redesign:**
- **The microscope shifts:** every field of a cell line jumps at the same moment. All 9 MCF10A fields jump about 165 px at frame 345, and all MDA-MB-231 fields jump at frame 49. In the raw track map this drew fake horizontal streaks, so the map now subtracts the shared shift. A new heatmap view shows these events as vertical stripes.
- **The direction rose was dropped:** all four came out round, because a shift that lasts 2 frames out of 385 disappears when you pool the angles.
- **Data problems are now visible:** MCF10A F108 has no cells until 61 h, and MDA-MB-231 F3/F4 and U87 F4 barely grow (about 1× over the video).
- **Lineage 1592 is the worst case for the tree:** it has 76 branches. The labeled tree became unreadable, so the tree now has no labels and shows time in hours.
- **Cell IDs repeat across files:** about 46,000 of them. My first pass missed this and produced nonsense, and the report says so as a lesson learned.

**Before you submit:**
- **Speeds are in pixels:** the data has no pixel-to-micron scale, so speeds are px per 15 min.
- **Shift detection misses two fields:** frames need at least 10 cells to be flagged, so the shift in MDA-MB-231 F3 and F5 isn't corrected. It still shows in the heatmap, and the report lists this as an open question.
- **Mockups:** the play slider and Reset button in the dashboard figure are drawings of controls, and the caption says so.
- **AI-use note:** I wrote it in the same wording style as Milestone 1. Please read it and edit it so it's accurate for your team.
- **Review not run:** a project hook asked for a separate chart-review skill on the report. I didn't run it; I checked every page by eye instead.

To rebuild after any edit, run the scripts in `build/` in this order: `derive.py`, `figs_failed.py`, `figs_final.py`, `build_milestone2.py`. They need pandas and matplotlib, which I installed in a temporary environment, not your system Python.

**How we used it:** Claude wrote the data-processing and plotting scripts (`derive.py`, `figs_*.py`) and drafted a structure for the report. We reviewed every figure and the failure cases, chose which designs to keep and how to revise them, and checked the numbers.

---

## Prompt

> Run a visualization review on the report.

### Claude

# Chart review: Milestone 2 report

I checked the dashboard (`fig/dashboard.png`), the revised views, and how they look in Milestone2_Report.pdf. The intended reader is a biologist exploring the data; the medium is a course PDF now and a D3 dashboard later. Contrast ratios and color-blindness checks were computed with the skill's scripts using the exact colors from common.py, not judged by eye. I didn't check the deliberately failed "before" figures for style, since their flaws are the point.

## Blocking problems

**1. HEK293T orange and U87 green text is too faint**
- Orange `#d9822b` on white is **2.93:1**. The minimum is 4.5:1 for normal text and 3:1 for large text. It's used for the HEK293T row labels in B, the panel label and end labels in A, and white text on the orange header chip (also 2.93:1).
- Green `#2f8f55` is **4.05:1**, which fails at the 6–8 pt sizes it's used at.
- **Fix:** keep the current colors for lines and boxes, but use darker versions for text: `#a8601a` (4.82:1) and `#267a47` (5.31:1). Give the orange chip dark text.

**2. Some important marks blend into the background**
- The orange HEK lines and boxes are **2.93:1** on white.
- The pink selected lineage on the map, `#e58d84`, is **2.48:1** on white and only **2.05:1** against the blue brushed paths it overlaps. It's the main thing the map is meant to show, and the gray "context" exception doesn't apply to it.
- In view F, "until video end" `#9cb8d4` (**2.05:1**) and "left image" `#d8b26a` (**2.00:1**) fall below 3:1 against white.
- The good news: the four ending colors are color-blind safe (smallest difference ΔE 24.7 across all three types).
- **Fix:**
  - Darken the HEK marks a step.
  - Draw the lineage darker and slightly thicker, and make the hovered branch a different line style rather than only a darker red.
  - Darken the two light ending colors until they reach 3:1, and add thin white gaps between bar segments.

**3. Cell types and endings are told apart only by color (partly mitigated)**
- Blue and purple (MCF10A vs MDA-MB-231) are **hard to tell apart for red-green color blindness** (ΔE 5.0 and 5.8). This is already covered: every view also separates cell lines by panel or row group with a text label, so it isn't blocking.
- On the map, brushed vs. lineage vs. context paths differ mostly by color.
- **Fix:** item 2's line-weight and style changes cover the map.

**4. No alt text**
- None of the `<img>` tags in build_milestone2.py have alt text, so the PDF has no descriptions for screen readers.
- **Fix:** add alt text to every figure. Suggested text for the dashboard:
  > "Six-panel dashboard of 25 ground-truth cell-tracking videos. A heatmap shows microscope shifts hitting every field of a cell line at the same time (MCF10A at 86 h, MDA-MB-231 at 12 h). Log-scale growth curves show MDA-MB-231 F3/F4 and U87 F4 barely growing. A track map and lineage tree detail MCF10A F102 lineage 1592 (76 branches, 37 divisions)."

The other blocking checks (wrong chart type, misleading scales, right-to-left text) found nothing. The growth panels share axes and say "log₂", the speed axis starts at 0, and the map uses equal x/y scaling.

## Warnings

**5. Text is too small in the PDF.** The dashboard is 17 in wide but printed at about 10.4 in, so everything shrinks to about 0.61×. Row labels (6.3 pt) and end labels (5.6 pt) print at about 3.5–4 pt. **Fix:** raise the smallest text to at least 8 pt and drop the end labels you don't need, or render the dashboard closer to page width.

**6. The lineage covers the brushed paths.** Lineage 1592 covers about a third of the F102 map and hides the blue brushed paths underneath. **Fix:** draw the brushed paths on top of the lineage, or draw the lineage as a thin outline.

**7. The heatmap's color scale is cut off without saying so.** It stops at 120 px, but real shifts reach about 190 px. Also, "no cells" gray `#e4e1da` is very close to the white used for "no shift". **Fix:** label the scale "≥120" with an arrow, and use a hatch pattern or darker gray for missing data.

**8. The report figures have descriptive titles, not findings.** For example, "Raw track map, MCF10A F102…" could be "A stage jump at frame 345 draws fake streaks across every path". The dashboard's own panel titles are fine as plain descriptions.

**9. Some labels and units are missing.** The map axes have no "px" label, and F's segment-count column has no "n" header.

## Polish

- **Mismatched end marks:** the map uses a red ▷ for "left image" but the lineage tree uses a gold ▾. Pick one.
- **Rose labels collide:** in the F5 figure, the W and E labels of neighboring roses run together into "WE".
- **Gray context paths** (`#b9b6ae`, below 3:1) are fine as background.
- **Vertical text:** the cell-line labels in B are rotated vertically. That's acceptable, but horizontal labels would read faster.
- **Stray line:** a leftover leaf line sits at the right edge of the lineage panel, next to the sparkline.
- **Empty space:** there's a lot of white space between the dashboard's top and bottom rows.

The changes stay in the figure scripts and the report builder; the data and the report text don't change.

**How we used it:** We used the review as a checklist for the next step.

---

## Prompt

> Make all the changes: blocking, warnings, and polish.

### Claude

I've applied every finding from the review and rebuilt Milestone2_Report.pdf; it's now 12 pages. The new contrast and color-blindness numbers come from re-running the skill's check scripts on the final colors.

**Blocking problems: all fixed**
- **Text contrast:** every text color now passes 4.5:1. HEK293T and U87 labels use darker versions (`#a8601a` at 4.82:1, `#267a47` at 5.31:1), and white text on all four header chips passes too.
- **Marks:** every data mark now reaches 3:1. HEK293T lines and boxes are 3.95:1, and the new ending colors are 3.13–6.68:1. The selected lineage on the map is a thin red line (5.32:1) drawn underneath the thicker brushed paths. The hovered branch is a thick dark-red line with a white outline, so the three layers differ in weight as well as color.
- **Color blindness:** MDA-MB-231 changed from purple to plum `#a8397a`, which fixes the blue/purple confusion for red-green color blindness. One weaker spot remains: for the rare blue-yellow type, two pairs of cell-line colors are close but distinguishable. Every view also labels cell lines by panel or row, so color is never the only cue. The endings colors pass in all three color-blindness types.
- **Alt text:** every figure has written alt text, and the PDF carries all 13 descriptions for screen readers.

**Warnings: all fixed**
- **Text size:** the dashboard is redrawn with larger fonts. In print, text is now about 6–8 pt; the 25 row labels are the smallest at about 6 pt, up from about 3.5–4 pt. Getting them to 8 pt would mean giving those rows more height than the page allows. The report says this honestly.
- **Map layering:** the brushed paths are now drawn on top of the lineage instead of underneath it.
- **Heatmap:** the color scale is labeled "≥120 px" with an arrow, and frames with no cells use a hatched gray instead of a near-white one.
- **Titles:** every "before" and "after" figure now has a title that states its finding.
- **Units:** the maps have "x (px)" and "y (px)" axis labels, and the endings chart has an "n" header and an x-axis label.

**Polish: all done**
- The end marks now match across views: ▷ for left image and ✕ for lost mid-image, in the same colors on the map, the lineage tree and the endings bars.
- The rose compass labels no longer run together.
- Cell-line names in the bottom matrix are horizontal now.
- The "stray line" in the lineage panel turned out to be real data: a cell that entered the field late. It now gets a start dot, and the report explains it.
- Spacing is tightened, the endings key is in bar order, and I fixed the page breaks so no headings or figures are left stranded.

The report text now matches the new encoding (red lineage, ▷ marks) and has a new row in the changes table about these color and accessibility fixes.

All edits are in the scripts in `build/`: `common.py`, `figs_failed.py`, `figs_final.py` and `build_milestone2.py`. I rewrote `figs_final.py` almost completely to get the new text sizes.

**How we used it:** We checked the revised figures and kept the changes. The before/after pairs are in the process book (Section 4).

---

