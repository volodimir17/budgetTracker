# Project Map

This file does not explain the code. It explains **where things are** and **where to find information** about the project. Start here if you are new, or coming back after a break.

## The one rule

**Everything must be free.** No hosting bills, no database bills, no domain, no paid push service, no app store fees. Every decision has to pass this rule. The details are in [docs/FREE-STACK.md](FREE-STACK.md).

## Where to find things

| I want to know... | Look here |
|---|---|
| What the app is, in one line | [README.md](../README.md) |
| Where everything lives (this file) | [docs/PROJECT-MAP.md](PROJECT-MAP.md) |
| Which tools and services we use, why, their free limits, and known problems | [docs/FREE-STACK.md](FREE-STACK.md) |
| Rules for AI assistants working in this repo | [CLAUDE.md](../CLAUDE.md) |
| Detailed repo guide, requirements and TODO | [PROJECT-GUIDE.md](PROJECT-GUIDE.md), [URS.md](URS.md), [TODO.md](TODO.md) |
| Brother's requirements, translated and mapped to URS IDs | [BROTHER-REQUIREMENTS.md](BROTHER-REQUIREMENTS.md) |
| Branching strategy | [BRANCHING.md](BRANCHING.md) |
| What has changed and why | Pull requests and commit history on GitHub |

## Folder structure

What exists today:

```
budgetTracker/
├── README.md            Short intro, points to this map
├── CLAUDE.md            Rules for AI assistants (read FREE-STACK.md first, $0 rule)
└── docs/
    ├── PROJECT-MAP.md   This file
    ├── FREE-STACK.md    Free tech stack, limits, known problems, next steps
    ├── PROJECT-GUIDE.md Detailed guide to the docs
    ├── PROJECT-OVERVIEW.md Short intro and status
    ├── URS.md, TODO.md  Requirements and task list
    ├── BROTHER-REQUIREMENTS.md  Brother's message (translated) mapped to URS IDs
    └── BRANCHING.md     Branching strategy (lives on dev until released)
```

Planned, once code starts (update this section when it happens):

```
├── src/                 The PWA (frontend) code
│   └── data/            All database calls, kept in one place so the backend can be swapped
├── public/              Icons and the PWA manifest
├── supabase/            Database tables, permission rules, Edge Functions
└── .github/workflows/   CI, daily keep-alive ping, weekly backup
```

## Useful outside links

| What | Where |
|---|---|
| Code and pull requests | https://github.com/volodimir17/budgetTracker |
| Database and login dashboard | https://supabase.com/dashboard (after the project is created) |
| Hosting dashboard | https://dash.cloudflare.com (after the site is created) |
| Live app | Not deployed yet. Will be a free `*.pages.dev` address. |

## Keeping this file useful

When you add a new folder, document, or service, add a line here in the same pull request.
