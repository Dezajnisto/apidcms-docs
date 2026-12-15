---
title: Image Presets
slug: media-presety
section: settings
order: 345
description: "Resized image derivatives (WebP) for the frontend: presets, the img() helper, rebuild from the file manager and CLI. Originals are never changed."
---

# 🖼 Image Presets

Since **2.12.0** the core can create lightweight copies of uploaded images for different places on the site: 480 px for a feed card, 800 px for a large card, 1600 px for an article page. The original is **never modified or replaced** — it stays in `storage/uploads/` and serves as the fallback for old browsers.

The feature is **off by default**: files are written only after the site opts in via its config. What sizes to use and whether to use presets at all is up to the site administrator.

---

## Enabling

In the site's `config/front.php`:

```php
return [
    'theme' => ['active' => 'default'],
    'images' => [
        'enabled' => true,
    ],
];
```

After enabling, build presets for images that are already uploaded: the **"Rebuild presets"** button in the file manager or the CLI command (see below). New uploads are processed automatically.

---

## Default presets

| Preset | Width | Quality | Use for |
|---|---|---|---|
| `thumb` | 240 px | 76 | thumbnails, small previews |
| `card` | 480 px | 78 | cards in a 3–4 column grid |
| `half` | 800 px | 80 | large cards, article cover in a column |
| `full` | 1600 px | 82 | full-width article, og:image |

Presets and defaults can be tuned:

```php
'images' => [
    'enabled' => true,
    'format'  => 'webp',      // default format for presets: webp | jpeg | png | avif
    'quality' => 80,          // default quality
    'derived' => '_derived',  // folder for derivatives inside storage/uploads
    'presets' => [
        'card'   => ['width' => 480, 'quality' => 78],
        'banner' => ['width' => 1200, 'height' => 500, 'quality' => 82], // centre-cropped to exactly 1200x500
        'logo'   => ['width' => 160, 'format' => 'png'],                 // PNG with transparency
    ],
],
```

Preset fields:

| Field | Meaning |
|---|---|
| `width` | copy width in pixels (required) |
| `height` | when set — copy is exactly `width`x`height`, the rest is centre-cropped |
| `quality` | compression quality (defaults to `images.quality`) |
| `format` | `webp` (default), `jpeg`, `png`, `avif` |

> Custom presets are **merged** with the core defaults. List the names you need: core presets you do not override stay in place. To switch the whole thing off — `'enabled' => false`.

---

## Where files live

```
storage/uploads/articles/foo/cover.jpg                 ← original (untouched)
storage/uploads/_derived/card/articles/foo/cover.webp      ← 480 px WebP
storage/uploads/_derived/half/articles/foo/cover.webp      ← 800 px WebP
storage/uploads/_derived/full/articles/foo/cover.webp      ← 1600 px WebP
```

- The `_derived` service folder is hidden in the file manager and ignored as an "original" during rebuild.
- Served under the usual `/storage/uploads/...` URLs (through the core router, `Cache-Control: public, max-age=86400`).
- If the original is replaced (its `mtime` changes), the derivative is rebuilt on the next access.
- Deleting or renaming a file or folder in the file manager removes/renames its derivatives too.

---

## In templates: `img()`

`img()` builds a `<picture>` with WebP candidates (`srcset` + `sizes`) and the original in `<img>` for old browsers:

```twig
{{ img(item.cover, {
    alt: item.title,
    sizes: '(max-width: 720px) 100vw, (max-width: 1060px) 50vw, 380px'
}) }}
```

Output:

```html
<picture>
  <source type="image/webp"
          srcset="/storage/uploads/_derived/thumb/articles/foo/cover.webp 240w,
                  /storage/uploads/_derived/card/articles/foo/cover.webp 480w,
                  /storage/uploads/_derived/half/articles/foo/cover.webp 800w"
          sizes="(max-width: 720px) 100vw, (max-width: 1060px) 50vw, 380px">
  <img src="/storage/uploads/articles/foo/cover.jpg" alt="..." width="1600" height="1000"
       loading="lazy" decoding="async">
</picture>
```

`img()` options:

| Option | Default | Effect |
|---|---|---|
| `alt` | `''` | alt text |
| `sizes` | `'100vw'` | layout hint for the browser (decides which candidate is downloaded) |
| `class`, `id`, `title` | — | `<img>` attributes |
| `picture_class` | — | class on the `<picture>` wrapper |
| `loading` | `'lazy'` | `lazy` / `eager` |
| `decoding` | `'async'` | decoding mode |
| `priority` | `false` | `true` → `loading="eager"` + `fetchpriority="high"` (above the fold) |
| `fetchpriority` | — | manual `high` / `low` |
| `width`, `height` | from the original | override the size attributes (prevents layout shift) |

When presets are off, the image is not in `storage/uploads`, or the file does not exist — a plain `<img>` is returned (with `loading`/`decoding`/`width`/`height`), without `<picture>`.

Add `picture { display: contents; }` to your CSS so the `<img>` inside `<picture>` behaves as a direct child of the container and existing rules (`.card img { ... }`) keep working.

### `img_url(src, preset)`

A direct URL to one preset (for `src`, JSON, `og:image`):

```twig
<img src="{{ img_url(item.image, 'thumb') }}" alt="">
```

---

## When presets are rebuilt

1. **Right after an upload** through the file manager — all presets are generated immediately.
2. **On the first render** of a page using `img()` / `img_url()` — missing copies are generated on the fly and then served from disk.
3. **"Rebuild presets" button** in the file manager — for every image in `storage/uploads` (shown when presets are enabled).
4. **CLI** (handy after changing presets or migrating a site):

```bash
# run as the web user so PHP keeps write access
sudo -u www-data php www/core/tools/media-rebuild.php

# re-encode everything (e.g. after changing quality)
sudo -u www-data php www/core/tools/media-rebuild.php --force
```

---

## Limits and details

- Only `jpg`, `jpeg`, `png`, `gif`, `webp` from `storage/uploads` are processed. SVG and ICO are left alone.
- **No upscaling**: if the original is smaller than a preset (a 300 px image and a 480 px preset), no copy is made and the preset is simply omitted from `srcset`.
- Engine: **Imagick** (respects EXIF orientation, keeps alpha), with **GD** as a fallback.
- Transparent PNGs saved as JPEG (`format` => `jpeg`) are flattened onto white.
- A failed conversion never breaks a page: the preset just drops out of `srcset`.
- Files are written to a temp file and renamed, so a concurrent request never reads a half-written image.
- EXIF metadata is stripped from derivatives (`stripImage`) to save bytes.
