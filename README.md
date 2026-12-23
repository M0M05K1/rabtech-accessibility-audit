# RabTech Accessibility Audit and Project Foundation

This repository holds two things:

1. An **accessibility and architecture audit** of the JAMB homepage (https://jamb.gov.ng/).
2. A **monorepo-style project skeleton** for an accessible full-stack application, shaped by what the audit found.

**Status:** skeleton only. The audit is complete. The `client/`, `server/` and `tests/` folders are placeholders and contain no application code yet.

## Audit deliverables

| What | Where |
|---|---|
| Written report | [docs/audit-report.md](docs/audit-report.md) |
| Issue worksheet (CSV) | [docs/accessibility-audit.csv](docs/accessibility-audit.csv) |
| Issue worksheet (Excel copy) | [docs/accessibility-audit.xlsx](docs/accessibility-audit.xlsx) |
| Evidence screenshots | [screenshots/](screenshots/) |

## Repository structure

```
rabtech-accessibility-audit/
├── client/        Frontend: what the user sees and interacts with
├── server/        Backend: API, validation and data storage
├── docs/          Audit report, worksheet and project documentation
├── tests/         Automated tests for client and server
├── screenshots/   Audit evidence images
└── README.md      This file
```

## Architecture and boundaries

Each folder has one job, and the folders talk to each other only in the ways listed here.

- **`client/`** renders the interface and collects input. It never reads or writes data storage directly. It talks to the server only through HTTP requests that send and receive JSON.
- **`server/`** owns the data and the rules. It exposes a small JSON API, validates every request, and is the only part that touches storage.
- **`tests/`** checks behaviour from the outside (API responses, form behaviour, accessibility checks). It does not contain application code.
- **`docs/`** and **`screenshots/`** are documentation only. Nothing in `client/` or `server/` depends on them.

**Planned stack** (chosen to keep the first version small, and open to change):

| Layer | Choice |
|---|---|
| Client | HTML, CSS and vanilla JavaScript |
| Server | Node.js with Express |
| Storage | A JSON file at first, replaceable with a database later |

### Accessibility rules carried over from the audit

The issues found on the audited site become requirements for this project:

| Audit issue | Rule for this project |
|---|---|
| WEB-001: buttons without accessible names | Every icon-only button gets an `aria-label` |
| WEB-002: low contrast | Text must meet at least 4.5:1 contrast |
| WEB-003: skipped heading levels | Headings follow a strict order (h1, h2, h3, and so on) |
| WEB-004: tiny touch targets | Interactive targets are at least 24 by 24 CSS pixels |
| WEB-005: scripts blocked by Content Security Policy | Scripts and the Content Security Policy are planned together and tested for console errors |
| Keyboard pass | Visible focus outline on every control, a "Skip to main content" link, and no keyboard traps |

## Local setup

**Requirements**

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (LTS version). Check with `node -v`.

**Get the project**

```bash
git clone https://github.com/M0M05K1/rabtech-accessibility-audit.git
cd rabtech-accessibility-audit
```

**Run it**

There is nothing to install or run yet, because the skeleton has no dependencies. When the first slice below is built, setup will be:

```bash
# server (planned)
cd server
npm install
npm start

# client (planned): open client/index.html in a browser, or serve it with a static server
```

## First vertical feature slice: the Accessibility Issue Tracker

A vertical slice is one small feature built through every layer, from screen to storage and back. The first slice turns the audit worksheet into a working feature.

**User story:** as an auditor, I can add an accessibility issue through a form and see it in a list.

| Layer | What gets built |
|---|---|
| Client | An accessible form with labelled fields (page or component, WCAG reference, severity, description) and a list showing saved issues |
| Server | `POST /api/issues` validates and saves an issue. `GET /api/issues` returns all saved issues. |
| Storage | A `issues.json` file holding the saved issues |
| Tests | API tests for valid and invalid submissions, plus a keyboard-only check of the form |

**Done when:**

- An issue added in the form appears in the list after a page refresh.
- The form can be completed using only the keyboard.
- Every field has a visible label and every error message is readable by a screen reader.
- The browser console shows no errors.

## Author

M0M05K1: RabTech Academy Full Stack Web Development internship, Task 02.
