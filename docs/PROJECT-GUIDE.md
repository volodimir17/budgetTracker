# Project Guide

This guide explains **how the repository is organised and where to find information**. It does not explain the code. Start here if you are new to the project (hi, brother!).

## What the project is

A free budget tracker for families and small businesses, with very fast expense entry, family groups with admins, subgroups (child, car, house), a child allowance feature, per-member permissions, money and expense requests between members, and friend debt tracking (IOUs). It must cost $0 to build, host and run, and must work on both Android and iPhone.

## Where to find what

| I want to know... | Read |
|---|---|
| What the app should do, and why | [URS.md](URS.md) (User Requirements Specification) |
| The brother's Ukrainian requirements, translated, with a mapping to URS IDs | [BROTHER-REQUIREMENTS.md](BROTHER-REQUIREMENTS.md) |
| What is still undecided or known to be a problem | [URS.md, Section 5](URS.md#5-ideas-and-open-questions) (open questions, ideas, known problems) |
| How we keep everything free, and which services we use | [FREE-STACK.md](FREE-STACK.md) |
| What to do next, and how we work together | [TODO.md](TODO.md) |
| How this repo is organised | This file |
| What exactly each screen and action does | `FRS.md` (Functional Requirements Specification), *coming later* |
| Why we chose a technology | `decisions/` (one short file per decision), *coming later* |
| How features flow step by step | `diagrams/` (Mermaid diagrams), *coming later* |
| Short overview, status and how to start | [PROJECT-OVERVIEW.md](PROJECT-OVERVIEW.md) |
| Where files and outside links (GitHub, dashboards) live | [PROJECT-MAP.md](PROJECT-MAP.md) |
| Branching strategy (`dev`, `next`, `main`) | [BRANCHING.md](BRANCHING.md) |
| Rules for AI assistants | [../CLAUDE.md](../CLAUDE.md) |
| The code | `src/` and friends, *only after planning is done* |

## Folder structure

```
budgetTracker/
├── README.md              Short intro, points here
├── docs/                  All planning documents (no code)
│   ├── PROJECT-GUIDE.md   This file: map of the repo
│   ├── PROJECT-MAP.md     Quick "where is it" table and outside links
│   ├── PROJECT-OVERVIEW.md  Short intro and status
│   ├── BRANCHING.md       Branching strategy (dev, next, main)
│   ├── URS.md             User requirements (what and why)
│   ├── BROTHER-REQUIREMENTS.md  Brother's message: translation and mapping to URS IDs
│   ├── FREE-STACK.md      Zero-cost technology plan
│   ├── TODO.md            Checklist, roadmap and teamwork rules
│   ├── FRS.md             (later) Functional requirements (exactly how it behaves)
│   ├── decisions/         (later) Architecture Decision Records, e.g. 001-tech-stack.md
│   └── diagrams/          (later) User flows, data model, sequence diagrams
├── .github/               (later) Issue and PR templates, CODEOWNERS, CI workflows
└── src/                   (later) Application code
```

Items marked *(later)* don't exist yet. Add them to this guide when you create them.

## How the documents connect

Every requirement has an ID, and later work points back to it, so you can trace any piece of code to the need behind it:

```
URS-101  (users need quick entry)
  └─ FRS-101  (the Add expense screen opens from the app icon...)
       └─ Issue #12  (Build the Add expense form)
            └─ Pull request #15  (Closes #12)
```

## Planning order

1. **URS**: what users need. *(in progress)*
2. **FRS** and other documents: exactly what the app does.
3. **Tech stack**: languages and services (app type already decided: installable web app, see FREE-STACK.md).
4. **Diagrams**: flows of each feature and the data model.
5. **Coding**.

## Rules of the road

- Branching strategy is in [BRANCHING.md](BRANCHING.md).
- Nobody pushes to `main` directly. Every change goes through a pull request that Vladimir reviews.
- On GitHub a "merge request" (MR) is called a **pull request** (PR).
- Everything must stay free (URS-005). Check FREE-STACK.md before adding any service.
- When you add a new document or folder, add a line about it to this guide.
