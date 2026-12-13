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
