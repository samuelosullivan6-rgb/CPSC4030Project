# Milestone 1: use case and dashboard sketch

*Oct 7, 2026 · Claude Code desktop app · model: Claude (Anthropic)*

Edited for readability: only the most important exchanges are kept, prompts are lightly cleaned up for spelling and grammar (meaning unchanged), and Claude's progress messages are cut, leaving its final answer for each request, which is unedited apart from removed links to local files and private pages. Routine requests and small follow-ups (e.g. commit and push, wording tweaks) are left out.

---

## Prompt

> Can you recommend use cases or ideas for the rest of the project?

### Claude

I created **Desktop → FALL 2026 COURSEWORK → CPSC 4030 → Project** and copied in the project sheet (`project-2026.docx`) and the syllabus. If "input" was meant to be a subfolder name, tell me and I'll add it.

## Which use case

| | Data needed | Pros | Cons |
|---|---|---|---|
| **UC1: Cell behavior** | Dataset 1 only | Rich views (movement, lineage trees, growth over time); the error-detection task makes a strong overview | The one most classmates will probably pick |
| **UC2: Choose a model** | Datasets 1 + 2 | Clear story ("which model fits my cell line?") | You have to compute accuracy metrics yourself; Dataset 2 has only IDs, so you join it to Dataset 1 for positions |
| **UC3: Debug models** | Datasets 1 + 2 | Most analytical; failure patterns are interesting | Most preprocessing, and the hardest to make clear to a viewer |

**I recommend UC1.** It needs one dataset, so you can put your effort into design and D3 instead of data joins, and every one of its tasks maps to a distinct chart type, which the assignment rewards. Pick UC2 if you want something that stands out more.

## UC1 dashboard idea

The raw rows are per-cell-per-frame, so you'd first compute summaries:
- **Per track:** duration (frames × 15 min), total path length, net displacement, straightness (net ÷ path), mean speed, number of divisions, and how it ends (division, `no_future`, or end of video).
- **Per sequence per frame:** cell count and the average movement of all cells.

**Overview: sequence health grid.** Small-multiple line charts of cell count over time, one per sequence, grouped by cell line. An empty sequence shows as a flat zero line, and a slow-growing culture as a shallow slope. A second line for average frame-wide movement catches microscope bumps: if every cell jumps the same way in the same frame, that's the scope moving, not biology.

**Zoom and filter: track distributions.** Box or strip plots of duration, speed and straightness, one per cell line, to compare cell types. Optionally a scatter of duration vs. net displacement to spot outliers like very long or very fast tracks. Brushing a range filters the other views.

**Spatial track view.** Cell paths drawn on the 1224×904 px image area for the selected sequence, with a frame slider. This shows clustering, edge effects and drift.

**Details on demand: lineage tree.** Click a track to see its division tree, like the diagram in the project sheet, with time running down. Divisions branch, and endings are marked by type. Add a small stats panel for the selected track.

**Optional: direction rose.** A circular histogram of ANGLE_DEG. Cell movement should spread fairly evenly in all directions, so a strong lean one way suggests drift.

**Interactions:** clicking a sequence filters everything to it; brushing a distribution highlights those tracks in the spatial view; clicking a track opens its lineage tree; hovering shows a tooltip. That covers overview → zoom and filter → details on demand.

**Discarded alternatives to document:**
- **Parallel coordinates for track metrics:** too cluttered with thousands of tracks.
- **3D space-time cube:** cells hide each other, and it's hard to build in D3.
- **Animation as the only spatial view:** it's hard to compare one moment against another.
- **Pie chart of track fates:** we judge angles less accurately than lengths, so bars are better.

Those reasons tie back to the effectiveness rankings from class.

**Watch out:** `no_future` can mean the cell died *or* moved out of the image, and there's no apoptosis column. You can guess from position: a track ending near the image edge probably left the frame, and one ending in the middle probably died. Mention that in your write-up.

## Rest of the project
1. **10/15, Dashboard Sketch:** the design above, drawn by hand, plus the write-up.
2. **Once you have the data:** a Python/pandas script that turns the CSVs into small summary JSON files for each track and each sequence-and-frame.
3. **D3 build:** one module per view, sharing the current selection between them, then the linked interactions.
4. **Polish:** consistent cell-line colors, a layout that fits one screen without scrolling, and notes on AI use (the syllabus requires citing it).

I can write this up as a planning doc in the Project folder, or go straight to a Milestone 1 draft: mockups of the main sketch and alternatives you can redraw, plus the written sections.

**How we used it:** We picked Use Case 1, as recommended. The view ideas (growth small multiples, track distributions, track map, lineage tree) became the starting point for our sketch; we kept the list of discarded alternatives for the write-up.

---

## Prompt

> Go with UC1 and make the Milestone 1 draft.

### Claude

I made the Milestone 1 draft: Milestone1_Dashboard_Sketch.pdf, 6 pages, saved in your new CPSC 4030/Project folder. It covers every item the assignment asks for, written in first person in a casual student voice.

1. **Use case:** UC1, with your reasons for picking it, the questions the dashboard should answer, and a table of the summary values you'd compute from Dataset 1.
2. **Dashboard sketch:** a full landscape page in a hand-drawn wireframe style, all on one screen with no scrolling. It has 5 linked views, each a different chart type:
   - **A.** One small cell-count chart per sequence, with a strip underneath that flags possible microscope drift.
   - **B.** Box plots of a track metric by cell line, with brushing.
   - **C.** A map of cell paths with a frame slider.
   - **D.** A lineage tree with a detail panel.
   - **E.** Two direction "rose" charts comparing the selected sequence with its cell line.
3. **Per-view descriptions:** for each view, which attributes it uses, the visual channels, and what it should reveal. These refer back to the effectiveness rankings from class.
4. **How the views work together:** a walk-through following "overview first, zoom and filter, then details-on-demand," plus a table of the interactions.
5. **Six discarded alternatives,** each with a small sketch and why it was dropped. They include "my first idea was three scatterplots," which shows you explored beyond your first idea, as the assignment asks.

Things to check before you submit:
- **The AI use note at the end is a placeholder.** The syllabus requires you to document AI use, so edit it to match what you actually did.
- **Hand-drawn vs. digital:** the assignment's sentence is cut off ("can be either hand drawn…"). If your professor wants hand-drawn sketches, use these as a guide and redraw them.
- **The chart shapes in the sketches are made up,** and the caption says so. Once you have the real data, some of the details in section 5 ("Things I still need to figure out") may change.
- **To edit the text or layout,** change `build_milestone1.py` and run `python3 build_milestone1.py` to rebuild the PDF.

**How we used it:** Claude generated the sketch PDF and wireframes. We reviewed it, decided which views to keep and drop, and edited the text.

---

