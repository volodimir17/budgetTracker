# Free Stack Plan

**Rule for this project:** everything must cost $0. That means no hosting bills, no database bills, no domain, no paid push service, and no app store fees, while still letting other people use the app.

Limits below were checked on 2026-12-08. Free tiers change, so re-check the linked pages before relying on a number.

## TL;DR

| Layer | Recommendation | Fallback |
|---|---|---|
| App type | **PWA** (installable web app) | Android APK wrapped with Capacitor, shared outside the Play Store |
| Frontend hosting | **Cloudflare Pages** (`*.pages.dev` address) | GitHub Pages |
| Backend + database | **Supabase** (Postgres) | Firebase Spark (Firestore) |
| Login | **Supabase Auth** (email magic link, Google) | Firebase Auth |
| Permissions (groups, admins, categories) | **Postgres Row Level Security** in Supabase | Firestore security rules |
| Push notifications | **Web Push** (standard browser push, VAPID keys) sent from a Supabase Edge Function | Firebase Cloud Messaging |
| CI and scheduled jobs | **GitHub Actions** (free for public repos) | Cloudflare Pages builds |

**Total cost: $0.** No credit card is needed for any of the recommended pieces.

## 1. App type: PWA vs native vs cross-platform

The key feature is fast expense entry from the phone's home screen.

| Option | Cost to get it to other people | Home screen quick entry | Notifications |
|---|---|---|---|
| **PWA** (website you can "install") | $0. Share a link. | App icon on home screen that opens straight into "Add expense". On Android, long-press the icon for shortcuts. | Android: works well. iOS 16.4+: works only after "Add to Home Screen", and is less reliable. |
| Native iOS (Swift) | App Store needs a paid Apple Developer account ($99/year). Not free. | Real widgets | Reliable |
| Native Android (Kotlin) | Play Store has a one-time $25 fee. Free path: share the APK file directly. | Real widgets | Reliable |
| Cross-platform (Flutter, React Native, Capacitor) | Same store costs as native | Widgets need native code per platform | Reliable |

**Why PWA wins here:**

- It is the only option that reaches **both** Android and iPhone users for $0.
- One codebase, written in normal web tech (HTML/CSS/TypeScript), which is the easiest to learn.
- You can deploy a fix in minutes with no store review.

**What you give up:** a PWA cannot draw a real home screen or lock screen **widget**. The closest free substitutes are:

- An app icon that opens directly on the "Add expense" form (manifest `start_url`), so entry is one tap away.
- Android app shortcuts (long-press the icon: "Add expense", "View group").
- iPhone: the built-in **Shortcuts** app can open a URL, and that shortcut can be put on the home screen or triggered from the Action Button. Free, no App Store needed.

**About sideloading Android APKs:** Google is rolling out "developer verification" for apps installed outside the Play Store. It starts in a few countries on 2026-09-30 and goes global in 2027. There is a **free "limited distribution" account** for students and hobbyists (no fee, no ID, up to 20 devices). That makes an APK fine for friends and family, but not for a large public audience. This is why the APK is the fallback, not the main plan.

## 2. Backend and database: Supabase

Supabase gives you a Postgres database, login, file storage, realtime updates and small server functions in one free project.

**Free plan limits** ([pricing](https://supabase.com/pricing)):

- 500 MB database. Budget entries are tiny, so this is tens of thousands of users' worth of expenses.
- 50,000 monthly active users for login.
- 5 GB data transfer (egress) per month.
- 1 GB file storage (for receipts, if ever added).
- 500,000 Edge Function calls per month.
- 2 active projects.

**Why Supabase for this app:** groups, admins, categories and per-member permissions are naturally **relational data** (tables that point at each other). Postgres handles this well, and **Row Level Security (RLS)** lets the database itself refuse to show a user expenses from a group they are not in. That means the permission rules live in one place and the app cannot accidentally leak data.

A rough data model, to be designed properly later:

```
users            (from Supabase Auth)
groups           id, name, type (family | business | other)
group_members    group_id, user_id, role (admin | member | viewer), can_add, can_edit, can_delete
expenses         id, group_id, created_by, amount, currency, category_id, tag_id (optional), note, spent_at
push_subscriptions user_id, endpoint, keys
accounts         id, owner_id/group_id, name, description, currency, type (bank | cash | online), archived
pockets          id, account_id, name
entries          id, account_id, kind (income | expense | transfer_out | transfer_in | opening | adjustment), amount (whole cents), currency, rate_used, category_id, tag_id, linked_entry_id (transfers), created_by
categories       id, group_id, name, type (income | expense), colour, special (child_allowance | fees | none), linked_member_id (for the Child category)
tags             id, category_id, name
exchange_rates   date, base, currency, rate   (filled by a daily job)
payment_details  id, owner_id, label, bank, holder, account_no (maybe encrypted), reference, visible_to (list)
```

*Sketch only, added 2026-12-09 from the brother's requirements. Transfers are two linked entries so the total never changes; statistics ignore every kind except income and expense.*

**Risks:**

- **Pausing.** A free project is paused after **7 days with no activity**. Data is kept, and you can resume it from the dashboard for up to a year ([docs](https://supabase.com/docs/guides/platform/free-project-pausing)). Real users keep it awake. Before you have users, a free GitHub Actions job that calls the API once a day prevents pausing.
- **Hitting limits.** Supabase does not charge you on the Free plan. If a limit is exceeded you get warnings, and continued overuse can restrict the project. You will not get a surprise bill, because there is no card on file.
- **No automatic backups you can download on Free.** Add a GitHub Actions job that runs `pg_dump` weekly and keeps the file as a private artifact, or simply export to CSV.

## 3. Authentication: Supabase Auth

- Included free (50,000 monthly users).
- Use **email magic links** and **Sign in with Google**. Both are free.
- **Avoid SMS/phone login.** Sending SMS costs money with every provider.
- Supabase's built-in email sender is rate limited and meant for testing. If many people sign up, connect a free SMTP account (for example Brevo's or Resend's free tier). Google sign-in avoids email entirely.

## 4. Push notifications: Web Push

"Notify group members when someone adds an expense."

- **Web Push** is a browser standard. You generate a pair of VAPID keys once, and the browser vendors (Google, Apple, Mozilla) deliver the messages **for free**. There is no third-party push service to pay for.
- Flow: user taps "Turn on notifications" → browser gives a subscription → save it in `push_subscriptions` → when an expense row is inserted, a **database webhook** calls a **Supabase Edge Function** → the function sends the push to the other group members.
- **iPhone caveats** ([WebKit](https://webkit.org/?p=13878)): needs iOS 16.4 or newer, and the user must first "Add to Home Screen". Permission must be asked from a button tap. Delivery is less dependable than on Android, so the app should also show an in-app activity feed so nothing is missed.

## 5. Hosting the frontend: Cloudflare Pages

- Free, with no bandwidth bill ([limits](https://developers.cloudflare.com/pages/platform/limits/)): 500 builds per month, 20,000 files per site.
- Your app gets a free address like `budgettracker.pages.dev` with HTTPS (HTTPS is required for PWAs and push). **No domain purchase needed.**
- Connect the GitHub repo and every push to `main` deploys automatically. Every pull request gets its own preview link.
- Fallback: GitHub Pages (also free, at `volodimir17.github.io/budgetTracker`).

## 6. CI: GitHub Actions

- The repo is **public**, and GitHub Actions minutes are **free and unlimited for public repositories** ([GitHub changelog](https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/)).
- Use it for: running tests and lint on every pull request, the daily "keep Supabase awake" ping, and the weekly database backup.
- If the repo is ever made private, the free account still includes a monthly allowance of minutes, which is plenty for this project.
- **Never commit secrets.** Store Supabase service keys and VAPID private keys in GitHub repository secrets. The public "anon" key is designed to be public and is safe in the frontend, as long as Row Level Security is on.

## 7. Fallback plan: Firebase (Spark plan)

Use this if Supabase removes or shrinks its free tier.

**Spark limits** ([pricing](https://firebase.google.com/pricing)): Firestore 1 GiB stored, 50K reads and 20K writes per day; Auth 50K monthly users; Cloud Messaging free; Hosting 10 GB storage and 360 MB/day transfer.

**Trade-offs:**

- Firestore is a document database, not tables. Groups and permissions are doable with security rules, but harder to get right than SQL.
- **Cloud Functions are not available on the free Spark plan.** You would need somewhere else to send notifications, for example a free Cloudflare Worker (100,000 requests per day).
- Daily read limits are easy to hit with careless queries. When hit, the app stops reading until the next day.
- Upgrading Firebase requires a credit card, which breaks the $0 rule.

A third, more hands-on option is **Cloudflare Workers + D1** (SQLite: 5 GB, 5 million row reads and 100,000 row writes per day free). Since 2026-09-01, queries fail when a daily limit is reached until midnight UTC ([changelog](https://developers.cloudflare.com/changelog/post/2026-09-01-d1-free-tier-limit-enforcement/)). You would have to build login yourself, so it is not recommended while learning.

## 7b. Exchange rates and saved payment details (added 2026-12-09)

**Exchange rates (URS-15xx, KP-04)**
- The app must **not** call a rate service from every phone: free services limit requests per IP or per key, and a key in the frontend would be public.
- Plan: **one scheduled job per day** (GitHub Actions cron or a Supabase scheduled Edge Function, both free) fetches the rates and writes them into an `exchange_rates` table. Phones read from our own database, so there is one external call a day and rates also work offline from the last copy.
- Candidate free sources, with the checks still to do: **ExchangeRate-API open endpoint** (no key, daily update, about 160 currencies, asks for attribution) and **Frankfurter** (European Central Bank data, no key, but a shorter currency list (roughly 30, to verify); **it may not list UAH**). Check that **ZAR and UAH** are both available and re-read the current terms before choosing. See [Frankfurter](https://frankfurter.dev/) and [ExchangeRate-API free docs](https://exchangerate-api.com/docs/free).
- Rates are market rates, not bank rates, so the user can type the real rate on an entry (URS-1506). Past-date rates only if the source keeps history; otherwise we store the rate ourselves from the day we start collecting, and use the rate saved on each entry.
- Fallback if every free source is poor: let the user type their own rates per currency pair. Still $0.

**Saved payment details (URS-17xx)**
- Free with what we already use: Postgres row-level security (owner plus allowed viewers only), HTTPS, and encryption at rest provided by the host. Optional app-side encryption uses the browser's built-in Web Crypto, also free. Full review in [URS.md, 5.4](URS.md#54-saving-payment-details-security-and-privacy-review).
- No card data, ever. This also keeps us out of payment-card rules that would cost money to follow.
- Payment details must not go into push notification text, logs, or the weekly backup file unless that backup is kept private.

## 8. How to stay free and safe from free-tier changes

1. **Never add a credit card** to Supabase, Cloudflare or Firebase. Without one, the worst case is that the service stops, not that you get billed.
2. **Keep the backend swappable.** Put all database calls in one folder (for example `src/data/`) so moving to Firebase or another host later changes one layer, not the whole app.
3. **Keep backups** in your own hands (weekly `pg_dump` via GitHub Actions).
4. **Use standard tech** (Postgres, Web Push, plain web PWA). Standards outlive any one company's free tier.
5. **Watch the dashboards** monthly for database size and egress.

## Things that would cost money (avoid)

- Apple Developer Program ($99/year), needed for the iOS App Store and native iOS widgets.
- Google Play Console ($25 one time).
- A custom domain name (about $10/year). The free `*.pages.dev` address works fine.
- SMS login or SMS notifications.
- Upgrading any service to a paid plan.

## Known problems we accept

| Problem | Why it happens | What we do about it |
|---|---|---|
| **No real home screen or lock screen widget** | Widgets need a native app. Native iOS needs the paid Apple Developer account, so it breaks the $0 rule. | Get as close as we can: an icon that opens straight on "Add expense", Android long-press shortcuts, and an iPhone Shortcuts button on the home screen or Action Button. Revisit if a free way appears. |
| **iPhone notifications are less reliable** | Apple only allows web push after "Add to Home Screen", and may drop subscriptions. | Show an install guide on iPhone, and keep an in-app activity feed so nothing is missed. |
| **Supabase pauses after 7 idle days** | Free tier rule. | Daily keep-alive ping from GitHub Actions. |
| **Free tiers can change or disappear** | We don't control the providers. | No credit card anywhere, own backups, and a swappable data layer (section 8). |

## Suggested next steps

0. **Read this file first** before starting any new feature, and check that the feature can be built within the $0 rule.
1. Create a free Supabase project and a free Cloudflare account (no card).
2. Scaffold the PWA (React + Vite + TypeScript is a common, well-documented choice for learners).
3. Design the database tables and Row Level Security rules for groups, categories and roles.
4. Add a GitHub Actions workflow for tests, the daily keep-alive ping and backups.
5. Add Web Push once the basic "add expense" flow works.
