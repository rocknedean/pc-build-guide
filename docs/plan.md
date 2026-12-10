# Project Plan: First PC Build Guide

| | |
|---|---|
| **Project Name:** | First PC Build Guide: A Two-Page Website and Project Package |
| **Project manager:** | Rockne Dean |
| **Date prepared:** | 11/29/2026 |
| **Project dates:** | 11/30/2026 to 12/09/2026 (10 days, about 22 to 28 hours) |
| **Related documents:** | [scope.md](scope.md), [retrospective.md](retrospective.md) |

## Purpose of This Plan

The scope statement (`scope.md`) is the compass for this project: it says what I am building and where the borders are. This plan is the road map: it says what could go wrong and how I will handle it, and it breaks the work into small, scheduled pieces. It follows the Plan process group from Chapter 4 of *Project Management for the Unofficial Project Manager* (PMUPM) in the order the chapter gives: a risk management strategy (Part 1), a project schedule (Part 2), and a communication plan (Part 3).

This plan applies the Chapter 4 mindset that planning should give me a clear road map for smart decision making. When something slips or a new idea comes up, I will check this plan and the scope before deciding what to do.

---

## Part 1: Risk Management Strategy

### Step 1: Identify the Risks

I listed everything that could go wrong with this project, based on the scope, the 10-day schedule, and my own experience on Projects 01 and 02.

| ID | Risk |
|---|---|
| R1 | **Peer review timing.** Peer review is on 12/06, which leaves only 12/06 and 12/07 to revise the scope and finish the CSS. Feedback could also be late, vague, or not assigned. *Update: Aisha Faiza's feedback has arrived.* |
| R2 | **Time overrun.** The project needs 22 to 28 hours in 10 days, and a busy day could push work into the final days. |
| R3 | **Inaccurate PC-building content.** A wrong compatibility rule or assembly step would hurt the guide's credibility. |
| R4 | **Scope creep.** I might be tempted to add extra pages, images, interactive tools, or product reviews that the scope excludes. |
| R5 | **Retrospective written from memory.** If I write it at the last minute without notes, it will be generic instead of a real self-assessment. |
| R6 | **GitHub setup or publishing problems.** The repository name, GitHub Pages settings, or file paths could break the live site or the README links. |
| R7 | **Late HTML validation errors.** I might find many validator errors only after the pages are finished. |
| R8 | **Lost or overwritten work.** A mistake in Git or GitHub Desktop could lose a file or a version. |

### Step 2: Assess the Risks

The Chapter 4 formula is **Impact × Probability = Actual Risk**.
- **Impact:** 5 = worst case, 4 = relatively important, 2 = minimal.
- **Probability:** 5 = high likelihood, 3 = 50/50, 2 = it could happen, 1 = slight possibility under unusual conditions.
- **Levels:** 0 to 5 is low, 6 to 10 is medium, and **12 or higher is high**, which requires a formal strategy.

### Risk Matrix

| ID | Risk (short) | Impact | Probability | Score | Level |
|---|---|---|---|---|---|
| R2 | Time overrun | 5 | 3 | **15** | High |
| R1 | Peer review timing (feedback now received) | 4 | 2 | 8 | Medium |
| R3 | Inaccurate content | 4 | 3 | **12** | High |
| R4 | Scope creep | 4 | 3 | **12** | High |
| R5 | Retrospective from memory | 4 | 3 | **12** | High |
| R6 | GitHub setup or publishing problems | 5 | 2 | 10 | Medium |
| R7 | Late validation errors | 4 | 2 | 8 | Medium |
| R8 | Lost or overwritten work | 5 | 1 | 5 | Low |

Four risks score 12 or higher (R2, R3, R4, and R5), so each of those gets a TAME strategy below. R1 originally scored 12, but its probability dropped when Aisha Faiza's peer feedback arrived, so I rescored it to 8. I am keeping its mitigation plan because the revised scope still has to be finalized. The medium and low risks still get a short plan, because they are cheap to manage. Chapter 4 advises keeping an eye on the low and medium risks so they stay below 12 and do not grow into problems, so I will recheck their scores at each milestone.

### Step 3: TAME the Risks

TAME means choosing how to respond to each risk: **T**ransfer it to a third party, **A**ccept it and deal with it if it happens, **M**itigate it by reducing its probability or impact, or **E**liminate it. I can combine options.

Transferring risk is not realistic here, since I am the only team member and have no budget for outside help. I explain that choice in the plan where it applies.

| ID | Risk | TAME response | Reasoning |
|---|---|---|---|
| R2 | Time overrun | **Mitigate + Eliminate** | I cannot eliminate the deadline, but I can reduce the risk by working in work blocks of about 2 to 3 hours each day and keeping a buffer in the schedule. I can eliminate part of the workload by cutting optional polish (design refinements) first. Required deliverables are never cut. |
| R1 | Peer review timing | **Mitigate** | I submitted the scope early, and Aisha Faiza's feedback has now arrived, so the remaining task is to finalize the revision. I will have most of `style.css` done before 12/06, so only validation fixes remain for 12/07. If I need more input, I will ask Aisha Faiza or the instructor a specific question. |
| R3 | Inaccurate content | **Mitigate + Eliminate** | I will limit the guide to topics I know firsthand and check the compatibility rules, assembly steps, and diagram labels against manufacturer manuals or reputable build guides. I eliminate the biggest source of error by not naming specific products or prices (an exclusion in the scope). |
| R4 | Scope creep | **Eliminate** | The scope's Exclusions section already rules out extra pages, JavaScript, product reviews, and any image other than the parts diagram. The one visual addition from Aisha Faiza's peer feedback is the parts diagram, and I decided not to add photos. Any other new idea goes into a "later" list, or into a written change request (the Chapter 6 process) if it would affect time, scope, quality, resources, budget, or risk. |
| R5 | Retrospective from memory | **Mitigate** | I will keep a short running log after each work session (what went well, what went wrong, what I would change) and use it to write `retrospective.md` on 12/08. |
| R6 | GitHub setup or publishing problems | **Mitigate** | I will create the `pc-build-guide` repository by 12/01 and publish a placeholder page through GitHub Pages right away, so any setup problem appears early instead of on 12/08. I already published a site in Project 02, so I know the process. |
| R7 | Late validation errors | **Mitigate** | I will run both pages through the W3C Markup Validator on 12/05, right after the HTML and base CSS are written, and not wait until the end. |
| R8 | Lost or overwritten work | **Accept + Mitigate** | The impact is large but the chance is very low. I accept the risk and mitigate it by committing at the end of every work session, so any single mistake costs at most one session's work. |

### Risk Management Plan

This is the working version of the risk plan, with the actions that now go into the schedule in Part 2. Because I am the only team member, I own every action.

| Risk | Score | Strategy | Action items | Owner | When |
|---|---|---|---|---|---|
| R2 Time overrun | 15 | Mitigate + Eliminate | Block 2 to 3 hours daily; check progress against the WBS at the end of each session; cut optional polish first | R. Dean | Daily, 11/30 to 12/09 |
| R1 Peer review timing | 8 | Mitigate | Feedback received from Aisha Faiza and addressed in `docs/scope.md`; finalize the revision by 12/07; finish most CSS before 12/06 | R. Dean | 11/29 to 12/07 |
| R3 Inaccurate content | 12 | Mitigate + Eliminate | Verify claims against manuals or reputable guides; avoid specific products and prices; proofread on 12/07 | R. Dean | 12/03, 12/07 |
| R4 Scope creep | 12 | Eliminate | Review Exclusions before each work session; log new ideas; use a change request if needed | R. Dean | Throughout |
| R5 Retrospective from memory | 12 | Mitigate | Add a 5-minute log entry after every session; write the retrospective from the log | R. Dean | Daily; 12/08 |
| R6 GitHub problems | 10 | Mitigate | Create repo and publish placeholder early | R. Dean | 11/30 to 12/01 |
| R7 Late validation errors | 8 | Mitigate | Validate both pages on 12/05 | R. Dean | 12/05 |
| R8 Lost work | 5 | Accept + Mitigate | Commit after every session | R. Dean | Daily |

---

## Part 2: Project Schedule

Chapter 4 gives six steps for building a schedule: (1) develop the Work Breakdown Structure (WBS), (2) sequence activities, (3) identify the project team, (4) estimate the duration of each task, (5) identify the critical path, and (6) create a project budget. I also use two of the chapter's tools, milestones and a Gantt chart. Because the due date is fixed at 12/09, I scheduled by working backward from that date.

### Step 1: Work Breakdown Structure (WBS)

The WBS lists the **deliverables** (the "what"), the **components** that make up each deliverable, and the **activities** (the "how") needed to complete each component. I brainstormed the activities with the chapter's Linear Lists tool and numbered them to show the hierarchy.

| Deliverable | Component | Activities (IDs from the schedule table) |
|---|---|---|
| **1. Project Management Documentation** | 1.1 `scope.md` | 1.1.1 submit draft; 1.1.2 peer review; 1.1.3 revise |
| | 1.2 `plan.md` | 1.2.1 identify and score risks; 1.2.2 TAME and risk plan; 1.2.3 WBS and schedule; 1.2.4 proofread and commit |
| | 1.3 `retrospective.md` | 1.3.1 running log; 1.3.2 write the retrospective |
| **2. Website** | 2.1 Content | 2.1.1 outline; 2.1.2 homepage text; 2.1.3 about page text |
| | 2.2 HTML pages | 2.2.1 `index.html`; 2.2.2 `about.html`; 2.2.3 parts diagram (inline SVG) |
| | 2.3 `style.css` | 2.3.1 base styles; 2.3.2 navigation and lists; 2.3.3 finish and responsive check |
| | 2.4 Quality checks | 2.4.1 validate; 2.4.2 fix and proofread |
| **3. Repository and Publishing** | 3.1 to 3.5 | 3.1 create repo; 3.2 enable Pages and publish a placeholder; 3.3 confirm live site; 3.4 `README.md` (including the diagram note); 3.5 link test |
| **4. Final Check and Submission** | 4.1 to 4.3 | 4.1 check Desired Results and the submission checklist; 4.2 submit the repository and live site URLs; 4.3 upload the backup copy |
| **5. Reserve** | 5.1 to 5.2 | Buffer time held back for risk R2 |

### Step 2: Sequence the Activities (Dependencies)

A dependency is a relationship where one activity relies on another's start or finish. Chapter 4 names three kinds, and says unofficial project managers use **Finish-to-Start** most often. Nearly every dependency here is Finish-to-Start, and I mark the two exceptions:
- **Finish-to-Start:** the second activity cannot start until the first finishes. For example, I cannot write `index.html` (2.2.1) until the homepage text is drafted (2.1.2), and I cannot validate (2.4.1) until the CSS is written (2.3.2).
- **Start-to-Start:** the running log (1.3.1) starts when the first work session starts and continues alongside all other work.
- **Finish-to-Finish:** the running log cannot finish until the final check (4.1) finishes, because the last entry records how that check went.

### Steps 3 and 4: Work, Duration, and Target Dates

Chapter 4 stresses that **work is not the same as duration**. Work is the time the task takes (hours); duration is how many calendar days it takes to get that work done around real life. Work drives the budget, and duration drives the schedule. Tasks under a day are rounded up to one day, as the chapter recommends. I also kept task durations short on purpose, because the chapter warns that padding durations invites procrastination (Parkinson's Law).

Total work is 25.5 hours (inside the 22 to 28 hour range in the scope). "Depends on" is Finish-to-Start unless a type is shown.

| ID | Activity | Work (hours) | Duration (days) | Target date | Depends on |
|---|---|---|---|---|---|
| 1.1.1 | Submit scope statement draft | 0.5 | 1 | 11/29 | None |
| 3.1 | Create `pc-build-guide` repository and `docs/` folder | 0.5 | 1 | 11/30 | None |
| 3.2 | Enable GitHub Pages; publish a placeholder page | 0.5 | 1 | 11/30 | 3.1 |
| 1.2.1 | Identify and score risks | 1.0 | 1 | 12/01 | 1.1.1 |
| 1.2.2 | Choose TAME responses; write the risk management plan | 1.0 | 1 | 12/02 | 1.2.1 |
| 1.2.3 | Build the WBS, schedule, and communication plan | 1.0 | 1 | 12/02 | 1.2.2 |
| 2.1.1 | Outline the homepage sections and the about page | 0.5 | 1 | 12/02 | None |
| 1.2.4 | Proofread `plan.md`; commit it to `docs/` | 0.5 | 1 | 12/03 | 1.2.3, 3.1 |
| 2.1.2 | Draft the homepage text (parts, compatibility checklist, assembly steps, common mistakes) and verify facts | 2.0 | 1 | 12/03 | 2.1.1 |
| 2.1.3 | Draft the about page text | 0.75 | 1 | 12/03 | 2.1.1 |
| 2.2.1 | Write `index.html` (semantic structure, navigation, link to `about.html`) | 1.5 | 1 | 12/04 | 2.1.2 |
| 2.2.2 | Write `about.html` (link back to `index.html`) | 1.0 | 1 | 12/04 | 2.1.3 |
| 2.2.3 | Build the simple parts diagram as an inline SVG and add it to `index.html` with a text description (added from peer feedback) | 1.0 | 1 | 12/04 | 2.2.1 |
| 2.3.1 | Write base `style.css` (apply the new readability-focused palette; typography and layout) | 1.5 | 1 | 12/05 | 2.2.1, 2.2.2, 2.2.3 |
| 2.3.2 | Style the navigation, assembly step list, and compatibility checklist | 1.0 | 1 | 12/05 | 2.3.1 |
| 2.4.1 | Validate both pages with the W3C Markup Validator | 0.5 | 1 | 12/05 | 2.3.2 |
| 1.1.2 | **Peer review of the scope: read Aisha Faiza's feedback and decide on each comment** | 1.0 | 1 | 12/06 | 1.1.1 |
| 1.1.3 | Revise the scope from the feedback; finalize and save as `docs/scope.md` (a first revision is drafted) | 1.0 | 2 | 12/06 to 12/07 | 1.1.2 |
| 2.3.3 | Finish `style.css`; test at wide and narrow window sizes | 1.0 | 1 | 12/07 | 2.3.2 |
| 2.4.2 | Fix validation errors; proofread both pages and recheck facts | 1.0 | 1 | 12/07 | 2.4.1 |
| 5.1 | Buffer for slippage | 1.0 | 1 | 12/07 | None |
| 3.3 | Confirm the live GitHub Pages site shows the final pages | 0.5 | 1 | 12/08 | 2.4.2, 3.2 |
| 3.4 | Write `README.md` (purpose, link to live site, link to `docs/`, diagram note) | 1.0 | 1 | 12/08 | 3.3 |
| 3.5 | Click-test every link: both pages, README, and `docs/` files | 0.5 | 1 | 12/08 | 3.4 |
| 1.3.2 | Write `retrospective.md` from the running log | 1.5 | 1 | 12/08 | 1.3.1, 3.5, 1.1.3 |
| 4.1 | Check every Desired Result in the scope and every item on the Project 03 submission checklist against the finished repository and live site | 0.5 | 1 | 12/09 | 1.3.2 |
| 4.2 | Submit the repository URL and the live site URL in Canvas | 0.25 | 1 | 12/09 | 4.1 |
| 4.3 | Backup: upload all project files and paste all code into Canvas (optional but recommended) | 0.5 | 1 | 12/09 | 4.2 |
| 5.2 | Final buffer | 0.25 | 1 | 12/09 | None |
| 1.3.1 | Short running-log entry after each work session (about 5 minutes each) | 0.75 | 9 | 11/30 to 12/08 | Start-to-Start with 1.1.1 and 3.1; Finish-to-Finish with 4.1 |
| | **Total** | **25.5** | | | |

Items 5.1 and 5.2 are held-back time for risk R2, not deliverables.

### Estimating with PERT

Chapter 4 suggests using the PERT formula for uncertain tasks: **Expected Time = (Optimistic + 4 × Most Likely + Pessimistic) / 6**. The schedule above uses my most likely estimates. I ran PERT on the seven tasks I am least sure about:

| Activity | Optimistic | Most likely | Pessimistic | Expected (PERT) |
|---|---|---|---|---|
| 2.1.2 Homepage text | 1.5 | 2.0 | 3.5 | 2.17 |
| 2.2.1 `index.html` | 1.0 | 1.5 | 3.0 | 1.67 |
| 2.2.3 Parts diagram | 0.5 | 1.0 | 2.0 | 1.08 |
| 2.3.1 Base `style.css` | 1.0 | 1.5 | 3.0 | 1.67 |
| 2.4.2 Fix validation errors | 0.5 | 1.0 | 2.5 | 1.17 |
| 1.1.3 Revise the scope | 0.5 | 1.0 | 3.0 | 1.25 |
| 1.3.2 Retrospective | 1.0 | 1.5 | 2.5 | 1.58 |

Across these seven tasks, the expected total is about 1.1 hours more than my most likely total. That fits inside the 1.25 hours of scheduled buffer (5.1 and 5.2), which is why the buffer is that size.

### Milestones

Chapter 4 describes a milestone as a decision point, like a road sign telling you whether to continue, stop, back up, or change direction. Each of mine has a decision attached.

| Milestone | Date | Decision to make at this point |
|---|---|---|
| M1: Scope statement submitted | 11/29 | Is the scope clear enough to start? If not, clarify before building. |
| M2: Repository created and placeholder site live | 11/30 | Does GitHub Pages work? If not, fix it now (risk R6). |
| M3: `plan.md` complete | 12/03 | Is the schedule realistic? Adjust durations before building the site. |
| M4: Both pages written, styled, and validated | 12/05 | Am I more than 1 hour behind? If so, cut optional polish (risk R2). |
| M5: Peer review (scheduled date) | 12/06 | Feedback from Aisha Faiza is recorded in the scope. Is the revision final? |
| M6: Scope revised and saved as `docs/scope.md` | 12/07 | Is the site ready to be confirmed live? |
| M7: Live site, README, and retrospective complete | 12/08 | Is everything ready for the final check? |
| M8: Final check done; repository and live site URLs submitted; backup uploaded | 12/09 | Does every Desired Result and every checklist item pass? |

### Gantt Chart

A Gantt chart is a bar chart showing when each task starts and ends. A filled cell (■) means work is scheduled that day, and ★ marks tasks on the critical path. The bottom row shows planned work hours per day, excluding the small running-log entries. The early days are light on purpose, which leaves room to move work earlier if something slips.

| Activity | 11/29 | 11/30 | 12/1 | 12/2 | 12/3 | 12/4 | 12/5 | 12/6 | 12/7 | 12/8 | 12/9 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Submit scope (1.1.1) | ■ | | | | | | | | | | |
| Repo and placeholder site (3.1 to 3.2) | | ■ | | | | | | | | | |
| `plan.md` (1.2.1 to 1.2.4) | | | ■ | ■ | ■ | | | | | | |
| Outline and draft content (2.1.1 to 2.1.3) ★ | | | | ■ | ■ | | | | | | |
| Write HTML pages and diagram (2.2.1 to 2.2.3) ★ | | | | | | ■ | | | | | |
| `style.css` (2.3.1 to 2.3.3) ★ | | | | | | | ■ | | ■ | | |
| Validate and fix (2.4.1 to 2.4.2) ★ | | | | | | | ■ | | ■ | | |
| Peer review and scope revision (1.1.2 to 1.1.3) | | | | | | | | ■ | ■ | | |
| Confirm live site, README, link test (3.3 to 3.5) ★ | | | | | | | | | | ■ | |
| Retrospective (1.3.2) ★ | | | | | | | | | | ■ | |
| Final check, submit, and backup (4.1 to 4.3) ★ | | | | | | | | | | | ■ |
| Running log (1.3.1) | | ■ | ■ | ■ | ■ | ■ | ■ | ■ | ■ | ■ | |
| Buffer (5.1 to 5.2) | | | | | | | | | ■ | | ■ |
| **Planned work hours** | 0.5 | 1.0 | 1.0 | 2.5 | 3.25 | 3.5 | 3.0 | 1.5 | 3.5 | 3.5 | 1.5 |

### Step 5: Critical Path

The critical path is the longest sequence of dependent activities that must start and end as scheduled. If any activity on it is late, the whole project is late. For this project it is:

**Draft content (2.1.2) → write `index.html` and the parts diagram (2.2.1 and 2.2.3) → write `style.css` (2.3.1 and 2.3.2) → validate (2.4.1) → fix errors (2.4.2) → confirm the live site (3.3) → README (3.4) → link test (3.5) → retrospective (1.3.2) → final check, submission, and backup (4.1 to 4.3).**

Activities not on the critical path have **slack** (also called float), which means they can move without delaying the project. The repository setup (3.1 and 3.2), `plan.md` (1.2.x), and the early scope work have slack, which is why I scheduled them first and can shift them if the critical path needs the time.

The peer review on 12/06 is a **fixed external date**. The scope revision (1.1.3) depends on it, and so does the retrospective (1.3.2), so it is a second chain I have to protect even though it is not the longest.

Chapter 4 gives three tips for avoiding bottlenecks on the critical path, and this is how each applies to a one-person project:
- **Best people:** I do the critical-path tasks myself, at the times of day when I do my best work.
- **Cross-training:** I cannot train a backup, so I commit after each session and keep the running log, which lets me pick up after an interruption.
- **Micro team accountability sessions:** I hold a five-minute check-in with myself at the end of each session to compare progress to this schedule.

### Step 3: Project Team

I am the only team member, so I am the project manager and the person doing all the work. Two outside people affect the project:
- **Cheri Whalen, M.S. (Instructor):** key stakeholder who accepts the final repository.
- **Aisha Faiza (peer reviewer):** gave feedback on the scope, which is addressed in the revised `docs/scope.md`.

### Step 6: Project Budget

Chapter 4 splits a budget into **external expenses** (anything bought from outside) and **internal expenses** (the time of people on the project, calculated as work hours times an hourly cost), then adds 10 percent for miscellaneous expenses.

| Item | Amount |
|---|---|
| External expenses | **$0.** Every tool is free: a text editor, a web browser, Git and GitHub Desktop, GitHub Pages, and the W3C Markup Validator. |
| Internal expenses (my time) | **24.25 hours of planned work** (25.5 hours minus 1.25 hours of buffer). I am a student and am not paid, so there is no dollar cost, but I track the hours as the budget that matters for this project. |
| Contingency (10 percent) | **About 2.4 hours.** 1.25 hours is scheduled as buffer (5.1 and 5.2). The rest comes from the headroom between the 25.5-hour plan and the 28-hour upper limit in the scope, and I will use it by trimming optional polish, never by cutting a required deliverable. |
| **Total** | **$0 and about 27 hours,** inside the 22 to 28 hour range in the scope. |

---

## Part 3: Communication Plan

Chapter 4 ends the planning phase with a communication plan: who needs what information, when, by what method, and who is responsible. It builds on the Communication Needs in the scope statement. Because I own every item, the main value here is making sure nothing is forgotten.

| What | Audience | Method | When | Responsible |
|---|---|---|---|---|
| Scope statement draft; final repository URL, live site URL, and backup files | Cheri Whalen, M.S. (Instructor) | Course submission system | Scope on 11/29; final submission on 12/09 | R. Dean |
| Questions about requirements | Cheri Whalen, M.S. (Instructor) | Course email or discussion board | As soon as a question comes up, not at the deadline | R. Dean |
| Scope draft for peer review | Aisha Faiza (peer reviewer) | Sent the file directly; asked for feedback on clarity, specificity, and realism | Feedback received; scope review date 12/06 | R. Dean |
| Response to peer feedback | Aisha Faiza and instructor | Recorded accepted and declined suggestions, with reasons, in `docs/scope.md` | Drafted; finalize by 12/07 | R. Dean |
| Progress check against this schedule | Myself | Five-minute end-of-session check and a running-log entry | After every work session | R. Dean |
| Change that affects scope, time, quality, resources, budget, or risk | Instructor | Written change request (Chapter 6 form) | As needed, before any work on the change | R. Dean |

---

## Monitoring the Plan

- At the end of each work session I will compare what I finished to the schedule above, write a short note in my running log, and commit my work.
- If an activity runs over, I will use the buffer first, then cut optional polish. I will not cut any required file or Desired Result from the scope.
- If the schedule changes, I will update this plan and record the change in the retrospective.
