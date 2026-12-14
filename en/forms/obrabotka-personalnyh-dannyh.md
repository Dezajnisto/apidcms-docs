---
title: Processing Personal Data
slug: obrabotka-personalnyh-dannyh
section: forms
order: 220
description: "PD consent checkbox, enabling methods, storing logs, legal requirements."
---

# 📜 Processing Personal Data and Consent

> How the personal data processing consent works on forms, where to view logs, how to enable it for your project.

---

## 🔄 How It Works

The personal data processing consent checkbox is **not added automatically** to all forms. It must be explicitly enabled using one of two methods:

### Method 1. `pd_consent` Column in the Data Table

If the table linked to the form has a `pd_consent` column (INTEGER, DEFAULT 0), the checkbox appears automatically. The value is saved in the database (1 — consent obtained, 0 — no).

**Example:**
```sql
ALTER TABLE contacts ADD COLUMN pd_consent INTEGER DEFAULT 0;
```
→ The checkbox appeared, data is written to the `contacts` table.

### Method 2. `consent_enabled` Option in form_config

If the column does not exist in the table but the checkbox is needed — add it to `form_config`:

```json
{
  "consent_enabled": true,
  "consent_required": true,
  ...
}
```

The checkbox will appear, data will be **stored in the log only** (not in the database).

**Parameters:**
| Field | Default | Description |
|-------|---------|-------------|
| `consent_enabled` | `false` | Show the checkbox |
| `consent_required` | `true` | Make the checkbox required |

---

## ✅ What Needs to Be Done on a New Project

### 1. Create a Policy and a Separate Consent

The Policy and the consent are **different documents**. Since 01.09.2025 consent to personal data processing must be executed separately from other information and documents (Art. 9(1) of Federal Law No. 152-FZ as amended by No. 156-FZ).

1. Create a Privacy Policy page (slug `confidential` or your own).
2. Create a separate "Personal Data Processing Consent" page:
   - **slug:** `consent` (the checkbox points to `/consent` by default)
   - **title:** "Personal Data Processing Consent"
   - content: operator, purposes, data list, actions, term, withdrawal procedure, link to the Policy.
3. If needed, override the URL or revision in the form call:
   `render_form('contacts', { consent_url: '/my-consent', consent_version: '2026-12-14' })`.
4. Do **not** include consent in the offer, user agreement or Policy text.

### 2. Create a Public Offer Page

slug `oferta`. Standard template: `apidcms/oferta_template.md`

### 3. Submit Notification to Roskomnadzor

If the site collects personal data → submit a notification via **Gosuslugi** to be included in the PD operators registry. Fine for non-compliance — up to 300,000 ₽.

---

## 📋 Storing Consent Evidence

On every form submission with the checkbox checked, the system writes a line to the log:

```
storage/logs/pd_consent.log
```

**Line format:**
```
2026-12-14 12:00:00 | 192.168.1.1 | contacts | id=42 | form=contacts | consent_version=2026-12-14 | Mozilla/5.0...
```

**What is recorded:**
- Date and time
- Sender's IP address
- Table where the data was saved
- Record ID in the table
- Form name
- Consent text revision
- User-Agent

---

## 🔍 How to Check

Via SSH:
```bash
tail -f www/admin/storage/logs/pd_consent.log
```

Or via the admin file manager → `storage/logs/pd_consent.log`