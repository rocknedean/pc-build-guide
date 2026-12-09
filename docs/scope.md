# Project Scope Statement

| | |
|---|---|
| **Project Name:** | First PC Build Guide: A Two-Page Website and Project Package |
| **Completed by:** | Rockne Dean |
| **Projected start:** | 11/30/2026 |
| **Projected duration:** | 10 days (about 22 to 28 hours of work), ending 12/09/2026 |

*Version note: This is the revised version, saved in the repository as `docs/scope.md`. The original draft was submitted for Assignment 03 on 11/29/2026. This version responds to peer feedback from Aisha Faiza (Assignment 04); see "Peer Review Feedback and Response" at the end of this document. It also reflects my decisions to use native checkboxes in the compatibility checklist and to keep the parts diagram as the only image on the site.*

## Project Purpose

This project exists to demonstrate that I can plan, document, build, and reflect on a complete digital project as the unofficial project manager, using the tools from *Project Management for the Unofficial Project Manager* (PMUPM) and the generalist mindset from *Range*. The subject is a beginner-friendly guide to planning and assembling a first desktop PC, a topic I know from personal experience, so the effort goes into planning and documentation instead of research. The finished GitHub repository will serve as a professional portfolio piece showing project management, documentation, and web development skills, which supports my career goal of combining technical skills with planning and coordination.

## Project Description

I will deliver a single, public GitHub repository named `pc-build-guide` that contains a two-page website, three planning documents, and a project homepage. The site will be hand-coded in a plain text editor using semantic HTML5 and one external CSS stylesheet, and it will be published with GitHub Pages.

- **What:** The repository will contain these files:
  - `README.md` (root): the project homepage. It explains the project's purpose and links to the live website and the `docs/` folder.
  - `index.html` (root): the homepage, a beginner's guide to building a first PC. It will cover choosing parts (CPU, motherboard, memory, storage, graphics card, power supply, case), checking compatibility, a general assembly overview, and a highlighted "Common Mistakes" section. It will include one simple diagram of a PC's main parts, built as an inline SVG, which is the only image on the site. I will check its labels against manufacturer manuals or reputable guides. It will link to `about.html`.
  - `about.html` (root): the second page, covering who I am, my experience building computers, and why I wrote the guide. It will link back to `index.html` and will include a short "Image credits" note about the diagram.
  - `style.css` (root): a single external stylesheet that styles both pages consistently, building on the semantic structure and typography from Project 02 and using a new readability-focused palette chosen for first-time builders.
  - `docs/scope.md`: this Project Scope Statement, revised after peer feedback from Assignment 04.
  - `docs/plan.md`: a project plan based on PMUPM Chapter 4. It will include a risk analysis using the TAME framework (for each risk, choose to Transfer, Accept, Mitigate, or Eliminate it) and a Work Breakdown Structure (WBS), which is the project's work broken into small tasks, each with a duration and a target date.
  - `docs/retrospective.md`: a reflection answering the three key questions (what went well, what went wrong, what I would do differently), based on PMUPM Chapter 7.
- **How:**
  1. Write this scope statement, submit it for peer review, and revise it from the feedback (done with Aisha Faiza's review, with a final proofread on 12/06 to 12/07).
  2. Write `plan.md` with the TAME risk analysis and WBS before building the site.
  3. Draft the written content for both pages and sketch the parts diagram, then write the HTML (including the diagram) so each element is chosen for its meaning (headings for headings, lists for lists, `nav` for navigation).
  4. Write `style.css` and apply it to both pages.
  5. Validate both pages with the W3C Markup Validator, fix errors, and check the links.
  6. Publish through GitHub Pages and confirm the live site and all links work.
  7. Write `README.md`.
  8. Write `retrospective.md` last, after the work is complete, so it reflects what actually happened.
- **When:** Work will run for 10 days, from 11/30/2026 to 12/09/2026, at about 2.2 to 2.8 hours per day (22 to 28 hours total, including a small buffer). The final repository URL and live site URL will be submitted by 12/09/2026. The planned schedule is:

  | Dates | Focus | Estimated hours |
  |---|---|---|
  | 11/29 to 12/1 | Submit this scope statement on 11/29; create the `pc-build-guide` repository | 2 to 3 |
  | 12/2 to 12/3 | Write `plan.md` (TAME risk analysis and WBS); draft the written content for both pages | 5 to 6 |
  | 12/4 to 12/5 | Write `index.html` (including the parts diagram) and `about.html`; start `style.css` | 6 to 7 |
  | 12/6 to 12/7 | Finalize `docs/scope.md` from the peer feedback; finish `style.css`; validate both pages and fix errors | 5 to 6 |
  | 12/8 | Publish with GitHub Pages; test every link; write `README.md` and `retrospective.md` | 3 to 4 |
  | 12/9 | Final check against the Desired Results and the Project 03 submission checklist; submit the repository and live site URLs; upload the backup copy | 1 to 1.5 |

## Desired Results

Listed in priority order, each one specific and measurable:

1. The repository is public and contains every required file in the correct location: `README.md`, `index.html`, `about.html`, and `style.css` in the root, and `scope.md`, `plan.md`, and `retrospective.md` in `docs/`.
2. All three documents in `docs/` are complete and specific. `scope.md` has every PMUPM Chapter 3 section filled in. `plan.md` includes a TAME analysis covering at least five risks, each with a chosen response (Transfer, Accept, Mitigate, or Eliminate), and a WBS with every task given an estimated duration and a target date. `retrospective.md` answers all three key questions with at least two concrete examples each.
3. `index.html` and `about.html` each pass the W3C Markup Validator with **0 errors**.
4. Both pages use semantic structure correctly (`header`, `nav`, `main`, `section`, `footer`, with one `h1` per page and a logical heading order), and both link to each other.
5. Both pages are styled by the single `style.css`, with no inline styles and no `<style>` blocks, and they share the same palette, fonts, and layout.
6. The site shows clear progress from Project 02: two linked pages that share one stylesheet, a navigation menu on both pages, at least three content sections on the homepage, and CSS rules for the new elements (navigation, the assembly step list, the compatibility checklist, the diagram, and the highlighted Common Mistakes section).
7. The live GitHub Pages site loads successfully, and every internal link, external link, and README link works when tested.
8. `index.html` contains accurate, proofread content covering all seven part categories listed in the Project Description, a compatibility checklist of native checkboxes, an assembly overview of at least six steps, and a visually highlighted "Common Mistakes" section listing at least five mistakes with how to avoid each, all written in my own words. It also includes one simple original diagram (inline SVG) that labels at least five main parts, with a text description for screen readers.
9. The parts diagram is the only image on the site. It is an original inline SVG (no image files and no third-party images) with a text description for screen readers, and the Image credits note on the about page and in the README states that it was made for this project and is not taken from another source.
10. `README.md` explains the project's purpose in a short paragraph, links to the live website and the `docs/` folder, lists the repository contents, and is formatted clearly enough for a stranger to understand the project in under one minute.
11. The submission is delivered by the due date as the public GitHub repository URL plus the live GitHub Pages URL (no ZIP file), and the optional backup (all code pasted and all files uploaded) is also done in Canvas.

## Exclusions

The following are out of scope for this project:

- **JavaScript or interactivity:** The pages are static, with one exception: the compatibility checklist uses native HTML checkboxes. They use no JavaScript and do not save or submit anything, so ticks reset when the page reloads. There will be no compatibility checker, parts calculator, or forms.
- **More than two pages or complex navigation:** Only `index.html` and `about.html` will be built.
- **Live pricing, affiliate links, or product reviews:** Parts prices change constantly and would add upkeep. The guide will cover how to choose parts, not which specific products to buy.
- **Images and media:** The parts diagram is the only image on the site. I will not add photographs, stock images, or other pictures, so the repository has no `images/` folder and no third-party licenses or credits to manage. There will be no audio or video.
- **Advanced topics:** Overclocking, custom water cooling, server builds, and laptop upgrades are not covered.
- **Responsive design for every device and cross-browser testing:** I will use a flexible layout and confirm both pages work in one modern desktop browser and in a narrow window, but I will not test other browsers or physical devices.
- **Formal accessibility audits and SEO:** I will use semantic elements and meaningful link text, but I will not run formal accessibility testing or search engine optimization.
- **Frameworks, templates, and build tools:** No Bootstrap, static site generators, or other tools. All code is written by hand.
- **Private information:** The site will not include my address, phone number, or other sensitive personal details.

## Communication Needs

- **Cheri Whalen, M.S. (Instructor):** Receives the final GitHub repository URL and live site URL through the course submission system. I will ask questions about requirements through the course's usual channel (email or discussion board) as soon as I have them, not at the deadline.
- **Aisha Faiza (peer reviewer, Assignment 04):** Received this scope statement for feedback on clarity, specificity, and realism. I have recorded which suggestions I accepted and why in the "Peer Review Feedback and Response" section of this revised document.
- **Myself (project manager):** I will check progress against the WBS at the end of each work session and record any schedule changes in `plan.md`, so the retrospective can use accurate notes instead of memory.

## Acceptance Criteria

- **Cheri Whalen, M.S. (Instructor):** Accepts the project when the repository matches the Project 03 requirements and the grading rubric (project management documentation, technical implementation, and professional presentation of the repository).
- **Aisha Faiza (peer reviewer):** Her feedback is considered addressed when I have reviewed each comment and either revised the scope or noted why I kept the original wording. This is done in the response section below.
- **Me (project manager):** I sign off after checking each Desired Result against the finished repository, running both pages through the validator, and clicking every link on the live site.

## Constraints

In priority order:

1. **Schedule:** The assignment due date of 12/09/2026 is fixed. The plan must fit within about 2.2 to 2.8 hours per day (22 to 28 hours total). The scope is finalized by 12/6 to 12/7, leaving 12/8 and 12/9 for publishing, documentation, and submission. If any task slips, I will cut design refinements before cutting any required deliverable. If the parts diagram needs more work than planned, I will fall back to a simple labeled parts table instead.
2. **Scope:** The repository must include all required files and no more than the exclusions allow. New ideas are logged for the retrospective instead of being added to the project.
3. **Quality:** The HTML must be valid and semantic, the code consistently indented with two spaces, and the documents specific, accurate, and proofread.
4. **Resources:** I am the only team member. I will use a text editor, a web browser, Git and GitHub Desktop, GitHub Pages, and the W3C Markup Validator.
5. **Budget:** $0. All tools are free.
6. **Knowledge:** I will limit myself to HTML and CSS techniques covered in the course, so that the code reflects what I can explain and maintain.

## Approvals

| Key Stakeholder | Interview Date | Approval |
|---|---|---|
| Cheri Whalen, M.S., Instructor | 11/22/2026 | Pending submission |
| Aisha Faiza, peer reviewer | 12/06/2026 | Feedback received and addressed (see below) |
| Rockne Dean, project manager | 11/25/2026 | R.D., 11/29/2026 |

## Peer Review Feedback and Response

Peer reviewer: **Aisha Faiza** (Assignment 04). Each comment is listed with my decision and the reason, so the changes in this version can be traced to the feedback.

| Reviewer comment | Decision | Response and reason |
|---|---|---|
| The project is practical and useful, and the scope is detailed and well organized. The day-by-day tasks and clear goals show careful planning. | Noted; no change | This confirms that the dated schedule and measurable results are working, so I kept that structure. I updated the hours and a few dates to account for the accepted changes below. |
| Include a few pictures or simple diagrams of computer parts to help beginners understand them. | **Accepted in part** | I added one simple diagram of a PC's main parts, built as an inline SVG, to the homepage. I decided not to add photographs. The diagram meets the need for a visual that helps beginners, and photos would add image files, license checks, and credits that do not fit comfortably in 10 days. The diagram is therefore the only image on the site. |
| Highlight common mistakes so readers know what to avoid. | **Accepted and strengthened** | The first version only listed a short set of mistakes. It is now a visually highlighted "Common Mistakes" section with at least five mistakes and how to avoid each, and a matching CSS rule. This is a measurable Desired Result (items 6 and 8). |

### Effect of the accepted changes on the constraints

| Constraint | Estimated impact |
|---|---|
| **Time** | **+1.0 hour** to build and label the diagram. Together with the backup upload added from the submission checklist, the total moves from 21 to 26 hours to **22 to 28 hours**, and the schedule table above reflects it. |
| **Scope** | **Small expansion** inside the existing `index.html`. There are no new pages, files, or folders. |
| **Quality** | The diagram needs accurate labels (checked against manufacturer manuals or reputable guides), a text description for screen readers, and CSS so it scales on narrow screens. Both pages must still pass the validator with 0 errors. |
| **Resources** | **None.** I use the same editor and browser. |
| **Budget** | **$0.** |
| **Risk** | **Low.** The main risks are the diagram taking longer than planned or containing an inaccurate label. I will keep it to simple labeled shapes, check each label, and fall back to a labeled parts table if I am behind at the 12/5 milestone. |

## Other Changes After Peer Review

| Change | Reason | Effect on constraints |
|---|---|---|
| The compatibility checklist uses native HTML checkboxes instead of a visual-only list. | The drawn boxes looked clickable but did nothing, which is a usability problem. Real checkboxes work with a mouse, touch, and keyboard, and let a beginner tick items off while shopping. | **Time:** about 15 minutes, absorbed in the `index.html` and `style.css` estimates. **Scope:** a small, deliberate exception to the "no interactivity" exclusion, limited to checkboxes with no JavaScript, saved state, or form. **Quality:** improves accessibility. **Budget and resources:** none. **Risk:** low. |
