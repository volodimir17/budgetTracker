# User Requirements Specification (URS)

**Project:** Budget Tracker (working name)
**Owner:** Vladimir
**Document status:** Draft v0.5
**Last updated:** 2026-12-09

---

## 1. What this document is

The URS describes **what the users need** from the app, in plain language. It does **not** describe *how* the app will do it. The "how" belongs in later documents:

| Document | Answers the question | When |
|---|---|---|
| **URS** (this one) | What do users need, and why? | Now |
| **FRS** (Functional Requirements Specification) | What exactly does the app do on each screen and action? | After the URS is agreed |
| Architecture / tech stack decision | What languages, frameworks and services do we use? | After the FRS draft |
| Diagrams (user flows, data model) | How do the features connect step by step? | After the stack is chosen |

> **Why this order?** If you pick a language before you know your requirements, you may later find it can't do something you need (for example, home-screen widgets). Requirements first keeps the choice honest.

### 1.1 How to read and extend this document

- Every requirement has an **ID** like `URS-101`. The ID never changes, even if the text changes. Later documents (FRS, issues, pull requests) will refer to these IDs, so you can always trace a piece of code back to the need it serves.
- IDs are grouped in **blocks of 100 per area** (e.g. all Quick Entry requirements are `URS-1xx`). This leaves room to add new requirements to an area without renumbering anything.
- **Adding a requirement:** add a new row at the end of the right area with the next free number. Never reuse a deleted number; set its status to `Dropped` instead.
- **Half-formed ideas** go in [Section 5: Ideas and open questions](#5-ideas-and-open-questions) first. Once you're sure about one, move it into a table and give it an ID.
- Rows marked **Suggestion** were added by Claude as recommendations, not things you asked for. Keep, change or drop them.

### 1.2 Priority (MoSCoW)

| Priority | Meaning |
|---|---|
| **Must** | The first usable version (MVP) is pointless without it. |
| **Should** | Important, but the MVP can ship without it. |
| **Could** | Nice to have, if time allows. |
| **Later** | Agreed idea, deliberately postponed. |

### 1.3 Status

| Status | Meaning |
|---|---|
| **Draft** | Written down, not yet reviewed. |
| **Agreed** | Reviewed and accepted by Vladimir. |
| **Changed** | Was agreed, then changed. Note why in the Notes column. |
| **Dropped** | Decided against. Keep the row so the ID is not reused. |

---

## 2. Vision and goals

**Vision:** A free budget tracker that makes adding an expense almost effortless and works for a whole family (and a business), not just one person.

**Goals**

1. Adding an expense should take a few seconds and should not require navigating through the app.
2. A family can share one budget, with an admin who decides who sees and does what.
3. Parents can use the app to teach children how to manage money.
4. One person can be part of several groups (e.g. Family and Business) and keep them separate.
5. The app is free to use, with no paid features.

**Out of scope for now:** bank account syncing, investments, taxes and accounting, paying or transferring money inside the app. This also applies to money requests and debts (Sections 4.12 and 4.13): the app only **records and reminds**, the money itself moves outside the app.

---

## 3. Glossary

Using the same words everywhere avoids confusion between you, your brother and the code.

| Term | Meaning |
|---|---|
| **User** | A person with an account in the app. |
| **Group** | A shared budget space, such as "Our Family" or "Brother's Business". A user can belong to several groups. |
| **Admin** | A member of a group who manages it: invites members, sets permissions, creates categories. A group has at least one admin. |
| **Member** | Any user who belongs to a group. |
| **Category** | A budget area inside a group, such as Car, Child, House or Groceries. Categories can be built-in or custom. Some categories have special features (e.g. the Child category). |
| **Expense** | One record of money spent: amount, date, category, optional tag and who added it. |
| **Income** | One record of money received, such as salary or a child's allowance. |
| **Account** | A place where money lives: a bank account, a cash wallet, an online balance. Has a name, description and currency. |
| **Pocket** | A savings folder inside an account (e.g. Tithe, Car, Savings inside a Capitec account). |
| **Transfer** | Moving money between two of the user's own accounts. Not income and not an expense. |
| **Adjustment** | A correction of an account balance to match reality. Not income and not an expense. |
| **Opening balance** | The money already in an account when the user starts using the app. Not income. |
| **Tag** | A finer label inside one category (category Car, tags Service, Washing, Petrol). |
| **Base currency** | The currency in which totals across accounts and currencies are shown. |
| **Payment details** | Bank/account details a user saves so others know how to pay them. Never card numbers, PINs or passwords. |
| **Allowance** | Money a parent gives a child, recorded as income for the child. |
| **Permission** | A setting the admin assigns to a member that changes what they can see, do, or what others are told about. |
| **Money request** | A message from one group member to another asking for money (e.g. a child asks a parent). The app records the request, not the payment. |
| **Expense request** | A message from one group member to another asking permission to buy something ("I want to buy X, can I?"). |
| **Friend** | A user connected to another user **outside** any shared group (e.g. your brother). Friends can track debts between them. |
| **Debt (IOU)** | A record that one user owes another an amount of money, shown on both users' sides. |
| **Quick entry** | Adding an expense without fully opening the app (widget, shortcut, etc.). |

---

## 4. Requirements

### 4.0 General and constraints (`URS-0xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-001 | The app must be free to use. No paid tiers, no paywalled features. | Must | Draft | Core constraint. |
| URS-005 | **Zero cost to build, host and run.** Every tool, service, hosting plan and distribution channel used must be free, including deploying the app so other people (not just the family) can use it. | Must | Draft | Hard constraint from Vladimir: no budget at all. See note B below. |
| URS-006 | The app must keep working within free-tier limits of the chosen services, and the design must avoid features that would force a paid plan (e.g. large file storage, SMS). | Must | Draft | **Suggestion.** E.g. receipt photos (URS-105) use storage quickly; SMS sign-in costs money, email sign-in is free. |
| URS-002 | The app must work on both Android and iPhone. | Must | Agreed | Decided 2026-12-08 by Vladimir. Leads to an installable web app (PWA), see [FREE-STACK.md](FREE-STACK.md). |
| URS-003 | The app should not show ads. | Should | Draft | **Suggestion.** Ads usually come with tracking, which clashes with child data (URS-9xx). |
| URS-004 | The app should be usable in more than one language. | Could | Draft | **Suggestion.** Cheap to plan for now, expensive to add later. The family speaks English and Ukrainian: open question 36. |

> **Note B: the hidden costs of "free" (please read).** Building and hosting can be done for free, but **publishing to app stores is not**:
> - **Apple App Store** needs an Apple Developer Program membership (about $99 per year). Without it, an iPhone app can only be installed on your own phone from a Mac, and it expires after 7 days.
> - **Google Play** needs a one-time developer registration (about $25). Android apps can, however, be shared for free as an APK file or through F-Droid.
> - A **Progressive Web App (PWA)** is a website that can be installed on the home screen of both Android and iPhone, and can be hosted for free. The trade-off: PWAs can't make real home-screen widgets, so quick entry (URS-101) would rely on a home-screen icon or app shortcut instead.
> - Free hosting/database tiers have limits (storage, users, and some pause inactive projects). Fine for a family; might not be for many public users.
>
> So "completely free" and "widget on iPhone" pull against each other. **Decision (2026-12-08):** the app must work on both Android and iPhone for $0, so it will be an installable web app (PWA). The missing widget is recorded as known problem KP-01 in Section 5.3. The full free-stack research is in [FREE-STACK.md](FREE-STACK.md). Prices and limits change, so re-check them before relying on them.

### 4.1 Quick expense entry (`URS-1xx`)

Your feature (1): add an expense without opening and navigating the app.

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-101 | A user must be able to start adding an expense from the phone's home screen or lock-screen area without opening the full app. The phone may need to be unlocked. | Must | Draft | **Known problem KP-01** (Section 5.3): a PWA can't have a real widget. We get as close as possible. See note A below. |
| URS-102 | In quick entry, the user must be able to enter an amount and pick a category in as few taps as possible (target: under 5 seconds). | Must | Draft | |
| URS-103 | Quick entry should remember the last used or most used categories and show them first. | Should | Draft | |
| URS-104 | Quick entry should let the user choose which group the expense goes to, defaulting to the last one used. | Should | Draft | Important once a user is in several groups. |
| URS-105 | The user should be able to add an optional note or photo of the receipt later, from inside the app. | Could | Draft | Keeps quick entry fast. |
| URS-106 | Quick entry must work without internet and sync when the phone is back online. | Must | Draft | **Suggestion.** You often pay in shops with poor signal. |
| URS-107 | The user should be able to set up preset buttons (e.g. "Coffee 3.50") for expenses they repeat often. | Could | Draft | **Suggestion.** Fastest possible entry. |

> **Note A: what phones allow (to check during the stack research).** Home-screen widgets on both Android and iPhone are good at buttons but limited at typing text directly into them. The usual solutions are: a widget with category buttons that opens a small pop-up to type the amount; a long-press shortcut on the app icon; a Quick Settings tile (Android); or the Shortcuts app / Action button (iPhone). The exact "drag the amount" gesture you described may not be possible as-is, so we should prototype a few options. Widgets also usually need some **native code** (Kotlin for Android, Swift for iOS), even if the main app is built with a cross-platform framework. This is a big input to the language choice.

### 4.2 Accounts and users (`URS-2xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-201 | A user must be able to create an account and sign in. | Must | Draft | |
| URS-202 | A user's data must be available on a new phone after signing in. | Must | Draft | Implies data is stored on a server (cloud sync). |
| URS-203 | A user should be able to use the app alone, without any group, for personal budgeting. | Should | Draft | Could simply be a private "Personal" group created automatically. |
| URS-204 | A user must be able to delete their account and data. | Must | Draft | **Suggestion.** Required by privacy laws such as GDPR, and by app stores. |
| URS-205 | A user should be able to export their data (e.g. CSV/Excel). | Should | Draft | **Suggestion.** Users trust a free app more if they can leave with their data. |

### 4.3 Groups and members (`URS-3xx`)

Your features (2) and (4): family and business groups.

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-301 | A user must be able to create a group and becomes its admin. | Must | Draft | |
| URS-302 | An admin must be able to invite people to a group (e.g. by link or email). | Must | Draft | |
| URS-303 | A user must be able to belong to several groups at once (e.g. Family and Business) and switch between them easily. | Must | Draft | Your feature (4). |
| URS-304 | Data from one group must never appear in another group. | Must | Draft | Business data stays separate from family data. |
| URS-305 | An admin must be able to remove a member from the group. | Must | Draft | Open question: what happens to the expenses that member added? |
| URS-306 | A group should be able to have more than one admin (e.g. both spouses). | Should | Draft | Avoids the group being stuck if one admin loses access. |
| URS-307 | A member should be able to leave a group. | Should | Draft | |
| URS-308 | A group should have a type (Family, Business, Other) that switches on suitable default categories and tags. | Could | Draft | Makes setup faster. |

### 4.4 Categories as budget areas (`URS-4xx`)

The structure has three levels: **Group** (e.g. Family, Business) → **Category** (e.g. Car, Child, House) → **Tag** (e.g. under Car: Service, Washing, Petrol). There is no separate "subgroup" level; what used to be a subgroup is now a category.

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-401 | An admin must be able to create categories inside a group (e.g. Child, Car, House). | Must | Draft | |
| URS-402 | The app must offer built-in category templates (e.g. Child, Car, House, Pets, Groceries) and also allow custom categories. | Must | Draft | |
| URS-403 | Each expense must belong to one group and one category, and may have one tag. | Must | Draft | Open question 41: is there a default "General" category for quick entry when the user does not choose? |
| URS-404 | Some categories must be able to offer special features (e.g. Child, see `URS-6xx`). | Must | Draft | Design the system so new special types can be added later. |
| URS-405 | An admin should be able to control which members can see or use each category. | Should | Draft | E.g. a child only sees their own Child category. Open question 42. |
| URS-406 | A user should be able to set a spending limit (budget) per category per month. | Should | Draft | **Suggestion.** It's a budget app, so planned vs actual is a core feature. |

### 4.5 Category settings, types and special categories (`URS-5xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-501 | The app must provide built-in categories (e.g. Groceries, Transport, Bills, Eating out, Health, Entertainment). | Must | Draft | |
| URS-502 | A user/admin must be able to create, rename and hide custom categories. | Must | Draft | Open question: who may create categories in a group, only admins or everyone? |
| URS-503 | A category should be able to come with suggested tags (e.g. Car: Petrol, Service, Washing). | Should | Draft | Matches your "group, then category, then tags". See URS-1601. |
| URS-504 | Categories should have an icon and colour so they are quick to recognise in quick entry. | Should | Draft | |
| URS-505 | A user should be able to set a monthly limit per tag. | Could | Draft | **Suggestion.** The per-category limit is URS-406. |
| URS-506 | Categories must have a **type**: Expense or Income. Income categories (e.g. "Salary Joan", "Salary Vova", "Gift") are created by the user in the same way as expense categories. | Must | Draft | Brother: "add your own income categories". Added 2026-12-09. |
| URS-507 | The user must choose the category's **colour** when creating it, and may change it later. The colour is used in charts (URS-1611). | Should | Draft | Extends URS-504. Added 2026-12-09. |
| URS-508 | The app must provide **special categories** with extra behaviour. First one: **Child allowance**. Opening it shows the child's tags and statistics. | Must | Draft | Brother: "child allowance: if you open it you can see the child's categories and statistics". Ties to URS-601 to URS-605: it is the parent's entry point into the Child category. Open questions 30 and 41. |
| URS-509 | Built-in categories must include **Fees** (used automatically for transfer fees, URS-1405) and must not be deletable. | Should | Draft | Added 2026-12-09. |
| URS-510 | A user should be able to create categories and tags in their own language (any text, including Ukrainian). | Must | Draft | Added 2026-12-09. Names are just text, so this is mostly about testing special characters. |

### 4.6 Child and allowance (`URS-6xx`)

Your feature (3): teach children to budget.

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-601 | An admin must be able to create a Child category linked to a child member. | Must | Draft | |
| URS-602 | A parent must be able to record allowance given to the child (amount and date). | Must | Draft | |
| URS-603 | The child must be able to record their own spending against their allowance. | Must | Draft | |
| URS-604 | The parent must be able to see the child's balance and spending. | Must | Draft | |
| URS-605 | The child should see a simple view: money received, money spent, money left. | Should | Draft | Kids need a simpler screen than adults. |
| URS-606 | A parent should be able to set a recurring allowance (e.g. 10 every Saturday). | Should | Draft | **Suggestion.** |
| URS-607 | A child should be able to set a savings goal (e.g. "New bike: 120"). | Could | Draft | **Suggestion.** Great for teaching. |
| URS-608 | A parent should be able to add short comments or tips on a child's expense. | Could | Draft | **Suggestion.** Turns tracking into a conversation. |
| URS-609 | A young child should be able to take part even without their own phone (parent enters on their behalf). | Could | Draft | **Suggestion.** |

### 4.7 Permissions (`URS-7xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-701 | An admin must be able to assign permissions to each member of a group. | Must | Draft | |
| URS-702 | **Keep me accountable:** when this is on for a member, everything that member records in the group is visible to the admin(s). | Must | Draft | Your example for a child. Open question: can an adult switch this on for themselves? |
| URS-703 | **Notify:** an admin must be able to ask to be notified every time an expense is added, for a chosen category, tag or member. | Must | Draft | See also `URS-8xx`. |
| URS-704 | The app should have a few standard roles to make setup quick: Admin, Adult member, Child, Viewer (read only). | Should | Draft | **Suggestion.** Roles are a preset bundle of permissions; admins can still fine-tune. |
| URS-705 | A member must be able to see which permissions apply to them. | Must | Draft | **Suggestion.** Fairness and trust: nobody should be watched without knowing. |
| URS-706 | A member should be able to record private expenses that other members can't see, unless a permission like URS-702 says otherwise. | Should | Draft | Open question, see Section 5. |
| URS-707 | An admin must be able to allow or deny each member the right to **send money requests** (URS-1201). | Must | Draft | Added 2026-12-09. Default for new members is an open question (5.1, question 11). |
| URS-708 | An admin must be able to allow or deny each member the right to **send expense requests** (URS-1211). | Must | Draft | Added 2026-12-09. Set separately from URS-707, so e.g. a child may ask for money but not for purchase approval. |

### 4.8 Notifications (`URS-8xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-801 | The app must send a push notification when a rule from URS-703 matches. | Must | Draft | |
| URS-802 | A user should be able to mute notifications or get a daily summary instead of one per expense. | Should | Draft | **Suggestion.** One message per coffee gets annoying fast. |
| URS-803 | The app should warn when a category or tag is close to its limit (e.g. 80%). | Could | Draft | **Suggestion.** Depends on URS-406 / URS-505. |
| URS-804 | The recipient of a money request or expense request must be notified when it is sent, and the sender must be notified when it is answered. | Must | Draft | Added 2026-12-09. Uses the same free web push as URS-801; see KP-02 for iPhone limits, so also show requests in the in-app feed. |
| URS-805 | A user must be notified when a friend records, changes or settles a debt with them (URS-1303 to URS-1306). | Should | Draft | Added 2026-12-09. |

### 4.9 Privacy, security and data (`URS-9xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-901 | Users must only see data from groups they belong to, and only what their permissions allow. | Must | Draft | |
| URS-902 | Children's data must be collected only with a parent's consent and kept to the minimum needed. | Must | Draft | **Suggestion.** Laws like GDPR (EU) and COPPA (US) have special rules for children. Check which apply to you. |
| URS-903 | Data must be sent over encrypted connections and stored securely. | Must | Draft | Most hosting services do this by default. |
| URS-904 | The app should let the user lock it with a PIN or fingerprint/face. | Could | Draft | **Suggestion.** Phones get shared with kids. |
| URS-905 | The app must support the currency the group uses, and amounts must be stored exactly (no rounding errors). | Must | Changed | **Suggestion.** Changed 2026-12-09: the brother needs several currencies at once (rand, hryvnia, dollar), so "one currency per group" is replaced by the multi-currency rules in URS-15xx. |

### 4.10 Reports and overview (`URS-10xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1001 | A user must be able to see a list of expenses, filterable by group, category, tag, member and date. | Must | Draft | |
| URS-1002 | A user must see totals per month per category, and per tag inside a category. | Must | Draft | |
| URS-1003 | A user should see simple charts (e.g. spending by category this month). | Should | Draft | |
| URS-1004 | A user must be able to edit or delete an expense they added. | Must | Draft | Open question: can admins edit other people's expenses? |
| URS-1005 | A user should be able to record recurring expenses (rent, subscriptions). | Should | Draft | **Suggestion.** |
| URS-1006 | A user must be able to record income, not only expenses. | Must | Changed | Was Should. Raised 2026-12-09: the brother lists income as a mandatory function (own income categories, accounts, currencies). Needed for allowance (URS-602) too. |

### 4.11 Business groups (`URS-11xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1101 | A business group must work with the same groups, categories, tags and permissions as a family group. | Must | Draft | Keeps the design simple: business is just another group type. |
| URS-1102 | A business group should have business-style default categories (Supplies, Rent, Marketing, Salaries). | Could | Draft | |
| URS-1103 | A business group should allow attaching a receipt photo to an expense. | Could | Draft | Useful for the accountant. |

### 4.12 Requests between members (`URS-12xx`)

Added 2026-12-09 (Vladimir's features: money request and expense request). Both work **inside one group**, between members. **The app never moves money.** It only records who asked whom, for what, and the answer.

**Money request** ("Can you give me some money?", e.g. child to parent, wife to husband)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1201 | A member (with permission URS-707) must be able to send a money request to another member of the same group. | Should | Draft | |
| URS-1202 | A money request must record: who is asking (sender), who is asked (recipient), the amount, the reason, and the date by which the money is needed. | Should | Draft | Sender and recipient are always members of the same group (URS-304). |
| URS-1203 | The recipient must be able to answer a money request: approve, decline (optionally with a short message) or mark it as "paid". | Should | Draft | "Paid" is just a tick set by a person; the app does not check any payment. |
| URS-1204 | Requests must show a status: Pending, Approved, Declined, Paid, Cancelled, Expired. | Should | Draft | |
| URS-1205 | The sender must be able to cancel a request that is still pending. | Should | Draft | |
| URS-1206 | Each member must be able to see a list of requests they sent and received, filterable by status. | Should | Draft | |
| URS-1207 | When a money request is marked as paid, the app could offer to record it as income for the sender and/or an expense for the recipient. | Could | Draft | Open question 12 in Section 5.1. E.g. a child's request paid by a parent could become allowance (URS-602). |

**Expense request** ("I want to buy something, can I?")

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1211 | A member (with permission URS-708) must be able to send an expense request to another member of the same group, asking permission to buy something. | Should | Draft | Instead of messaging the husband/parent outside the app. |
| URS-1212 | An expense request must record: who is asking, who is asked, what they want to buy, the expected price, an optional reason, and optionally a date by which they need an answer. | Should | Draft | |
| URS-1213 | The recipient must be able to approve or decline an expense request, optionally with a short message. | Should | Draft | |
| URS-1214 | Expense requests use the same statuses (URS-1204) and list view (URS-1206) as money requests, so the two features share one design. | Should | Draft | Keeps the build small. Differences: no "Paid" status, because the purchase is not a transfer between the two people. |
| URS-1215 | When an expense request is approved, the sender should be offered a one-tap way to record the matching expense once they buy it. | Could | Draft | Links back to quick entry (URS-102). |

**Both**

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1221 | Both request types must send a notification to the recipient (URS-804). | Must | Draft | Vladimir's wish: the person is notified. |
| URS-1222 | Admin(s) should be able to see requests inside the group when "Keep me accountable" (URS-702) is on for the sender. | Could | Draft | **Suggestion.** Otherwise requests stay private between the two people. Open question 13. |
| URS-1223 | The app must clearly say that it does not send, hold or check money for requests. | Must | Draft | Keeps the app free and out of financial regulation (Section 2, out of scope). |

### 4.13 Friends and debts, "IOU" (`URS-13xx`)

Added 2026-12-09 (Vladimir's feature 3). Groups are for people you share a budget with (family). **Friends** are people outside your groups (e.g. your brother, who has his own family group). Between two friends, a **debt** is recorded once and shows on **both** sides, so small amounts ("I paid for your lunch") are not forgotten. The app only tracks the debt; settling up happens outside the app.

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1301 | A user must be able to add another user as a **friend** without sharing any group. A friend request must be accepted by the other person before they are friends. | Should | Draft | Open question 14: how to find a friend (invite link, email, username). Free options only (no SMS). |
| URS-1302 | Friends must see **only** the debts between the two of them. They must not see each other's groups, expenses or categories. | Must | Draft | Protects URS-304 and URS-901. |
| URS-1303 | A user must be able to record a debt with a friend in either direction: "I borrowed from them" or "They borrowed from me" (e.g. "I bought lunch for them"). It records the amount, a short note and the date. | Should | Draft | |
| URS-1304 | A recorded debt must appear on **both** users' sides, automatically, as a shared debt record with the same amount, in the opposite direction ("You owe X" / "X owes you"). | Should | Draft | The "duplicated category" Vladimir described. Design idea: one debt record that both can see, not two copies, so they can never disagree. |
| URS-1305 | The other friend must be able to confirm or dispute a new debt. Until confirmed, it is shown as "Waiting for confirmation". | Should | Draft | Open question 15: is confirmation required, or automatic? |
| URS-1306 | Either friend must be able to record a repayment (full or partial). The remaining balance updates on both sides. When the balance is zero the debt is shown as settled. | Should | Draft | Open question 16: does the other side need to confirm repayments? |
| URS-1307 | Each user must see one overview per friend with the running balance ("Brother owes you 25") and a history of entries, plus a total of everything they owe and are owed. | Should | Draft | |
| URS-1308 | A user must be able to edit or delete a debt entry they created. The friend is notified (URS-805) and an edit or delete of a confirmed entry needs their agreement. | Could | Draft | Prevents quiet changes. |
| URS-1309 | A user must be able to remove a friend. The shared debt history stays visible to both sides until it is settled. | Could | Draft | Open question 17. |
| URS-1310 | A user could send a gentle reminder about an open debt. | Could | Draft | **Suggestion.** Uses the same notification as URS-805. |
| URS-1311 | A debt could optionally be linked to an expense in the user's own group (e.g. the lunch they paid for). | Later | Draft | **Suggestion.** Avoids counting the lunch twice. Open question 18. |
| URS-1312 | The app must clearly say that it does not send, hold or check money for debts. | Must | Draft | Same rule as URS-1223. |

### 4.14 Accounts, transfers and balances (`URS-14xx`)

Added 2026-12-09 from the brother's requirements (see [Appendix, Section 7](#7-appendix-the-brothers-requirements)). An **account** is a place where money lives: a bank account, a cash wallet, a Payoneer balance. Today the URS says where money was *spent* (categories) but not *where it sits*. Accounts fix that.

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1401 | A user must be able to create several accounts, each with a **name**, an optional **description** and a **currency** (e.g. "Privat" in UAH, "Capitec" in ZAR, "Payoneer" in USD, "Cash"). | Must | Draft | Brother: "accounts have names, description and currency". |
| URS-1402 | Every income and every expense must be recorded against one account, and that account's balance must change accordingly. | Must | Draft | Open question 20: is the account optional in quick entry (URS-102)? Suggest: default to the last used account so it costs no extra taps. |
| URS-1403 | When a user starts using the app, they must be able to enter the **starting balance** of each account. A starting balance must not count as income. | Must | Draft | Brother: "part of the setup at the start". Stored as a special opening entry, excluded from income reports. |
| URS-1404 | A user must be able to **transfer** money from one account to another. A transfer is **not** an expense and **not** income, and must not appear in category totals or charts. | Must | Draft | Brother: "the same money, I just sent it to Dasha". Money-in and money-out are linked, so the total across accounts does not change. |
| URS-1405 | A transfer may carry an optional **fee** ("commission"). The fee must automatically be recorded as an expense in a built-in category "Fees". | Should | Draft | Brother: Capitec charges for cash deposits and for bank-to-bank sends. Open question 21: who pays the fee, the sending or the receiving account? |
| URS-1406 | A transfer between accounts in **different currencies** must let the user enter both the amount sent and the amount received (so the real rate is captured, not a guess). | Should | Draft | E.g. 1000 UAH out of Privat, 450 ZAR into Capitec. See URS-15xx. |
| URS-1407 | A user must be able to **correct an account balance** ("reconcile") by entering what the real balance is. The app records only the difference, as an **adjustment**, which is **not** income or expense and does not appear in category totals. | Must | Draft | Brother: fix a forgotten entry or an app mistake without a fake income or expense. Adjustments are kept in a visible history (who, when, how much) so nothing is changed silently. |
| URS-1408 | An account must be able to have **pockets** (savings folders), such as Tithe, Car, Savings inside the Capitec account. The user sees both the account total and what each pocket holds. | Should | Draft | Brother: savings folders inside an account. Open question 22: are pockets just labels on the same balance, or do they have their own balance and goals? |
| URS-1409 | A user must be able to move money between the main part of an account and its pockets, and between pockets, as a transfer (URS-1404) without fee. | Should | Draft | |
| URS-1410 | A user must be able to archive an account they no longer use. Its history stays, and it is hidden from entry screens. | Should | Draft | Deleting would break old reports. |
| URS-1411 | A user must see the balance of every account and a total across all accounts, converted to the base currency (URS-1503). | Must | Draft | |
| URS-1412 | Account balances should be visible according to permissions: a member sees only accounts they own or that were shared with them in the group. | Should | Draft | Links to URS-701, URS-901. Open question 23: personal accounts vs shared family accounts. |

### 4.15 Currencies and exchange rates (`URS-15xx`)

Brother: "at my parents' I spend in rand and in hryvnia; we need to get live exchange-rate data from somewhere." (He wrote "панд", which Vladimir confirmed means **rand, ZAR**.) This replaces the "one currency per group" shortcut mentioned under URS-905 and open question 6.

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1501 | A user must be able to record income and expenses in any supported currency, not only the group's main one. By default the currency is that of the chosen account. | Must | Draft | Supersedes the "one currency per group" idea in URS-905 (Changed, see note there). |
| URS-1502 | The app must support at least ZAR (South African rand), UAH (Ukrainian hryvnia) and USD (US dollar), and should support the other common world currencies. | Must | Draft | **Verify before building:** that the chosen free rate source (below) has ZAR and UAH. See KP-04. |
| URS-1503 | Each user (or group) must choose a **base currency** in which totals and charts across accounts are shown. | Must | Draft | Open question 24. |
| URS-1504 | The app must get exchange rates from a **free** source, refresh them automatically (at least daily) and store the last known rates so the app still works offline. | Must | Draft | See KP-04 and [FREE-STACK.md](FREE-STACK.md), section on exchange rates. |
| URS-1505 | The date's rate must be saved with each foreign-currency entry, so old totals do not change when the rate changes tomorrow. | Must | Draft | Prevents history from silently shifting. |
| URS-1506 | A user must be able to override the rate on one entry (e.g. the rate the bank really gave). | Should | Draft | Real bank rates differ from the market rate. |
| URS-1507 | Amounts must be shown with the correct currency symbol and decimals for each currency. | Should | Draft | |
| URS-1508 | The app must say that rates are indicative, not what a bank will give. | Should | Draft | |

### 4.16 Tags and statistics (`URS-16xx`)

Brother: tags inside categories (Car: car wash, fuel, service) and a donut chart where each category has the colour the user chose, plus a drill-down that shows tags inside a category and compares months ("I should buy fewer treats").

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1601 | A user must be able to create **tags** inside a category (e.g. category Car: tags Car wash, Fuel, Service; category Groceries: Food, Treats, Alcohol). | Should | Draft | A tag belongs to one category. Open question 25: may an entry have several tags? Suggest: one tag per entry to keep quick entry fast. |
| URS-1602 | Adding a tag to an entry must be optional and must not slow down quick entry (URS-102). | Must | Draft | Last or most used tags shown first, same idea as URS-103. |
| URS-1603 | Tags should be renamable, hideable and mergeable without losing past entries. | Could | Draft | |
| URS-1611 | The app must show a **donut chart** of spending by category for a chosen period. Each category uses the **colour chosen by the user** when creating it. | Should | Draft | Extends URS-1003 and URS-504. Colour must not be the only way to tell slices apart (add labels and values, for colour-blind users). |
| URS-1612 | A user must be able to tap a category in the chart and see a breakdown **by tag** (amount and share). | Should | Draft | |
| URS-1613 | A user must be able to **compare months** (or any two periods) for one category and its tags, to see what changed. | Should | Draft | Brother's "buy fewer treats" example. |
| URS-1614 | Statistics must exclude transfers, opening balances and adjustments (URS-1403, URS-1404, URS-1407), but include transfer fees as expenses. | Must | Draft | Otherwise moving money would look like spending. |
| URS-1615 | Statistics must be filterable by group, category, tag, member, account and currency, using the base currency (URS-1503) for totals. | Should | Draft | |
| URS-1616 | A separate chart of income by category should be available. | Could | Draft | |

### 4.17 Saved payment details (`URS-17xx`)

Added 2026-12-09 from Vladimir's own idea: a user can save their **payment details** (where to send money to them) in their profile. Main use: when a child sends a money request (URS-1201), the parent can open the child's details next to the request and see how to pay, instead of asking "what's your account number again?".

> **Privacy first.** This is the most sensitive data in the app. The rule is: store only what a person would write on an invoice or tell a friend, and **never** anything that lets someone take money out. Details and the full risk list are in Section 5.4 and [FREE-STACK.md](FREE-STACK.md).

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1701 | A user must be able to save one or more **payment detail** entries in their profile, with a label (e.g. "Capitec savings"), the bank name, the account holder name, the account number or IBAN, and an optional branch/sort code, SWIFT code and a free-text reference ("use 'Pocket money' as reference"). | Should | Draft | All fields optional except the label. Different countries use different fields, so keep it flexible. |
| URS-1702 | The app must **never** ask for or store: card numbers, expiry dates, CVV, PINs, online-banking logins or passwords, one-time codes or security answers. A warning must be shown on the form. | Must | Draft | Hard rule. If someone types a 16-digit card-like number, the app should refuse it. |
| URS-1703 | Payment details must be **private by default**: only the owner sees them. The owner must choose, per entry, who may view them: nobody, specific members of a group, or all members of a specific group. | Must | Draft | "Visible only to those the owner allows." Protects URS-901. |
| URS-1704 | When a member who is allowed to see someone's details opens a **money request** from that person, the details must be shown next to the request, with a one-tap **copy** button for each field. | Should | Draft | Vladimir's use case. The app still does not move money (URS-1223). |
| URS-1705 | Children's payment details must follow the child rules: a parent/admin decides whether a child may save details at all (URS-902). | Should | Draft | |
| URS-1706 | The owner must be able to edit or delete a saved entry at any time. Deleting removes it for everyone, immediately. | Must | Draft | |
| URS-1707 | The app should record when someone has viewed or copied another person's payment details, and show that log to the owner. | Could | Draft | **Suggestion.** Helps trust. Adds storage, so keep it short (e.g. last 90 days). |
| URS-1708 | Payment details should be **encrypted** in the database, not only protected by access rules. | Should | Draft | **Suggestion.** See Section 5.4 for how this can still be $0. Open question 28. |
| URS-1709 | Payment details must be excluded from group exports unless the owner exports them, and must be erased with the account (URS-204). | Must | Draft | |
| URS-1710 | Payment details must never appear in notifications (push messages go through third-party servers) or in logs. | Must | Draft | The notification only says "Open the request". |

---

## 5. Ideas and open questions

A parking place for things that are not decided yet. Add freely; tidy up later.

### 5.1 Open questions for Vladimir

1. ~~**Platforms:**~~ Answered: both Android and iPhone (URS-002).
2. **Quick entry:** which feels best to you: a home-screen widget with category buttons, a long-press shortcut on the app icon, a notification-bar tile, or something else? (See Note A in 4.1.)
3. **Privacy between spouses:** in a family group, does every adult see every expense by default, or can someone keep some expenses private?
4. **Who can create categories and tags:** only admins, or every adult member?
5. **Children:** from what age should a child have their own login? Is a child's account always inside a family group?
6. ~~**Currency:**~~ Answered 2026-12-09 by the brother's message: several currencies are needed (rand, hryvnia, dollar). See URS-15xx and questions 24 and 26.
7. **Removing members:** when someone leaves a group, do their past expenses stay in the group?
8. **Business needs:** what does your brother's business actually want to track? Is it just expenses, or also income and invoices?
9. **Public repo:** the GitHub repo is currently public. Are you happy for this to be an open-source project, or should it be private?
10. ~~**Free vs. app stores:**~~ Answered: installable web app (PWA) for both phones, widget treated as known problem KP-01.
11. **Request permissions (URS-707, URS-708):** should new members be allowed to send requests by default, with the admin able to switch it off, or denied by default until the admin switches it on?
12. **Money requests and the books:** when a money request is marked "paid", should the app create income/expense records automatically (and for a child, count it as allowance), or stay a pure to-do list?
13. **Who sees requests:** are requests private between the two people, or can admins also see them? Can a request go to several people at once ("anyone in the family")?
14. **Finding friends:** how do you connect with a friend outside your groups: invite link, email, or a username? (SMS is not free, so it is excluded.) Can a friend who has no account yet be added by name only, as a private reminder?
15. **Confirming debts:** must the friend confirm a new debt before it counts, or does it show immediately and the friend can dispute it later?
16. **Repayment:** can either side record a repayment, and does the other have to confirm it? Can a debt be forgiven ("forget it")?
17. **Removing a friend:** what happens to unsettled debts if one person removes the other?
18. **Debts vs. your own expenses:** when you pay for a friend's lunch, is that also an expense in your own group's books, a debt only, or your choice? (Prevents double counting in reports.)
19. **Currency:** debts between friends may be in different currencies if their groups use different ones (URS-905). Is one currency per debt enough, chosen by whoever creates it?

**Added 2026-12-09 from the brother's message** (full context in [Section 7](#7-appendix-the-brothers-requirements)). Questions 20 to 30 are about what he asked for; 31 to 40 are things nobody mentioned yet.

20. **Account in quick entry:** must every entry have an account (URS-1402)? Suggestion: yes, but default to the last used one so quick entry stays at one extra tap at most.
21. **Transfer fee:** who pays the fee on a transfer, the sending account, the receiving account, or the user's choice? Is it always in the sending account's currency?
22. **Pockets:** are pockets only labels that split one balance (Capitec 5,000 = Tithe 500 + Car 1,500 + rest), or do they have their own goal and target amount? Can a pocket go negative?
23. **Personal vs shared accounts:** are accounts private to one person, shared with the whole group, or either (like "my salary account" and "family cash")? Who sees whose balance?
24. **Base currency:** one per user, one per group, or switchable on the screen? (URS-1503)
25. **Tags:** one tag per entry or several ("Car: Fuel + Service")? One-tag keeps quick entry and statistics simple.
26. **Exchange rates:** is a daily indicative market rate good enough (free), with the option to type the bank's real rate (URS-1506)? Do you need rates for a past date when you enter an old expense? See KP-04: this is where the free tier can limit us.
27. **Income categories:** the same list as expense categories, or separate (URS-506 suggests one list with a type)? Can one category be used for both?
28. **Payment details, encryption:** do you accept encryption in the app with a key the user holds (very safe, but a forgotten key means the details are lost), or only database access rules plus Supabase's default disk encryption (simpler, less safe)? See 5.4.
29. **Payment details, default visibility:** private until the owner shares them (suggested), or visible to the admins of the group by default? Which fields do your countries need (South Africa: bank, account number, branch code; Ukraine: IBAN)?
30. **Child allowance category:** is this a category the parent sees in their own list that links to the child's whole Child category (its tags and statistics)? Can the child see the parent's side? Does the child's allowance sit in a real account of the child?
31. **Recurring transactions:** salary, rent and subscriptions repeat (URS-1005). Should the app create them automatically, or only remind you to confirm? Salary day is often not the 1st: should a "month" be able to start on another day?
32. **Budgets and limits:** the brother only listed tracking. Should income and spending be compared to a plan per month (URS-406, URS-505)? Is this part of the first version?
33. **Debts and accounts:** when you repay a friend (URS-1306), does the money leave one of your accounts as a transfer-like entry (not an expense), and does a loan you take in show as money in without being income?
34. **Cash:** is "Cash" simply an account? Putting cash in the bank or drawing it out would then be a transfer with a possible fee, which fits the brother's Capitec example.
35. **Export and backup:** should exports (URS-205) include accounts, transfers, tags and exchange rates? Which format (CSV is free and easy)?
36. **Language:** the brother writes in Ukrainian, you in English. Should the app screens be available in both English and Ukrainian from the start (URS-004)?
37. **Offline and two phones:** if the same account is edited offline on two phones, balances must still add up (URS-106). Is "last change wins" acceptable, with a visible history?
38. **Deleting and editing:** can a transfer or an adjustment be edited or deleted later? (Both change balances, so the app would recompute.) Who may do it in a shared account?
39. **Overdraft and credit cards:** may an account have a negative balance (credit card, loan)? Should there be an account type for that?
40. **Splitting an entry:** one shop receipt with groceries and cleaning products in two categories (listed in 5.2). Is this needed in the first version?
41. **Child's own budget structure:** proposal: a parent creates a **Child** category linked to the child member (URS-601). The child's own kinds of spending (Toys, Sweets, Games) are **tags** inside it, and the allowance is income into that category. The parent sees the whole category. Is that enough, or should a child have **several categories of their own** (e.g. Savings, Spending)? Alternative: give each child a small private group of their own that the parent can view. Also: is there a default "General" category for quick entry when none is chosen (URS-403)?
42. **Part visibility inside a category:** visibility is set per category (URS-405), not per tag. Is that enough? Example: a child sees only their Child category but not the parent's Car category. Should tags ever be hidden from some members inside a visible category?

### 5.2 Ideas not yet requirements

- Split an expense between two categories or tags.
- "Who owes whom" between several people at once (split bills in a group, not only one-to-one friend debts, which are URS-13xx).
- Scan a receipt photo and fill in the amount automatically.
- Gamification for children (badges for saving, streaks).
- Shared shopping list connected to the Groceries category.
- Smartwatch quick entry.
- Web version for looking at reports on a bigger screen.
- Savings goals with a target amount and progress for pockets (URS-1408).
- Quick "pay back" button that turns a money request into a transfer between accounts.
- Show payment details as a QR code (only where the bank supports it; some countries do, check the free option).
- Rules that file entries automatically (e.g. text "PICK N PAY" always goes to Groceries).
- Year overview and "where did my month go" summary.

### 5.3 Known problems

Problems we already know we will run into. Keep them visible so nobody is surprised later.

| ID | Problem | Affects | Plan |
|---|---|---|---|
| KP-01 | **No real home-screen widget.** A PWA can't draw a widget on the home or lock screen, so "add an expense without opening the app" can't be done exactly as imagined. | URS-101, URS-102 | Get as close as possible: (1) the app icon opens straight on the "Add expense" screen; (2) Android long-press shortcuts on the icon ("Add expense", "View group"); (3) on iPhone, a Shortcuts-app button on the home screen or the Action button that opens the add-expense page. Revisit real widgets only if money for app stores ever becomes available. |
| KP-02 | **iPhone notifications are weaker.** Web push on iPhone needs iOS 16.4+, the app must be added to the home screen first, and delivery is less reliable than on Android. | URS-703, URS-801, URS-804, URS-805 | Also show an in-app activity feed so no notification is missed. |
| KP-03 | **Free-tier limits.** The free database pauses after 7 days without activity and has size and traffic limits. | URS-005, URS-006 | Daily keep-alive job and weekly backup with GitHub Actions. Never add a credit card. Details in [FREE-STACK.md](FREE-STACK.md). |
| KP-04 | **Free exchange-rate data has gaps and limits.** Free rate services differ in which currencies they cover (some European-bank based ones do not list UAH), how often they update (usually once a day) and whether they keep history. Some require a link back to them, and limits can change. | URS-1502, URS-1504, URS-1505, URS-1506 | Pick the source in the stack research (candidates: ExchangeRate-API's free "open" endpoint, Frankfurter; **check that ZAR and UAH are covered first**). Fetch once a day with a scheduled job, store the rates in our own database so users never call the rate service directly, keep the last known rate for offline use, and allow a manual rate override. Details in [FREE-STACK.md](FREE-STACK.md). |
| KP-05 | **Saved payment details are sensitive and the free stack has no vault.** Encrypting them means key handling we must build ourselves, and a forgotten key can mean lost details. | URS-1701 to URS-1710 | Store only low-risk fields, never card data, keep private by default, use row-level security plus optional app-side encryption. See 5.4. |

### 5.4 Saving payment details: security and privacy review

What Vladimir asked: save bank/account details in the profile so that, for example, a parent who receives a money request can see how to pay the child. This is a good, small feature, but it is the most sensitive data in the app, so here is the honest picture.

**What is safe to store (like a business card)**
- Account holder name, bank name, account number or IBAN, branch/sort code, SWIFT/BIC, a payment reference. With these, other people can **send** money to you. They cannot take money out. Many people share them in chats already.
- Still personal data: someone who knows your name and account number can learn where you bank, and may use it for scams (fake "payment failed" messages). So we limit who can see it.

**What we must never store**
- Card numbers, expiry dates and CVV codes (storing these also brings strict PCI-DSS rules); PINs; online-banking usernames or passwords; one-time codes; security questions. URS-1702 makes this a hard rule and the form should block card-like numbers.

**Who can see it**
- Private by default. The owner picks who may view each entry: specific members or a whole group (URS-1703). Admins do not automatically see it (open question 29). Friends (URS-13xx) see it only if the owner shares it with them. Never shown in notifications (URS-1710).

**How it is protected, and what it costs ($0 check)**
1. **Supabase row-level security (RLS):** the database itself refuses to give a row to anyone who is not the owner or on the owner's "allowed" list. Free, already in the stack ([FREE-STACK.md](FREE-STACK.md)). This is the main protection.
2. **Transport encryption (HTTPS) and storage encryption at rest:** provided by the hosting services at no cost (URS-903).
3. **Optional extra, app-side encryption (URS-1708):** the details are scrambled in the user's phone before they are saved, using the free Web Crypto feature built into browsers, so even the database owner cannot read them. Trade-off: the key must be shared with the people allowed to see the entry, which is complex, and if the owner loses the key the entry is lost. Free, but real work. Recommendation: **ship version one with RLS + HTTPS + hiding by default, and design the table so encryption can be added later.**
4. **Audit log (URS-1707):** shows the owner who viewed or copied the entry. Free, small.
5. **Backups:** the weekly backup (FREE-STACK.md) will contain these details. Keep the backup private and, if possible, exclude or encrypt this table.

**Other risks to remember**
- A shared or stolen phone: the PIN/biometric lock (URS-904) matters more once payment details are in the app. Consider moving URS-904 from Could to Should.
- Children (URS-902, URS-1705): a parent should control whether a child can save details at all.
- Law: bank details are personal data under privacy laws such as GDPR and South Africa's POPIA, so deletion on request (URS-204, URS-1709) is required.
- Wrong or outdated details: show "last updated" on each entry, so a parent knows it is current.

---

## 6. Change log

| Date | Version | Change | By |
|---|---|---|---|
| 2026-12-08 | 0.1 | First draft from Vladimir's initial idea. | Claude |
| 2026-12-08 | 0.2 | Zero-cost requirements (URS-005, URS-006). Decision: both Android and iPhone via PWA. Added Known problems (5.3). | Claude |
| 2026-12-09 | 0.3 | Added three features from Vladimir: money request and expense request (URS-12xx, permissions URS-707/708, notifications URS-804), and friends and debt tracker (URS-13xx, URS-805). New glossary terms and open questions 11 to 19. | Claude |
| 2026-12-09 | 0.4 | Added the brother's requirements (see Appendix, Section 7): accounts, transfers with fees, opening balances, adjustments, pockets (URS-14xx); multi-currency and exchange rates (URS-15xx); tags and statistics (URS-16xx); income categories, colours, special categories (URS-506 to URS-510); saved payment details (URS-17xx) with a security review (5.4). URS-905 and URS-1006 changed. New known problems KP-04 and KP-05, open questions 20 to 40. | Claude |
| 2026-12-09 | 0.5 | New structure from Vladimir and his brother: **Group → Category → Tag**. The "subgroup" level is dropped; what was a subgroup (Child, Car, House) is now a category, and tags sit inside categories. Changed glossary, URS-104, 308, 401 to 406, 503, 505, 508, 601, 703, 803, 1001, 1002, 1101, 1615, open questions 4 and 30; new open questions 41 and 42. IDs unchanged. | Claude |

---

## 7. Appendix: the brother's requirements

Received 2026-12-09, in Ukrainian, forwarded by Vladimir. This appendix keeps the **original text**, an **English translation** and a **mapping to URS IDs**, so nothing he said is lost.

> **Spelling note:** the brother wrote "панд" in "витрати і пандах і в гривнях". Vladimir confirmed he meant **rand** (South African rand, currency code **ZAR**, he wrote "R" for Capitec). We treat it as ZAR everywhere. "Приват" = Privat(Bank), Ukrainian bank, hryvnia (UAH). "Капітек" = Capitec, South African bank. "FNB" = First National Bank, South African bank. "Payoneer" = online payment balance in USD. "Грн" = hryvnia.

His own opening line: the mandatory functions have to be done well, and they need to be talked through. The wording below reads as a conversation with Vladimir, so a few names appear (Dasha, Joan, Vova).

### 7.1 English translation

**But especially then the mandatory functions must be done well. This needs to be discussed.**

**Income (money in)**
- Categories. Make it possible to add your own categories (like: Joan's salary, Vova's salary).
- Different accounts that money arrives in (like: my salary comes to Capitec, yours to FNB).
- Different currencies (say, at my parents' I spend in rand and in hryvnia). We need to get live currency exchange data from somewhere.

**Expenses**
- Categories, make them custom.
- Have special categories (the thing we talked about: *child allowance*, where if you open it you can see the child's categories and statistics).
- I think it would be cool to add tags to each category (say you have a category Car, then you can add specific tags: car wash, fuel, service).

**Accounts**
- When you start using the app you should be able to simply add money **without it counting as income**. Like part of the setup at the start.
- Transfer from one account to another (it must not be a separate category, because it is neither an expense nor income, it is the same money, I just sent it to Dasha). Say I have these accounts: Privat (UAH), Capitec (R), Payoneer ($) and cash (just counting cash). Here is the thing: at Capitec you sometimes pay a fee when you put cash into the account. And the same often happens when you send from one bank to another. It would be cool if part of the money transfer was to write how much fee you paid (and that this then automatically goes into the expense category "Fees").
- Accounts have their own: name, description and currency. I think it would be cool to also have a function to add savings folders to accounts. Say I have these accounts: Privat (UAH), Capitec (R), Payoneer ($) and cash. But at Capitec you have the main account and savings: tithe, car, savings. It would be cool if you could see this clearly, and not have it all count as just money on Capitec.
- Account correction. To adjust it and make it match what is real (because you can forget to enter something and then it looks wrong and is hard to fix later, or the app just had a brain fart and calculated wrong). So just fix it, **without it being a separate entry in expenses or income**.

**Then**, it would be cool to look at statistics (as always, make a donut chart, each category its own colour, which the user picks when creating the category). And I think you could also make a separate statistic where you tap a category and see how much each tag spent. (Like: category "Groceries", tags: "food", "treats", "alcohol", etc. Then you can see and compare how the months look and what the difference is in the "Groceries" category specifically, and conclude: oh, I need to buy fewer treats, for example.)

That's roughly it. **What did I forget?**

### 7.2 Original text (Ukrainian)

<details>
<summary>Show original</summary>

Але особливо тоді треба гарно зробити обовʼязкові функції. Це треба проговорити.

Дохід (money in)
- категорії, зробити так щоб можна було добавити свої власні категорії (тіпа: зп Йоана, зп Вови)
- різні рахунки на які приходять гроші (типу моя зп прийде на Капітек, твоя на FNB)
- різні валюти ( скажімо у батьків я витрати і пандах і в гривнях) треба десь доставати активні дані обміну валют

Витрати:
- категорії, зробити власні
- мати особливі категорії (про те що ми говорили: child allowance, де якщо ти її відкриваєш ти можеш побачити категорії дитини і статистику)
- думаю прікольно до кожної категорії добавити теги (тіпа скажімо в тебе є категорія Машина тоді ти можеш добавити конкретний тег: мийка, паливо, сервіс)

Рахунки:
- треба могти коли починаєш на прілажусі просто добавити гроші без того щоб воно рахувалося як дохід. Поняв типу як частина налаштування на початку.
- перенесення з одного рахунку на інший (це немає бути окремою категорією, бо це не витрата і не дохід, це ті ж самі гроші просто там я - Даші переслав) Скажімо в мене є такі рахунки: Приват (грн), Капітек (R), Payoneer ($) і кеш (типу просто рахувати налік). Тут момент, в капітеці буває так що ти платиш комісію, коли ти ставиш кеш на рахунок. І так само часто коли ти з одного банку в інший платиш. Було б прікольно щоб частиною перенесення грошей було те, щоб написати скільки ти заплатив комісію (і щоб це потім автоматично йшло в категорію витрат «комісії»).
- рахунки мають свої: назви, опис і валюту. Думаю прікольно було мати теж якусь функцію добавляти в сейвінгз папочки до рахунків. Скажімо в мене є такі рахунки: Приват (грн), Капітек (R), Payoneer ($) і кеш (типу просто рахувати налік). Але в капітеці ти ж маєш основний рахунок і savings: десятина, машина, збереження. Було б прікольно якби ти би міг би це споглядати чітко. А не просто щоб це все рахувалися як гроші на Капітек.
- коригування рахунку. Щоб підправити і зробити схоже на те що є (бо можна забути щось ввести і тоді виглядає неправильно і важко виправити вже), чи просто прілажуха отримала brain fart і підрахувала неправильно. То просто виправити без того щоб це був як окремий entry в витратах чи доходах.

Потім, якось прікольно щоб можна було дивитися статистику (як завжди діаграму бублик зробити - кожна категорія свій колір, який юзер обирає коли створює категорію). І думаю можна тоді теж зробити якусь окрему статистику де ти можеш нажати на категорію і побачити скільки який тег витратив. (Тіпа: категорія «продукти», теги: «на їжу», «смаколики», «алкоголь» ітд. І тоді ти можеш бачити і зрівняти як виглядають місяці і яка різниця саме в категорії «продукти» і такий зробити висновок: ой треба менше смаколиків купувати, наприклад)

Якось так. Що я забув?

</details>

### 7.3 Mapping to the URS

"New" means it was missing from the URS before 2026-12-09 and has been added. "Existing" means the URS already covered it, possibly extended.

| # | What the brother asked | URS IDs | Status |
|---|---|---|---|
| 1 | Custom **income** categories (e.g. "Salary Joan") | URS-506, URS-502, URS-1006 (raised to Must) | New |
| 2 | Several **accounts** money arrives in (Capitec, FNB) | URS-1401, URS-1402 | New |
| 3 | Several **currencies** (rand, hryvnia, dollar) | URS-1501 to URS-1508, URS-905 (changed) | New |
| 4 | Live **exchange-rate data** from somewhere | URS-1504, URS-1505, KP-04, [FREE-STACK.md](FREE-STACK.md) | New |
| 5 | Custom **expense** categories | URS-502 | Existing |
| 6 | **Special categories** (child allowance, opens child's categories and stats) | URS-508, linked to URS-601 to URS-605 | New |
| 7 | **Tags** inside categories (Car: car wash, fuel, service) | URS-1601 to URS-1603 | New |
| 8 | Add starting money **without counting as income** | URS-1403 | New |
| 9 | **Transfer** between accounts, not an expense or income | URS-1404, URS-1406, URS-1614 | New |
| 10 | **Fee** on a transfer, auto-recorded in expense category "Fees" | URS-1405, URS-509 | New |
| 11 | Accounts with **name, description, currency** | URS-1401 | New |
| 12 | **Pockets** (savings folders) inside an account, seen clearly | URS-1408, URS-1409 | New |
| 13 | **Correct an account balance** without a fake income/expense | URS-1407 | New |
| 14 | **Donut chart**, colour per category chosen by the user | URS-1611, URS-507, URS-1003, URS-504 | New (extends existing) |
| 15 | **Drill into a category** to see spending per tag | URS-1612 | New |
| 16 | **Compare months** for a category and its tags | URS-1613 | New |
| 17 | "What did I forget?" | Open questions 31 to 40 in [5.1](#51-open-questions-for-vladimir) | Answered with questions |

Vladimir's extra idea from the same message, saving bank/account details so a parent can see how to pay a child who sent a money request, is URS-1701 to URS-1710, with a security review in [Section 5.4](#54-saving-payment-details-security-and-privacy-review).
