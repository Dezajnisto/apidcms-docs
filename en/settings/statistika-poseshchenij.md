---
title: Visit Statistics
slug: statistika-poseshchenij
section: settings
order: 340
description: "Visit Statistics"
---

# 📊 Visit Statistics

Built-in analytics system. No external services required (Yandex.Metrica, Google Analytics).

---

## Enabling

1. Admin panel → Settings → **Statistics** tab
2. Enable "Collect statistics" (`stats_enabled = 1`)
3. Set the retention period (default 30 days)

---

## What Is Collected

- Page views by page and day: one row = page path + day
- Unique visitors (IP hash, at most 200 per page per day)
- Referrer sources
- Devices (desktop, mobile, tablet)
- Browsers
- Peak hours
- Days of the week

**What is not counted as a visit:**

- **crawlers** — search engines (Googlebot, Bingbot, YandexBot, Baidu), AI
  crawlers (GPTBot, Amazonbot, PetalBot), SEO scanners (Ahrefs, Semrush), HTTP
  clients (curl, wget, python, Go), headless browsers and requests without a
  User-Agent;
- **non-GET requests** — form submissions, POST requests and health checks;
- **service endpoints** — `/api/`, `/admin`, `/form-handler`, `/community/css`,
  `/chat/api/`, `favicon.ico`, `robots.txt`, `sitemap.xml`.

**What else is NOT collected:**

- Personal data (IP is not stored, only a truncated hash)
- Cookies (not used)
- On-page behavior
- Query string: `?categories=…`, `?page=2`, `?utm_source=…` do not create
  separate "pages" — all variants collapse into the path. Tokens from links
  never reach the database.

---

## Dashboard

Address: `/admin/stats`

Shows:

- 4 KPIs: views, uniques, pages, sources (over 30 days)
- Daily chart
- Top-20 pages
- Distribution by source, device, browser
- Heatmap by hour and day of the week

---

## Cleanup

Automatic, at most once a day: records older than `stats_retention_days`
(30 days by default) are deleted. The date of the last run is kept in the
`stats_last_cleanup` setting, so the delete does not run on every request.

Deleting frees space **inside** the database file, but the file itself does not
shrink.

## Compacting the database

`Settings → Statistics → "Compact database"` runs `VACUUM`: the file is rebuilt
and space is returned to disk. It needs free space of about 1.2× the current
database size; on a large database it takes minutes. The database size, the
number of statistics rows and the date range are shown next to the button.

---

## Disabling

`stats_enabled = 0` — collection stops. Existing data is preserved.

---

## Cookie consent journal

Alongside visit statistics the core keeps a journal of cookie banner decisions
(`cookie_consent_log`). It exists because a choice stored in the visitor's
browser (localStorage) is not proof of consent: art. 9 part 5 of 152-FZ requires
the operator to be able to confirm that consent was given.

The banner posts the decision to `POST /cookie-consent` (a `sendBeacon` call,
JSON body as `text/plain`, so no preflight request is needed). What is stored:
time (UTC), decision (`analytics` or `necessary`), banner text version, a salted
IP hash (the raw IP is never written), User-Agent and page path. Unknown
decisions are rejected with `{"ok":false}`.

`/admin/stats` now has a "Cookie consents" block: how many visitors accepted
analytics, how many refused, the consent share for the period and the latest
decisions. The block works even when visit statistics are off: the consent
journal does not depend on them.

**Changing the decision.** Any page with the `#cookie-consent` (or `#cookies`)
anchor shows the banner again - that is the revocation path required by art. 9
part 2 of 152-FZ.

**The banner itself** is a single core template,
`partials/cookie-consent.html.twig`. A theme passes only the counter id and the
legal page URLs:

```twig
{% include 'partials/cookie-consent.html.twig' with {
    metrika_id: 12345678,
    policy_url: '/privacy',
    consent_url: '/consent-analytics'
} %}
```

Parameters: `metrika_id` (required; without it the banner is not rendered),
`policy_url`, `consent_url`, `webvisor` (`true` by default), `version` (banner
text version, stored with the decision), `texts` (label overrides). Metrika is
loaded only after "Accept analytics" is clicked.

**Journal retention** is the `consent_retention_days` setting, 730 days by
default, 30 minimum. Cleanup runs at most once a day; the date of the last run
is kept in `consent_last_cleanup`.

---

## Visits, bounce rate and time on site

Page views are counted per page; visits are rebuilt on the server: a visit is a
chain of page views from the same visitor with gaps shorter than 30 minutes. The
visitor is recognised by a hash of IP + User-Agent + site salt + calendar day, so
nothing is stored on the device and tomorrow it is already a different hash.

From that the core derives:

- **bounce rate** - visits with a single page view;
- **time on site** - from the first page view of a visit to the last (same rule as
  Plausible: a single-page visit has zero duration);
- **pages per visit**;
- **entry and exit pages**;
- **paths through the site** - the chain of pages inside a visit (up to 15 steps);
- **UTM tags and channels**: `utm_source`, `utm_medium`, `utm_campaign` are taken
  from the query string of the first page view of the visit.

The data lives in the `visit_session` table and is cleaned up together with the
statistics (`stats_retention_days`).

Limitations: changing networks mid-session produces two visits, and two people
behind the same NAT with the same browser produce one. The unique count in the
page view block is approximate; the exact visitor figure comes from visits.

---

## Events and goals

An event is a named action: form submitted, button clicked, file downloaded. It is
sent from the browser in one line:

```js
navigator.sendBeacon('/stats/event', JSON.stringify({ name: 'form_sent', path: location.pathname }));
```

The server accepts `POST /stats/event` (JSON as `text/plain`, no preflight),
validates the name (`[a-z0-9_.-]`, up to 64 characters) and stores a
day × event × page row in the `visit_event` table. Bot requests are dropped.
Events can also be counted from PHP: `\Core\VisitEvent::record($db, 'form_sent')`.

The dashboard shows events for the period and the pages where they fire.

---

## Period comparison, 404, realtime and CSV

- **Delta on the KPI cards** - compared with the same period before the current one.
- **404 errors** - paths that answer 404 with hit counts. Search engine crawlers see
  these, so the report catches broken links before they reach the index.
- **On the site now** - visitors in the last 30 minutes.
- **`/stats/export?days=N`** - CSV export: top pages, hits by day, visits, entry and
  exit, sources, campaigns, events, 404s and the consent journal. The file has a BOM
  and `;` delimiter, so Excel opens it as is.

---

## Statistics via API and the assistant

- `GET /api/v1/stats?days=7` - the same numbers as a summary (page views, visits,
  bounce rate, time, entry/exit, sources, campaigns, events, 404s, daily series).
- The `stats.get` tool of the built-in assistant and the MCP server - ask "how many
  visitors yesterday", "what grew this week", "which pages return 404".

No exports and no panel needed: same data as the dashboard.
