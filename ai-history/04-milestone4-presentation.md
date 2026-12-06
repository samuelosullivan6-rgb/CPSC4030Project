# Milestone 4: presentation script

*Nov 30, 2026 · Claude Code desktop app · model: Claude (Anthropic)*

Edited for readability: only the most important exchanges are kept, prompts are lightly cleaned up for spelling and grammar (meaning unchanged), and Claude's progress messages are cut, leaving its final answer for each request, which is unedited apart from removed links to local files and private pages. Routine requests and small follow-ups (e.g. commit and push, wording tweaks) are left out.

---

## Prompt

> I want a rough draft for our 4–5 minute presentation tomorrow. There are three of us: one title slide, then a walkthrough of the website. Person 1 introduces the project, Person 2 explains how the site is laid out and why, and Person 3 (me) shows the interactions. I want a template for each of our roles: what to say and what to point out.

### Claude

I wrote a rough draft that splits the talk into your three roles. It's at `website/presentation/speaker-roles-draft.md`, next to the older `demo-script.md`. I also sent you a copy. I based it on the site's code, the process book and that older script, so the numbers and click steps match what the site actually does. We haven't timed it out loud yet.

**How it's split up (about 4.5 minutes):**

- **Speaker 1, intro, 0:00–0:45, on the title slide.** Introduces the team and says we chose Use Case 1. Describes the data in one sentence: 25 time-lapse videos of 4 cell lines, about 230,000 annotated cell positions. Lists the four questions the dashboard answers: growth, speed, unusual cells, and problems with the experiment itself. Then hands off.
- **Speaker 2, layout and why, 0:45–2:00, pointing at the dashboard without clicking.**
  - The site goes from overview, to zooming and filtering, to details.
  - The top row (A growth, C track map, D lineage) is about the one video you've selected.
  - The bottom row (B stage shifts, E speed, F endings) compares all 25 videos, one row per video.
  - The "why" points: the bottom views line up so you can read one video straight across, colors mean the same thing everywhere, and earlier designs that failed on the real data led to the log scale and the separate stage-shift view.
- **You, live demo, 2:00–4:30.** Seven short steps:
  1. Click a video and it's selected in every view.
  2. Hover to see the same moment marked in two views.
  3. Show the stage shift where all 9 MCF10A videos jump at once, with the raw-positions on/off comparison. This is the main finding.
  4. Drag over a speed range in E to show only fast cells in C.
  5. Click "lost mid-image" in F to see where cells disappear.
  6. Hover branches of the 76-branch family tree.
  7. Point out that every view can be shared by URL, then give the takeaway.

  Each step has a backup URL in case a drag goes wrong live. Steps 2 and 6 can be cut if you're running long.

The draft also has a setup checklist (press Reset first, plus a local copy of the site in case the wifi fails) and short answers to likely questions, such as "how do you know it's the stage moving?" and "is lost mid-image the same as death?"

**Still to do:** decide whether Levi or Mir takes the intro and who takes the layout part, make the title slide, and do one timed run-through together.

**How we used it:** This became `presentation/speaker-roles-draft.md`.

---

## Prompt

> Can you check the website and verify everything in the script is accurate, in case there have been changes?

### Claude

I went through the 4-minute script on the live site and clicked through each demo step. The numbers and steps all match. Two lines need a small wording change.

**What matches:**
- The layout is what Person 2 describes: growth, track map and family tree on top; stage shifts, speed and how cells end on the bottom, with one row per video.
- The site has 25 videos and 4 cell types.
- The **9/9** marker is there, and the dark stripe sits on the MCF10A rows around 86 h.
- With raw positions on and a time window of about 80–92 h, the map shows long sideways streaks. With raw positions off, they go away.
- U87 is the fastest cell type. Its median is about 26 px per 15 min, compared with 12–19 for the other three.
- Clicking the dark red "lost mid-image" part of the U87 F2 row in F shows only those cells, marked with ✕ where they stop.
- After Reset, the family tree is lineage 1592 with 76 branches and 37 divisions. Hovering a branch highlights that cell's path on the map and marks its time on the stage-shift chart.
- The URL saves whatever you've selected.

**Two lines to change:**

1. **Your first line.** The site already opens with MCF10A F102 selected, so clicking it doesn't visibly change anything. It also clears the family tree, which comes back when you press Reset in step 6. Click a different video first, then F102. Or just say:
   > "By default it's showing this one video. You can see it's highlighted in red on every chart, and its cell paths are on the map."

2. **The speed step.** When you select a speed range, the fast cells turn **blue**. The red family from the selected lineage stays on the map too, so "only those stay colored" isn't quite right. Say:
   > "Here I can pick just the fastest cells, and they turn blue on the map. Most of them are bunched up on the right side."

**One tip for the live demo:** the branches in the family tree are thin lines, so move the mouse slowly over a vertical line until a tooltip pops up. My first hover missed.

**How we used it:** The two wording fixes it found went into the script.

---

## Prompt

> Help with my demo part: a script with specific clicking instructions.

### Claude

Here's your part with exactly what to click. It goes with the regular full-screen layout: a map in the middle of the top row, three charts across the bottom.

---

## Setup (before class)

1. Open https://samuelosullivan6-rgb.github.io/CPSC4030Project/
2. Click **Reset** in the top bar, next to the Sequence dropdown.
3. Leave it there. MCF10A F102 should show in the top-right corner of the page, along with "lineage 1592."

---

## Step 1: The selected video (~20 sec)

**Do:** Nothing. Just point.
- Point at the **thick red line** in the top-left growth chart.
- Point at the **red row "F102"** at the top of the bottom-left chart.
- Point at the **map** in the top middle.

**Say:**
"Right now we've got one video selected, and it's highlighted in red on every chart. The map up here shows where each of its cells moved."

---

## Step 2: The microscope moving (~45 sec)

**Do:** Point at the **dark vertical line** near the right side of the bottom-left chart (Stage shifts). It has a small blue **9/9** label above it.

**Say:**
"This dark line means all nine videos of this cell type jumped at the exact same moment. Cells can't coordinate like that, so it's the microscope that moved."

**Do:**
1. In the bottom-left chart, **click and drag sideways** across that dark line. Start a little to the left of it and let go a little to the right, so you cover roughly 80 to 92 on the hours axis at the bottom. A shaded box shows up, and the map now only shows that time window.
2. Tick the **"raw positions"** checkbox in the top-right corner of the map.

**Say:**
"This is that moment in the original data. It looks like every cell suddenly ran sideways."

**Do:** **Untick "raw positions."**

**Say:**
"We subtract the microscope's movement, and now it's just the cells."

**Do:** Click **Reset** to clear the time window.

---

## Step 3: The fastest cells (~30 sec)

**Do:** In the **Speed** chart (bottom middle), **click and drag sideways** from about **25** on the bottom axis all the way to the right edge. A shaded box appears.

**Say:**
"Here I'm picking just the fastest cells, and they turn blue on the map. Most of them are bunched up on the right side."

**Do:** Point at the **green rows at the bottom** of the speed chart.

**Say:**
"And the green cell type, U87, is clearly the fastest overall."

---

## Step 4: One cell's family (~30 sec)

**Do:** Point at the **tree** in the top-right chart (Lineage).

**Say:**
"This tree is one cell splitting over and over. By the end of the video it's 76 cells."

**Do:** **Move the mouse slowly** over one of the vertical lines in the tree until a small tooltip pops up. The lines are thin, so go slowly.

**Say:**
"When I hover a branch, it lights up exactly where that cell went on the map, and it marks when it happened down here." *(point at the box that shows up on the F102 row in the bottom-left chart)*

---

## Wrap-up (~15 sec)

**Say:**
"So the big takeaway is that before you compare how cells behave, you have to separate the microscope moving from the cells moving. Thanks! Any questions?"

---

## If something goes wrong

- **Drag didn't work, or the page looks off:** click **Reset** and keep going.
- **Step 2 drag is awkward:** paste this into the address bar instead. It opens with the time window and raw positions already set:
  `https://samuelosullivan6-rgb.github.io/CPSC4030Project/?win=320,370&raw=1`
- **Step 3 backup:** `https://samuelosullivan6-rgb.github.io/CPSC4030Project/?brush=25,70`

**How we used it:** Samuel's live-demo part followed these steps.

---

## Prompt

> Can we make the whole presentation more about what we learn from our design, rather than how it works?

### Claude

I rewrote the presentation script (shared Google Doc) so the whole talk is about what we learned, not just how the site works. It's the same doc and link. I kept your edit to the wrap-up, so it still ends on "Thanks!"

**How each part changed:**
- **Person 1** opens with two questions: do different cell types really behave differently, and can we trust the recordings enough to compare them?
- **Person 2** explains how the design makes the answers visible:
  - The log scale turns faster growth into a steeper line.
  - The lined-up rows let you compare videos and cell types at a glance.
  - The main findings are labeled right on the charts ("slow", "9/9").
- **Your demo** walks through four findings:
  1. **The microscope moved, not the cells.** All 9 videos jump at once. Ticking raw positions shows how uncorrected data would throw off any speed comparison.
  2. **Videos of the same cell type can differ a lot.** Two MDA-MB-231 videos barely grew, while another grew almost 8×.
  3. **The cell types really are different.** U87 is the fastest and MDA-MB-231 the slowest, and over half of U87 cells walk out of the frame.
  4. **You can't always follow a family to the end.** In one family, about a third of the cells that never split left the view, and 5 vanished mid-image. We flag those instead of guessing.
- **Wrap-up** sums up those three takeaways.

I checked the new numbers against the live site's data. Every finding uses the same clicks as before: tick raw positions, one drag, one hover.

There's a little more to say now, so it may run slightly over 4 minutes. Time one run-through. If it's long, Finding 2 is the easiest one to cut.

**How we used it:** This was the version we presented from, each of us in our own words.

---

