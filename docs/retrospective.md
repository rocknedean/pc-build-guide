# Project Retrospective: First PC Build Guide

| | |
|---|---|
| **Project:** | First PC Build Guide: A Two-Page Website and Project Package |
| **Project manager:** | Rockne Dean |
| **Project dates:** | 11/30/2026 to 12/09/2026 |
| **Related documents:** | [scope.md](scope.md), [plan.md](plan.md) |

## Purpose

This retrospective looks back at how the project went, following PMUPM Chapter 7: what went well, what went wrong, and what I would do differently. The goal is to learn from what happened without blaming anyone, so that the next project goes better. Where I say "the plan," I mean `plan.md`, and where I say "the scope," I mean `scope.md`.

## What Went Well

1. **I chose a topic I know, so the effort went into planning.** I have built more than 20 computers since my first in 2020, so I did not have to research the content. That freed my time for the scope, the risk analysis, and the schedule, which is where most of the grade is.
2. **The scope gave me something to measure against.** Writing the results in measurable terms (0 validator errors, at least five common mistakes, at least six assembly steps) meant I could tell whether a task was done instead of guessing. I used the same list for the final check.
3. **Peer review improved the project.** Aisha Faiza's feedback led to two real changes: the parts diagram, and a highlighted Common Mistakes section instead of a short list. I weighed each comment against my exclusions and the 10-day schedule before accepting it, and I recorded the decision and the reason in `scope.md`.
4. **I used the change-control habit from Chapter 6 on my own changes.** When I added native checkboxes to the checklist, I estimated the effect on time, scope, quality, resources, budget, and risk, and I recorded it in the scope as a deliberate exception to the "no interactivity" exclusion.
5. **The technical choices stayed simple.** I used plain HTML and CSS, free tools, and GitHub Pages. This is the "withered technology" idea from *Range* (Chapter 9): well-understood tools used well, so my attention stayed on the project and not on the tooling.
6. **The pages validated.** The Nu HTML Checker reported 0 errors on every file I checked, including both `index.html` and `about.html`. An earlier run of `index.html` showed two warnings about redundant `list` roles, and I removed them.

## What Went Wrong

1. **The scope kept changing after I called it final.** Between the first draft and the final version, the image rule changed twice (first "my own photos only," then freely licensed images allowed, then the diagram as the only image), and I added the checkbox exception. Each change was small, but every one changed the hours, and the hour range moved from 21 to 26 up to 23 to 30 and back to 22 to 28. The numbers appeared in the scope, the plan, the Gantt chart, and the budget, so each change meant updating several places and rechecking the totals.
2. **My first schedule used the wrong due date.** I built a two-week plan before I confirmed the deadline, and the real due date was 12/09. I had to rebuild the schedule, shorten the buffer, and re-plan the peer review window. A question that took a minute to ask cost me a rewrite.
3. **I learned some requirements late.** The full rubric, the submission checklist, and the required directory structure arrived after my first drafts. They added work I had not planned for: submitting both the repository URL and the live site URL, a recommended backup upload, and a question about whether an extra folder was allowed.
4. **I added an accessibility attribute without testing it.** I put `role="list"` on the checklist and steps to help some screen readers, and the validator flagged it as unnecessary. The effect was small, but it was a change I made without checking, and I had to go back and fix it.
5. **I planned work I later cancelled.** I added an image-licensing risk (R9) and two image tasks to the plan, then removed them when I decided to keep the diagram as the only image. That time was spent on documents, not on the site.
6. **I did not track my actual hours.** The plan estimated about 25.5 hours of work (inside the 22 to 28 hour range in the scope), and I did not log time task by task. That means I am using the plan's figure as my best estimate of the total, and I cannot say which task ran over or under. I also built the estimates from the details of this project and never compared them to how long Projects 01 and 02 actually took, so they were inside-view guesses.
7. **I did not follow my own commit plan.** The plan's answer to the risk of lost work was to commit after every session. I waited until each file felt finished and then committed everything at once, so the risk I planned for was still there, and I lost the chance to show a real timeline in the repository.

## What I Would Do Differently

1. **Collect every requirement before drafting the schedule.** Before writing any plan, I will get the due date, the full rubric, the checklist, and the required file structure, and write them in a short requirements list. This would have prevented the schedule rewrite and the late surprises.
2. **Settle the big decisions in the first scope draft.** I will ask early what the reader needs to see and decide the image policy, interactivity, and design direction before sending the scope to a reviewer, so that fewer decisions reopen later.
3. **Keep one place for each number.** I will keep hours and dates in one table in `plan.md`, refer to it from other documents, and recheck the totals after every change. This cuts the cost of a small change.
4. **Run the validator after the first HTML draft, and again after each edit.** I will validate early, and test any accessibility feature in a browser before adding it.
5. **Record actual hours and use a reference class for estimates.** I will log the real time for each task, because without it I cannot learn from my estimates. Following the outside view in *Range* (Chapter 5), I will then use those numbers, along with Projects 01 and 02, to estimate the next project instead of relying on a feeling about the tasks.
6. **Write a change request for every scope change, however small.** A one-paragraph request would have shown me the cumulative effect of the image, checkbox, and palette changes before the hours drifted.
7. **Keep the running log, and commit as I go.** I kept short notes after I worked on each document (per document, not per session as the plan said), and they made this retrospective easier to write. But I did not commit anything until I was fully satisfied with a file, so all of the files were committed within minutes of each other. The plan told me to commit at the end of every work session (risk R8), and I did not follow it. As a result, the repository history shows one burst of activity instead of how the project progressed day by day, and I had no saved earlier versions to go back to if I had made a mistake. Next time I will commit at the end of each session even when the work is not final, with a plain message like "Draft stylesheet." Notes show my thinking, and commits show my progress, and a good project record needs both.

## Unexpected Risks and Changes to My Process

- **Risks I did not list:** late-arriving requirements and changing the project's own rules (images, checkboxes) were not in my original risk analysis. My risk list was about the schedule, content accuracy, and publishing, so a "requirements arrive late or change" risk would have been a better addition.
- **A risk that shrank:** peer review timing (R1) was rated 12 at first, and I lowered it to 8 once the feedback arrived. Rechecking the scores at milestones, as the plan said, worked.
- **How the process should change:** treat the scope as a living document with a change log from the start, and plan time for that upkeep instead of assuming it will stay still.

## Did the Project Meet the Scope?

| Desired result | Status |
|---|---|
| Public repository with all required files in the right places | Done. The repository is public, and every file is where the scope says. |
| `scope.md`, `plan.md`, and `retrospective.md` complete | Done |
| Both pages pass the validator with 0 errors | Done. Both `index.html` and `about.html` returned 0 errors. |
| Semantic structure, one `h1` per page, pages linked both ways | Done. I tested the links on the live site and they all work. |
| One stylesheet styling both pages | Done |
| Live GitHub Pages site loads and links work | Done. The site is live and every link works. |
| Content accurate, with the diagram and Common Mistakes section | Done. Parts facts were checked against general knowledge and my own building experience. |
| README links to the live site and `docs/` | Done |
| Submission delivered on time | In progress. I am submitting on 12/09/2026, the due date. |

## Closing Checklist

- [x] Final files committed and pushed to GitHub
- [x] Scope revised from peer feedback
- [x] Live site tested on both pages
- [x] Both pages validated with 0 errors
- [ ] Repository URL and live site URL submitted in Canvas, with the backup upload
- [x] Lessons recorded in this retrospective

## What I Learned

The most useful lesson is that planning pays off, but only if the plan can absorb change. The scope and risk analysis kept the project from drifting, and peer review made it better. Most of my lost time came from things I could have asked or decided at the start. What stands out most is that the building was the easy part, because I know the topic, and the hard part was managing change: requirements, rules, and numbers shifted, and keeping the documents consistent took real effort. I also saw the gap between a plan and what I actually did, since I wrote a commit-as-you-go habit into the plan and then committed everything in one burst. Next time I will put the plan's habits into practice from the first session, record my actual hours, and keep a visible change log.
