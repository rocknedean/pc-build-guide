# First PC Build Guide

A beginner-friendly guide to choosing parts and building your first desktop PC, built as a two-page website with a full set of project management documents. It is my final project for Computing Applications (CAPL), and it shows how I plan, document, build, and reflect on a small digital project.

## 🔗 Live Site

**[https://rocknedean.github.io/pc-build-guide/](https://rocknedean.github.io/pc-build-guide/)**

## 📚 Project Documentation

All planning documents are in the **[docs/ folder](docs/)**:

| Document | What it covers |
|---|---|
| [scope.md](docs/scope.md) | The Project Scope Statement: purpose, description, measurable results, exclusions, constraints, and the peer review feedback I received and how I responded |
| [plan.md](docs/plan.md) | The project plan: a TAME risk analysis, a Work Breakdown Structure with a day-by-day schedule, milestones, and a communication plan |
| [retrospective.md](docs/retrospective.md) | A reflection on the project: what went well, what went wrong, and what I would do differently |

## 📁 Repository Contents

```
pc-build-guide/
├── README.md        project homepage (this file)
├── index.html       the guide: parts, compatibility checklist, assembly steps, common mistakes
├── about.html       about the author and the project, plus image credits
├── style.css        the single stylesheet for both pages
└── docs/
    ├── scope.md
    ├── plan.md
    └── retrospective.md
```

## 🎨 Design Notes

- **Separation of concerns:** the HTML holds structure and content, and all styling lives in `style.css`.
- **Semantic HTML:** each page uses `header`, `nav`, `main`, `section`, `article`, `figure`, and `footer`, with one `h1` per page and a logical heading order.
- **Palette:** a calm, high-readability scheme for first-time builders, in the style of modern documentation sites: cool off-white background (`#F8FAFC`), soft slate gray for cards and borders (`#E2E8F0`), deep navy text (`#0F172A`), a cobalt blue accent for links and step numbers (`#2563EB`), and warm amber for Pro tip and Caution callouts (`#F59E0B`). I chose it to avoid a "gamer" look and favor clarity and trust.
- **Accessibility:** the pages include a skip link, visible keyboard focus, native checkboxes that work with a keyboard, and a text description for the parts diagram, which is the only image on the site.

## 🧭 Course Themes

- **Project management (PMUPM):** I wrote the scope statement first, used the TAME framework to plan for risks, broke the work into a schedule, revised the scope after peer review, and will close with a retrospective.
- **Range:** I chose "withered technology" on purpose (Chapter 9): plain HTML and CSS, free tools, and GitHub Pages, which are all well understood and let me focus on the project instead of the tools. Building computers is also my version of a deliberate amateur's side project (Chapter 12), a hobby that supports the skills I want in my career.

## 🛠️ Built With

- HTML5
- CSS3
- Git and GitHub Desktop
- GitHub Pages (hosting)

## 🖼️ Image Credits

The only image on this site is the parts diagram on the homepage. It is an inline SVG made for this project and is not taken from another source.

## 👤 Author

Rockne Dean, [GitHub Profile](https://github.com/rocknedean)
