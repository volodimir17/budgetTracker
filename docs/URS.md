# User Requirements Specification (URS)

**Project:** Budget Tracker (working name)
**Owner:** Vladimir
**Document status:** Draft v0.3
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
| **Admin** | A member of a group who manages it: invites members, sets permissions, creates subgroups. A group has at least one admin. |
| **Member** | Any user who belongs to a group. |
| **Subgroup** | A part of a group's budget with its own purpose, such as Child, Car or House. Some subgroup types have special features (e.g. the Child subgroup). |
| **Category** | What money was spent on, such as Groceries, Fuel or Toys. Categories can be built-in or custom. |
| **Expense** | One record of money spent: amount, date, category, subgroup and who added it. |
| **Income** | One record of money received, such as salary or a child's allowance. |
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
| URS-004 | The app should be usable in more than one language. | Could | Draft | **Suggestion.** Cheap to plan for now, expensive to add later. |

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
| URS-104 | Quick entry should let the user choose which group/subgroup the expense goes to, defaulting to the last one used. | Should | Draft | Important once a user is in several groups. |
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
| URS-308 | A group should have a type (Family, Business, Other) that switches on suitable default subgroups and categories. | Could | Draft | Makes setup faster. |

### 4.4 Subgroups (`URS-4xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-401 | An admin must be able to create subgroups inside a group (e.g. Child, Car, House). | Must | Draft | |
| URS-402 | The app must offer built-in subgroup templates (e.g. Child, Car, House, Pets) and also allow custom subgroups. | Must | Draft | |
| URS-403 | Each expense must belong to one group and may belong to one subgroup. | Must | Draft | Open question: can an expense have no subgroup ("General")? |
| URS-404 | Some subgroup types must be able to offer special features (e.g. Child, see `URS-6xx`). | Must | Draft | Design the system so new special types can be added later. |
| URS-405 | An admin should be able to control which members can see or use each subgroup. | Should | Draft | E.g. a child only sees their own subgroup. |
| URS-406 | A user should be able to set a spending limit (budget) per subgroup per month. | Should | Draft | **Suggestion.** It's a budget app, so planned vs actual is a core feature. |

### 4.5 Categories (`URS-5xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-501 | The app must provide built-in categories (e.g. Groceries, Transport, Bills, Eating out, Health, Entertainment). | Must | Draft | |
| URS-502 | A user/admin must be able to create, rename and hide custom categories. | Must | Draft | Open question: who may create categories in a group, only admins or everyone? |
| URS-503 | A subgroup should be able to have its own category list (e.g. Car: Fuel, Insurance, Service). | Should | Draft | Matches your "subgroup, then category in the subgroup". |
| URS-504 | Categories should have an icon and colour so they are quick to recognise in quick entry. | Should | Draft | |
| URS-505 | A user should be able to set a monthly limit per category. | Could | Draft | **Suggestion.** |

### 4.6 Child and allowance (`URS-6xx`)

Your feature (3): teach children to budget.

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-601 | An admin must be able to create a Child subgroup linked to a child member. | Must | Draft | |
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
| URS-703 | **Notify:** an admin must be able to ask to be notified every time an expense is added, for a chosen category, subgroup or member. | Must | Draft | See also `URS-8xx`. |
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
| URS-803 | The app should warn when a subgroup or category is close to its limit (e.g. 80%). | Could | Draft | **Suggestion.** Depends on URS-406 / URS-505. |
| URS-804 | The recipient of a money request or expense request must be notified when it is sent, and the sender must be notified when it is answered. | Must | Draft | Added 2026-12-09. Uses the same free web push as URS-801; see KP-02 for iPhone limits, so also show requests in the in-app feed. |
| URS-805 | A user must be notified when a friend records, changes or settles a debt with them (URS-1303 to URS-1306). | Should | Draft | Added 2026-12-09. |

### 4.9 Privacy, security and data (`URS-9xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-901 | Users must only see data from groups they belong to, and only what their permissions allow. | Must | Draft | |
| URS-902 | Children's data must be collected only with a parent's consent and kept to the minimum needed. | Must | Draft | **Suggestion.** Laws like GDPR (EU) and COPPA (US) have special rules for children. Check which apply to you. |
| URS-903 | Data must be sent over encrypted connections and stored securely. | Must | Draft | Most hosting services do this by default. |
| URS-904 | The app should let the user lock it with a PIN or fingerprint/face. | Could | Draft | **Suggestion.** Phones get shared with kids. |
| URS-905 | The app must support the currency the group uses, and amounts must be stored exactly (no rounding errors). | Must | Draft | **Suggestion.** Open question: one currency per group, or several? |

### 4.10 Reports and overview (`URS-10xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1001 | A user must be able to see a list of expenses, filterable by group, subgroup, category, member and date. | Must | Draft | |
| URS-1002 | A user must see totals per month per category and subgroup. | Must | Draft | |
| URS-1003 | A user should see simple charts (e.g. spending by category this month). | Should | Draft | |
| URS-1004 | A user must be able to edit or delete an expense they added. | Must | Draft | Open question: can admins edit other people's expenses? |
| URS-1005 | A user should be able to record recurring expenses (rent, subscriptions). | Should | Draft | **Suggestion.** |
| URS-1006 | A user should be able to record income, not only expenses. | Should | Draft | **Suggestion.** Needed anyway for allowance (URS-602). |

### 4.11 Business groups (`URS-11xx`)

| ID | Requirement | Priority | Status | Notes |
|---|---|---|---|---|
| URS-1101 | A business group must work with the same groups, subgroups, categories and permissions as a family group. | Must | Draft | Keeps the design simple: business is just another group type. |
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

---

## 5. Ideas and open questions

A parking place for things that are not decided yet. Add freely; tidy up later.

### 5.1 Open questions for Vladimir

1. ~~**Platforms:**~~ Answered: both Android and iPhone (URS-002).
2. **Quick entry:** which feels best to you: a home-screen widget with category buttons, a long-press shortcut on the app icon, a notification-bar tile, or something else? (See Note A in 4.1.)
3. **Privacy between spouses:** in a family group, does every adult see every expense by default, or can someone keep some expenses private?
4. **Who can create categories and subgroups:** only admins, or every adult member?
5. **Children:** from what age should a child have their own login? Is a child's account always inside a family group?
6. **Currency:** one currency per group is simplest. Do you need several (e.g. travel)?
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

### 5.2 Ideas not yet requirements

- Split an expense between two subgroups or categories.
- "Who owes whom" between several people at once (split bills in a group, not only one-to-one friend debts, which are URS-13xx).
- Scan a receipt photo and fill in the amount automatically.
- Gamification for children (badges for saving, streaks).
- Shared shopping list connected to the Groceries category.
- Smartwatch quick entry.
- Web version for looking at reports on a bigger screen.

### 5.3 Known problems

Problems we already know we will run into. Keep them visible so nobody is surprised later.

| ID | Problem | Affects | Plan |
|---|---|---|---|
| KP-01 | **No real home-screen widget.** A PWA can't draw a widget on the home or lock screen, so "add an expense without opening the app" can't be done exactly as imagined. | URS-101, URS-102 | Get as close as possible: (1) the app icon opens straight on the "Add expense" screen; (2) Android long-press shortcuts on the icon ("Add expense", "View group"); (3) on iPhone, a Shortcuts-app button on the home screen or the Action button that opens the add-expense page. Revisit real widgets only if money for app stores ever becomes available. |
| KP-02 | **iPhone notifications are weaker.** Web push on iPhone needs iOS 16.4+, the app must be added to the home screen first, and delivery is less reliable than on Android. | URS-703, URS-801, URS-804, URS-805 | Also show an in-app activity feed so no notification is missed. |
| KP-03 | **Free-tier limits.** The free database pauses after 7 days without activity and has size and traffic limits. | URS-005, URS-006 | Daily keep-alive job and weekly backup with GitHub Actions. Never add a credit card. Details in [FREE-STACK.md](FREE-STACK.md). |

---

## 6. Change log

| Date | Version | Change | By |
|---|---|---|---|
| 2026-12-08 | 0.1 | First draft from Vladimir's initial idea. | Claude |
| 2026-12-08 | 0.2 | Zero-cost requirements (URS-005, URS-006). Decision: both Android and iPhone via PWA. Added Known problems (5.3). | Claude |
| 2026-12-09 | 0.3 | Added three features from Vladimir: money request and expense request (URS-12xx, permissions URS-707/708, notifications URS-804), and friends and debt tracker (URS-13xx, URS-805). New glossary terms and open questions 11 to 19. | Claude |
