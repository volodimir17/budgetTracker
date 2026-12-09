# Project TODO

Your checklist for the Budget Tracker project. Tick boxes (`- [x]`) as you go, either by editing this file in a pull request or directly on GitHub.

**Golden rule for this project: everything must cost $0.** Before adding any tool or service, check it has a free plan that is enough for us (see `URS-005` in [URS.md](URS.md) and [FREE-STACK.md](FREE-STACK.md)).

> **Wording note:** you wrote "MR" (merge request) and "GitLab". You chose GitHub, where the same thing is called a **pull request (PR)**. This document uses GitHub words.

---

## 1. Right now

- [ ] Review and merge the pull request that adds `docs/URS.md` and `docs/TODO.md`.
- [ ] Read [PROJECT-GUIDE.md](PROJECT-GUIDE.md) to see where every document lives.
- [ ] Read [FREE-STACK.md](FREE-STACK.md): how we keep everything at $0 (hosting, database, login, notifications) and what would cost money.
- [ ] Read the Known problems in [URS.md, Section 5.3](URS.md#53-known-problems), especially KP-01 (no real home-screen widget).
- [ ] Answer the remaining open questions in [URS.md, Section 5.1](URS.md#51-open-questions-for-vladimir).
- [ ] Mark the URS rows you agree with as `Agreed`.
- [ ] Review the three new feature ideas added on 2026-12-09: money requests and expense requests ([URS 4.12](URS.md#412-requests-between-members-urs-12xx)) and friends and debts ([URS 4.13](URS.md#413-friends-and-debts-iou-urs-13xx)), then answer open questions 11 to 19 in [Section 5.1](URS.md#51-open-questions-for-vladimir).
- [ ] Read the brother's translated message and how it maps to the URS: [URS.md, Appendix (Section 7)](URS.md#7-appendix-the-brothers-requirements). Answer open questions 20 to 40 in [URS.md, Section 5.1](URS.md#51-open-questions-for-vladimir) (especially the "probably forgotten" ones, 31 to 40) and send the list to your brother, he asked "what did I forget?".
- [ ] Review the new security notes on saving payment details ([URS.md, 5.4](URS.md#54-saving-payment-details-security-and-privacy-review)) and decide question 28 and 29.
- [ ] Check which free exchange-rate source covers ZAR and UAH (KP-04).

## 2. Set up the GitHub repository

- [ ] Brother creates a free GitHub account and turns on two-factor authentication (Settings → Password and authentication).
- [ ] **Add your brother as a collaborator:** repo page → Settings → Collaborators → Add people → his username. He must accept the email invite.
- [ ] Decide if the repo stays **public** (current) or becomes **private**. Both are free. Public: free branch protection and more free CI minutes, and it's a portfolio piece for you both. Private: nobody else can read it. Note: on a free personal account, branch protection only works on **public** repos.
- [ ] If public, add a `LICENSE` file (e.g. MIT) so the rules for reuse are clear.
- [ ] **Protect the `main` branch:** Settings → Branches → Add rule for `main`:
  - [ ] Require a pull request before merging.
  - [ ] Require 1 approval (that's you).
  - [ ] Block force pushes and deletion.
  - *Why:* nobody (including you and me) can change `main` without a reviewed PR. This is how real teams work.
- [ ] Add a `CODEOWNERS` file (`.github/CODEOWNERS` with the line `* @volodimir17`) so you are automatically asked to review every PR.
- [ ] Add **issue templates** (`.github/ISSUE_TEMPLATE/`): one for a feature/task, one for a bug.
- [ ] Add a **pull request template** (`.github/pull_request_template.md`) with: what changed, which issue/URS ID it relates to, how it was tested, screenshots.
- [ ] Create **labels**: `feature`, `bug`, `docs`, `good first issue`, `question`, `blocked`.
- [ ] Create a **GitHub Project board** (Projects tab → New project → Board) with columns: `Backlog`, `To do`, `In progress`, `In review`, `Done`.
- [x] Update `README.md` with a short description and a link to [PROJECT-GUIDE.md](PROJECT-GUIDE.md).

I can do the template, CODEOWNERS, labels and README steps for you in a PR whenever you want. The Settings steps (collaborator, branch rules) need you, because they are account settings.

## 3. Get told about every pull request

You asked to know about every PR, including your brother's. Set this up once:

- [ ] On the repo page click **Watch → Custom → tick Pull requests** (and Issues if you like).
- [ ] Install the **GitHub mobile app** and turn on push notifications, so you see PRs on your phone.
- [ ] With `CODEOWNERS` (above), every PR also lands in your "Review requested" list: github.com/pulls/review-requested.
- [ ] Ask me in this project to watch a PR or to give a first review before you look at it.

## 4. The plan, step by step

Each phase ends with a document in `docs/` that you review in a PR.

### Phase 1: URS (user requirements), *in progress*
- [x] First draft (`docs/URS.md`).
- [ ] Your review and answers to open questions.
- [ ] Version 1.0 agreed.

### Phase 2: FRS and other documents
- [ ] **FRS** (`docs/FRS.md`): for each URS requirement, what the app exactly does (screens, rules, error cases). IDs like `FRS-101` that point back to `URS-101`.
- [ ] **Non-functional requirements** (speed, offline, security, cost limits). Could be a section in the FRS.
- [ ] **Data model draft**: the main "things" (User, Group, Member, Subgroup, Category, Tag, Account, Pocket, Entry (income, expense, transfer, opening, adjustment), ExchangeRate, PaymentDetail, Permission, Request, Friendship, Debt) and how they relate.
- [ ] Design accounts and transfers: a transfer is two linked entries, balances are calculated from entries, and statistics ignore transfers, opening balances and adjustments (URS-14xx, URS-1614).
- [ ] Design exchange rates: daily job, own `exchange_rates` table, rate saved on each entry (URS-15xx, KP-04).
- [ ] Design saved payment details: fields, row-level security rules, optional encryption, audit log (URS-17xx, URS 5.4).
- [ ] Design how a friend debt is stored so both users see the same record (one shared row both can read, protected by Supabase row-level security), and how requests and debts trigger web push notifications for free (see [FREE-STACK.md](FREE-STACK.md)).
- [ ] **Wireframes**: rough sketches of the main screens (quick entry, group view, child view). Paper, Excalidraw or Figma free plan are all fine.

### Phase 3: Choose language, framework and services
- [x] Decide the app type: **installable web app (PWA)** so it works on Android and iPhone for $0 (URS-002, URS-005).
- [ ] Read [FREE-STACK.md](FREE-STACK.md). Its current recommendation: PWA on Cloudflare Pages, Supabase for database and login, Web Push for notifications, GitHub Actions for CI. Firebase is the fallback.
- [ ] Choose the front-end framework (FREE-STACK suggests React + Vite + TypeScript) and write the decision down in `docs/decisions/001-tech-stack.md`.
- [ ] Build a tiny prototype of the KP-01 workarounds (icon opens "Add expense", Android shortcuts, iPhone Shortcuts button) to see how close to a widget we get.
- [ ] Re-check free-tier limits before starting (they change).

> *Why a decision record?* A short file that says "we chose X because Y" helps future-you and your brother understand why, and it's a standard software engineering habit (called an ADR, Architecture Decision Record).

### Phase 4: Diagrams
- [ ] User flow diagrams for the main features (quick entry, invite a member, child allowance, notify rule, money/expense request, friend debt and repayment).
- [ ] Entity-relationship diagram (the data model).
- [ ] Sequence diagram for offline entry and sync.
- [ ] Tip: write diagrams in **Mermaid** inside Markdown. GitHub draws them automatically, and they live in the repo next to the code (free, versioned, reviewable in PRs).

### Phase 5: Coding
- [ ] Project skeleton, linting, automatic tests on every PR (GitHub Actions, free).
- [ ] MVP = all `Must` requirements, starting with: sign in, one group, add an expense, list expenses.
- [ ] Then quick entry, then members and permissions, then child features.
- [ ] The brother lists accounts, transfers, balance correction, income categories, several currencies, special child-allowance category as mandatory (URS-14xx, URS-15xx, URS-506, URS-508): plan them into the MVP early, because they change the data model for everything else. Tags and donut statistics (URS-16xx) come right after. Saved payment details (URS-17xx) come together with money requests.
- [ ] After that (all `Should`/`Could`, not MVP): money and expense requests with admin permissions (URS-12xx), then friends and debt tracker (URS-13xx).

---

## 5. How to work with your brother

Your goals differ a little: he wants to learn **coding**, you want to learn **software engineering** (planning, design, review, process). This workflow gives each of you that:

1. **You write issues.** Each GitHub Issue is one small, clear task: what to do, which URS/FRS IDs it covers, and how you'll know it's done ("acceptance criteria"). Label easy ones `good first issue`.
2. **You assign the issue to him** and move it to `To do` on the board.
3. **He creates a branch** from `main` named after the issue, e.g. `12-add-expense-form` (issue number + short name).
4. **He commits small and often**, with clear messages like `Add amount field to expense form (#12)`.
5. **He opens a pull request** early (it can be a draft) with `Closes #12` in the description. GitHub then links the PR to the issue and closes the issue when it's merged.
6. **You review the PR**: read the code, ask questions, request changes. Reviewing is one of the most valuable engineering skills, and you'll learn a lot from it. I can give a first-pass review if you ask.
7. **When you approve, you merge it** (use "Squash and merge" for a clean history). The issue closes automatically and the card moves to `Done`.

**Tips**
- Keep tasks small: one issue should take an evening or two, not weeks. Small PRs get reviewed properly; big ones get rubber-stamped.
- One issue per branch, one branch per PR.
- Nobody pushes to `main` directly, including you. Branch protection enforces this.
- Have a short weekly check-in (15 min): what's done, what's next, what's blocking.
- Let him pick some issues himself from `To do`. Ownership helps learning.
- Use issue comments for questions, so decisions are written down for later.

---

## 6. Claude's notes and suggestions

These are my recommendations. Agree, change or ignore them.

- **Cost reality check:** building and hosting can be free, but the Apple App Store (~$99/year) and Google Play (~$25 once) are not. We chose a PWA, which works on both phones for free but has no real widget (known problem KP-01). Details in [FREE-STACK.md](FREE-STACK.md).
- **Offline first:** you'll often add expenses in a shop with bad signal. Plan for offline entry and later sync from the start, because adding it afterwards is hard (URS-106).
- **Money is not a decimal number in code:** store amounts as whole cents (e.g. 350 for 3.50) or use a decimal type, never floating point, which causes rounding errors. Decide currency handling early (URS-905).
- **Children's data:** privacy laws (GDPR in the EU, COPPA in the US) have stricter rules for children. Collect the minimum, require parent consent, and make it easy to delete (URS-902).
- **Free-tier limits:** free database/hosting plans have storage and usage limits, and some pause projects after a week without activity. Avoid costly features like SMS login and large photo storage, or keep them optional.
- **Start smaller than you think:** the first working version could be just you and your wife sharing one family group with quick entry. Child and business features come next. Shipping something small early keeps motivation high.
- **Write things down in the repo:** decisions, meeting notes and diagrams in `docs/`. It's free, versioned, and reviewable.
