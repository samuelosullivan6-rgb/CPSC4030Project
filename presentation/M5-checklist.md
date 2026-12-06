# Milestone 5 checklist (due Dec 10, 2026)

Submit on GitHub + Slack. Graded on: process book, solution, implementation, presentation (site + screencast).

| # | Deliverable | Status | Owner | What's left |
|---|---|---|---|---|
| 1 | **Final website + code** | Done, live on GitHub Pages | Samuel | Embed the screencast (step 3b), final check, push |
| 2 | **Process book** (`process-book.html`) | Drafted, 3 yellow boxes left | Everyone | See "Process book to-dos" below |
| 3 | **Screencast** (3–5 min, narrated, on YouTube/Vimeo, embedded) | Script ready: `presentation/screencast-script.md` | All three record; ____ edits + uploads | Record, upload, embed |
| 4 | **AI prompt history** | Done: `ai-history/` + AI-use section of the process book | Samuel | Add a session 5 file at the end if wanted |
| 5 | **Peer assessment** | Not started | **Each person, individually** | Each person sends the professor a private Slack message assessing teammates and themselves. Not part of the repo. |

## Suggested split

- **Samuel:** embed the video, final site check, push, post links in Slack.
- **Levi:** process book: write the Milestone 3/4 feedback section (Section 7) and check the Evaluation (Section 8).
- **Mir:** edit and upload the screencast.
- **All three:** pick speaker A/B/C, rehearse once, record the screencast, do your own peer assessment.

## Process book to-dos (`process-book.html`)

Search the file for `class="todo"`. Each yellow box says what to add. Delete the box when done.

1. Top banner: delete it last, when everything else is done.
2. Section 7: feedback from the Milestone 3 checkpoint and Milestone 4 presentation, and what we changed.
3. Section 8 Evaluation: read it, fix anything you disagree with, add your own takeaways.

## Screencast

1. Fill in speaker names at the top of `screencast-script.md`.
2. Record (see the recording checklist at the bottom of the script). 3:00–5:00. Takeaway is in the first 30 seconds.
3. Upload to YouTube (Unlisted) or Vimeo.
3b. Embed in `about.html`: replace the `<span>Screencast coming…</span>` line inside `<div class="video">` with
   ```html
   <iframe src="https://www.youtube.com/embed/VIDEO_ID" title="CellTrack Explorer screencast" allowfullscreen></iframe>
   ```
   (Vimeo: `https://player.vimeo.com/video/VIDEO_ID`.) Also put the video link in `README.md`.

## AI prompt history

Done. `ai-history/` has one cleaned transcript per milestone plus a README naming the tool and model. Levi and Mir
used no AI tools, which the README and the process book both say.

## Before submitting

- [ ] All yellow `todo` boxes gone from `process-book.html`
- [ ] Video plays on the live About page
- [ ] Site loads in a private window; Reset works; no console errors
- [ ] Instructor (GitHub `IuricichF`) is a collaborator on the repo
- [ ] Repo link + site link + video link posted (and pinned) in the group Slack channel
- [ ] Each person submitted their peer assessment
