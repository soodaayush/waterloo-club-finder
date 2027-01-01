# Waterloo Club & Design Team Finder

![Waterloo Club Finder homepage](public/readme-screenshot.png)

One place to check application status across UWaterloo clubs and design
teams, instead of Instagram, Discord, and a dozen scattered websites.

## How it works

There's no database and no admin panel. Every club/design team is a JSON
file in [`data/orgs/`](data/orgs), validated against the schema in
[`data/schema.ts`](data/schema.ts). The Next.js site reads these files at
build time and statically generates every page.

- **Updates happen via GitHub pull requests.** Every club page has an "Edit
  on GitHub" link that opens GitHub's web editor (auto-forks the repo, no
  git experience needed) with that club's JSON file. See
  [`app/contribute/page.tsx`](app/contribute/page.tsx) / the live
  `/contribute` page for the full walkthrough.
- **CI validates every PR.** [`.github/workflows/ci.yml`](.github/workflows/ci.yml)
  runs `npm run validate-data` and `npm run build` on every pull request, so
  a malformed submission fails checks before it can be merged.
- **A daily link check.** [`.github/workflows/link-check.yml`](.github/workflows/link-check.yml)
  runs [`scripts/check-links.ts`](scripts/check-links.ts) against every
  `website` and `applyUrl`, and keeps one GitHub issue in sync with anything
  that is broken or that hasn't been re-verified in 90+ days. It never edits
  data. Run it yourself with `npm run check-links`.
- **A weekly site audit.** [`.github/workflows/audit-sites.yml`](.github/workflows/audit-sites.yml)
  runs [`scripts/audit-sites.ts`](scripts/audit-sites.ts) against every
  `website` and `applyUrl` with real headless Chrome, and keeps a GitHub
  issue in sync with anything that looks hijacked, parked, or off-topic, like
  a lapsed team domain that's turned into a casino page, the kind of thing a
  plain HTTP check would miss. It never edits data. Run it yourself with
  `npm run audit-sites`.
- **A weekly re-verify, drafted as a PR.** [`.github/workflows/reverify.yml`](.github/workflows/reverify.yml)
  runs [`scripts/reverify.ts`](scripts/reverify.ts), which reads stale orgs'
  real sites with the Claude API and proposes status/date/notes updates as a
  pull request. It never writes to `data/orgs/` directly or merges anything;
  a human still reviews and merges every proposed change, same as any other
  PR. Off by default, since it needs an API key: to turn it on, add an
  `ANTHROPIC_API_KEY` secret (repo Settings > Secrets and variables >
  Actions > Secrets tab) and set the repository variable `REVERIFY_ENABLED`
  to `true` (same page, Variables tab).
- **Deploying is just merging.** Once hosted on Vercel with auto-deploy on
  `main`, an approved PR going live is "click merge."

### Data model

Each file in `data/orgs/<slug>.json` looks like:

```jsonc
{
  "slug": "wat-ai",
  "name": "WAT.ai",
  "category": "DesignTeam", // DesignTeam | Club | Community | CaseComp | Other
  "description": "...",
  "links": { "website": "...", "instagram": null, "discord": null, "slack": null },
  // skill axis, 1-5 (Community can be []): Mechanical | Electrical | Firmware | Software | Civil | Science | Business
  "disciplines": ["Software"],
  "tags": ["ai", "machine-learning"], // domain, free-form (robotics, aerospace, ...)
  "cycles": [
    {
      "term": "Fall 2026",
      "status": "Upcoming", // Upcoming | Open | Closed | Rolling | Unconfirmed
      "opensAt": null, // "YYYY-MM-DD" or null
      "closesAt": null,
      "applyUrl": null,
      "notes": "...",
      "lastVerified": "2026-08-27", // "YYYY-MM-DD", update whenever you touch this cycle
      "source": "Manual" // Manual | Community | Scraped
    }
  ]
}
```

The dataset was populated from public sources, but **deadlines are
intentionally left unverified** rather than guessed, since a wrong deadline is
worse than no deadline. Filling these in as they're announced is the main way
this project stays useful.

**A cycle tracks general / new-member recruitment only**, the "how do I
join?" question. Exec / lead / volunteer hiring goes in `notes`, never
`status`; if it needs its own dates, it gets its own cycle with a distinct
`term` (e.g. `"Fall 2026 exec hiring"`). Full rules in
[`AGENTS.md`](AGENTS.md#club-data-guidelines).

**Status is derived, not hand-maintained.** Once `opensAt` / `closesAt` are
set, [`effectiveStatus`](lib/orgUtils.ts) moves a cycle Upcoming → Open →
Closed on its own as those dates pass; the stored `status` is only a
fallback for `Rolling` or date-less cycles. The club pages use ISR
(`export const revalidate` in [`app/page.tsx`](app/page.tsx) and
[`app/clubs/[slug]/page.tsx`](app/clubs/[slug]/page.tsx)) so those
transitions and the "Nd left" countdowns refresh without a rebuild, and
[`.github/workflows/refresh.yml`](.github/workflows/refresh.yml) redeploys
nightly as a backstop (needs a `VERCEL_DEPLOY_HOOK_URL` secret).

Cycles whose `lastVerified` is more than `STALE_AFTER_DAYS`
([`lib/date.ts`](lib/date.ts)) old are flagged with an "⚠ Unverified since …"
note on the card and detail page, so old data visibly asks to be re-checked.

## Local development

```bash
npm install
npm run validate-data   # checks every file in data/orgs against the schema
npm run dev             # http://localhost:3000
npm run build            # production build (also run in CI)
npm run lint             # eslint
```

Data-health tools, useful while reviewing or updating `data/orgs/`:

```bash
npm run check-links     # fast: HTTP status of every website/applyUrl, flags stale lastVerified
npm run audit-sites      # slow: renders every site with Chrome, flags hijacked/parked/spam domains
npm run render <url>     # render a JS-heavy page with headless Chrome, e.g. -- --text or --screenshot out.png
```

## Project structure

```
app/
  page.tsx              Home: search + filter + urgency-sorted list
  clubs/[slug]/page.tsx  Club detail page, with "Edit on GitHub" link
  contribute/page.tsx    Explains the GitHub PR contribution flow
data/
  orgs/*.json            One file per club/design team (the "database")
  schema.ts              zod schema shared by the app and the validator
lib/
  getOrgs.ts             Server-only: reads + validates data/orgs
  orgUtils.ts            Client-safe helpers (status, sorting, latest cycle)
  github.ts              Builds "Edit on GitHub" / "Add a new club" links
  date.ts                Date formatting + staleness helpers
  site.ts                Site name/URL constants used in metadata
components/
  OrgBrowser.tsx         Search/filter UI + results grid (client component)
  OrgCard.tsx, StatusBadge.tsx, LinkIcon.tsx
scripts/
  validate-data.ts       Standalone schema check, run locally and in CI
  check-links.ts         Fast: HTTP status + staleness of every website/applyUrl
  audit-sites.ts         Slow: renders every site with Chrome, flags hijacked/parked domains
  reverify.ts            Claude reads stale orgs' sites, drafts a PR with proposed updates
  render.ts              Render one JS-heavy page with headless Chrome (text/links/screenshot)
  lib/chrome.ts          Shared headless-Chrome helpers for the scripts above
.github/
  workflows/ci.yml            Validates data + builds on every PR
  workflows/link-check.yml    Runs check-links daily, files/updates a GitHub issue
  workflows/audit-sites.yml   Runs audit-sites weekly, files/updates a GitHub issue
  workflows/reverify.yml      Runs reverify weekly, drafts a PR (off until opted in, see above)
  workflows/refresh.yml       Nightly redeploy so date-derived statuses stay current
  workflows/pr-data-review.yml  Lists changed URLs on data PRs for reviewer eyeballing
  CODEOWNERS
  PULL_REQUEST_TEMPLATE.md
```

## Not in scope (by design)

- **No scraping of Instagram or Discord.** Both are private/ToS-restricted;
  the site links out to each club's actual accounts instead.
- **No accounts or email/SMS alerts.** A reasonable future addition, but the
  MVP solves "one page to check" first.
