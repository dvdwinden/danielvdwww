# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a personal website and blog built with Eleventy (11ty) static site generator and styled with Tailwind CSS. The site features:
- Personal homepage with work experience
- Links collection (curated external content)
- Journal (original writing)
- Newsletter (monthly book recommendations)
- RSS feed generation
- Custom image optimization system with caching

## Development Commands

```bash
# Run the webmention data-layer tests
npm test

# Start development server with live reload
npm run dev

# Build for production
npm run build

# Build CSS only
npm run build:css

# Check for large assets (>5MB)
npm run check:assets

# Regenerate the Library and Newsletter share images (og:image)
npm run share-images
```

Development server runs on `http://localhost:8080` with live reload. The `dev` command runs Eleventy and Tailwind CSS in watch mode concurrently.

## Architecture & Key Concepts

### Image Processing System

The codebase features a sophisticated image optimization system in `.eleventy.js`:

- **Automatic Processing**: All images in `src/assets/` are automatically processed during build
- **WebP Conversion**: Converts all images to WebP format at widths [800, 1200, 1800]
- **Original Files**: Original images remain in `src/` but are NOT copied to `_site/` - only optimized WebP versions are deployed
- **Caching**: Two-level cache system (IMAGE_CACHE and FILE_PATH_CACHE) prevents reprocessing
- **Incremental Builds**: In CI/CD, only changed images are processed (determined via Git diff)
- **Multiple Shortcodes**:
  - `{% image src, alt, sizes %}` - Standard responsive images
  - `{% retinaImage src, alt, maxWidth %}` - Retina-optimized images (1x and 2x)
- **Transform Hook**: `optimizeImages` transform automatically processes `<img>` tags in HTML
- **Favicon Exclusion**: Files containing "favicon" or "apple-touch-icon" bypass optimization
- **Clearing Renditions**: `clearOutputs` deletes an image's stale renditions only while `processAllImages` runs, before any page renders. Never call it from a page-level pass: in CI every cached rendition looks stale, and a pass that clears without rewriting the default widths leaves pages linking files that 404
- **Repair Pass**: after every build, `repairMissingRenditions` reads the written pages back, rebuilds any linked rendition `_site` lacks, and fails a CI build if one can't be rebuilt

The system converts images to WebP format at multiple widths and generates `<picture>` elements with proper srcsets. This optimization reduces deployment size from ~341MB to ~128MB (62% reduction).

### Content Structure

Content is organized by type in `src/`:

- `links/` - Markdown files with `external_url` frontmatter (curated external content)
- `journal/` - Markdown files for original writing
- `newsletter/` - Monthly book recommendation posts
- `_includes/` - Nunjucks templates (base.njk, header.njk, footer.njk, etc.)
- `assets/` - Images and static files organized by content type

### Collections & Tags

Eleventy collections are defined in `.eleventy.js`:
- `links` - Filtered by glob `src/links/*.md`, sorted by date descending
- `journal` - Filtered by glob `src/journal/*.md`, sorted by date descending
- `newsletter` - Filtered by glob `src/newsletter/*.md`, sorted by date descending
- `linkTags` - Aggregates all tags from links with slug generation
- `linkTagPages` - Pre-paginated tag pages (10 posts per page)

All collections automatically filter out drafts (`draft: true` in frontmatter).

### Template System

- **Template Engine**: Nunjucks for HTML/templates, with Markdown support
- **Base Layout**: `src/_includes/base.njk` provides the main structure
- **Narrow Layout**: `src/_includes/narrow.njk` for article-focused pages
- **Custom Filters**:
  - `removeH1` - Strips h1 tags from content (used when title is rendered separately)
  - `rssSafe` - Removes scripts and converts embeds to links for RSS
  - `date` - Formats dates using Luxon (default: "LLL yyyy")
  - `lastModified` - Gets file modification time from filesystem
  - `regexMatch` - Tests strings against regex patterns

### Styling with Tailwind

Tailwind configuration in `tailwind.config.js`:
- **Dark Mode**: Class-based (`darkMode: 'class'`)
- **Custom Colors**: beige, brown, green, stone, cream, amber, blue, red, black, hover variants, highlight, purple
- **Custom Fonts**:
  - Sans: Degular (custom webfont)
  - Serif: Blanco (custom webfont)
- **Custom Typography**: Base font size is 1.25rem (20px) with 1.5 line height
- **Font Loading**: Fonts preloaded in base.njk for performance

### Edge Colours (mobile Safari's status bar and bottom controls)

Safari colours its chrome from the page, so everything it can read is painted
from one pair of custom properties, `--edge-top-background` and
`--edge-bottom-background` (the `EDGE COLOURS` section of `src/css/style.css`):
the `html` and `body` backgrounds, the fixed `.edge-top` strip in both layouts,
and the `.edge-top` / `.edge-bottom` pair inside the photo lightbox. Both follow `--ground`, the page's colour:
`--ground-light`, set on `<html>` from `bodyClass` by the `groundColor` filter,
or the dark ground under `html.dark`.

Safari takes each bar's colour from the topmost fixed element at that edge, and
only from that element's own `background-color`. The strips exist to be that
element, which is why they sit above everything, carry the colour themselves
rather than on a pseudo-element, and are over 10px tall and over 0.1 opacity.
The comment above `EDGE COLOURS` has the rules, read from WebKit's source.

The page has no bottom strip on purpose. A bar coloured from a fixed element is
filled solid, which cuts the text off in a hard line above the bottom controls;
with nothing fixed there the page runs on beneath them and the bar falls back
to the `body` background.

- `edge-colors.njk`, included by both layouts, emits the single `theme-color`
  tag and defines `window.edgeColors`: `sync()` after a theme change, `set(top,
  bottom)` when something covers the page, `reset()` when it goes. The photo
  lightbox uses the last two for its tint.
- Don't set a background on `html`, `body` or `#page-background` any other way,
  and don't add a second `theme-color` tag: a value that isn't derived from
  these properties is how the chrome ends up a different colour from the page.
- Anything that covers the viewport in the top layer (a modal `<dialog>`, a
  popover) hides the page's strips from Safari and needs a pair of its own, as
  the photo lightbox has. Without them the bars keep the colour they had.
- Fixed elements ignore the body's safe-area padding; inset them with `env()`.

### Data Files

`src/_data/` contains JavaScript files that fetch data at build time:
- `githubContributions.js` - Fetches GitHub activity data
- `webmentions.js` - Fetches webmentions from webmention.io (see below)
- `trainingActivities.js` - Fetches a year of activities from intervals.icu (which syncs from COROS) and aggregates them per day
- `metadata.json` - Site metadata (title, description, URL, webmention domain)

Data is available in templates as global variables (e.g., `{{ githubContributions.contributionsByDate }}`).

### Webmentions

Replies, likes and reposts from other people's sites, shown under a post.
Full setup and rationale in `WEBMENTIONS.md`; the short version:

- **Receiving**: `webmention-head.njk` advertises a webmention.io endpoint built
  from `metadata.webmention.domain`. `_data/webmentions.js` fetches from the
  JF2 API, merges into `.cache/webmentions.json` keyed on `wm-id`, and returns
  `{ byUrl, total, lastFetched }` grouped by normalised page path.
- **Displaying**: `webmentions.njk` is included by both layouts and renders
  nothing unless the current page has mentions, so it needs no per-page gating.
  `showWebmentions: false` in frontmatter suppresses it.
- **Sending**: `npm run webmentions:send -- --latest 5` (or a path). Speaks the
  protocol directly against the local `_site` build; run it after a deploy.
- **Identity**: `rel="me"` on the footer profile links, plus a representative
  `h-card` on the homepage via `header.njk`.

Two things to keep in mind when touching this:

- **Mention content is untrusted.** `webmentions.js` reduces it to plain text,
  rejects any non-`http(s)` URL, and requires `https` author photos. Never add
  `| safe` to anything in `webmentions.njk`.
- Requires `WEBMENTION_IO_TOKEN`. Without it the build succeeds and renders no
  mentions — deliberately not a hard failure, unlike `GITHUB_TOKEN`.

### CI/CD Optimization

`.github/workflows/deploy.yml` implements intelligent caching:
- Caches Eleventy build artifacts and `_site/` directory
- Separate cache for processed images (keyed by asset file hashes)
- Detects changed files via Git diff to optimize builds
- Uses `--incremental` flag when no images changed and cache hit
- Sets `CHANGED_IMAGES` env var to inform Eleventy which images to process
- Always rebuilds CSS after Eleventy (TailwindCSS scans full site)

### Environment Variables

Required for API integrations (set in `.env` locally, GitHub Secrets in CI):
- `GITHUB_TOKEN` - GitHub API access (GH_PAT in CI)
- `WEBMENTION_IO_TOKEN` - webmention.io API key (optional; omitting it renders no mentions)
- `INTERVALS_ATHLETE_ID` - intervals.icu athlete ID (e.g. `i123456`)
- `INTERVALS_API_KEY` - intervals.icu personal API key

Both intervals.icu values come from Settings → Developer Settings on
intervals.icu. COROS has no API a build can call — it is partner-gated, and its
MCP server is interactive OAuth — so intervals.icu sits in between: it already
syncs completed activities from the watch, and hands every user a personal key
that works as a build secret.

The key is build-time only: `trainingActivities.js` reads it, aggregates every
sport per day, and only those daily totals reach the browser. Never add it to the
`env` global in `.eleventy.js`, which is exposed to the client.

Missing or rejected credentials **fail the build** rather than silently
rendering an empty graph — that failure mode is why the previous Strava
calendar went unnoticed for months. Transient network errors still let a deploy
through.

### Content Frontmatter

**Links** require:
```yaml
layout: narrow.njk
title: "Post Title"
date: YYYY-MM-DD
tags: [tag1, tag2]
external_url: "https://example.com"
bodyClass: bg-green  # Or other color
description: "Description text"
```

**Journal** require:
```yaml
layout: base.njk
title: "Post Title"
date: YYYY-MM-DDTHH:MM:SS+TZ
tags: [tag1]
bodyClass: bg-stone  # Or other color
description: "Description text"
```

## Project-Specific Patterns

### Adding Images to Content

Use the `retinaImage` shortcode in Nunjucks templates or Markdown:
```nunjucks
{% retinaImage "src/assets/journal/image.jpg", "Alt text", 800 %}
```

The system will automatically find the file even if the extension differs (tries .avif, .webp, .jpg, .jpeg, .png, .JPG, .PNG).

### Bookmark Cards

Use the `bookmark` shortcode to render a link as a card — title, blurb, and a favicon-plus-domain row — instead of an inline anchor. It works in Markdown and Nunjucks, and needs a `.prose` ancestor for its styles (both `base.njk` and `narrow.njk` provide one).

```nunjucks
{% bookmark
  url="/journal/trema-ghost-theme/",
  title="A fresh coat of paint for Trema",
  description="After over two years of writing a book recommendation per month,
    it was time to design a new and improved reading experience."
%}
```

| Option | Notes |
| --- | --- |
| `url` | Required. Root-relative for this site, absolute elsewhere. |
| `title` | Required. The card's headline. |
| `description` | Optional blurb under the title. |
| `site` | Meta label. Defaults to the URL's host, or `daniel.pizza` for a root-relative URL. Pass `site=""` to drop it. |
| `image` | Optional thumbnail on the trailing edge of the card, as a path under `/assets/` (or the `src/assets/…` form). Optimized to a 1x/2x pair for its fixed square slot. |
| `imageAlt` | Alt text for that thumbnail. Empty by default. |
| `icon` | A path under `/assets/` renders as an `<img>`; a path relative to `_includes` ending in `.svg` is inlined so it takes its colour from the row (e.g. `icons/logos/enode-mark.svg`). Defaults to the site favicon for internal links, and to no icon elsewhere. Pass `icon="none"` to drop it. |
| `label` | The anchor's `title` attribute. Defaults to `title`. |
| `external` | Overrides the auto-detected `target="_blank" rel="external"`. |

Descriptions can be soft-wrapped across lines — whitespace is collapsed so the card stays a single HTML block and markdown-it doesn't split it into paragraphs. Text is escaped, so ampersands and quotes can be written as-is. The `optimizeImages` transform skips any `<img class="bookmark-icon">`, so icons are served at their natural size rather than swapped for a `<picture>`.
Descriptions can be soft-wrapped across lines — whitespace is collapsed so the card stays a single HTML block and markdown-it doesn't split it into paragraphs. Text is escaped, so ampersands and quotes can be written as-is. The `optimizeImages` transform skips any `<img class="bookmark-icon">`, so icons are served at their natural size rather than swapped for a `<picture>`. Card thumbnails (`<img class="bookmark-image">`) take the opposite route: they're given their own 128/256px widths rather than the narrow-column defaults, whose smallest width is 800px.

Styles live in the `BOOKMARK CARDS` section of `src/css/style.css`.

### Reveals in the Homepage Carousel

Four frames of the Enode carousel on the homepage (the type specimen, the two
statements and the icons) are stills that draw themselves in. Each frame keeps
its still as an ordinary `{% image %}`, with a `<video data-reveal>` laid over
it; `home.js` shows the video only once it can play from its first frame, and
plays it from the start each time the frame comes round. Other carousel videos
are plain loops that resume where they left off.

- **The still is the fallback, not a poster.** It is what shows without
  JavaScript, under `prefers-reduced-motion`, with Save-Data on, while the video
  is still downloading, and when a browser refuses to play it. So a video has to
  end on a frame identical to its still.
- **Nothing loads up front.** The video has no `src` or `<source>`; `home.js`
  fetches `data-reveal` (or `data-reveal-small` under 768px) once the figure is
  on screen, one frame ahead of need, and plays it from memory. Don't add
  `autoplay` or a `<source>`: either makes every visitor download it at page load.
- **The videos are generated**, by `python3 scripts/build-type-animations.py`
  (numpy, Pillow, ffmpeg) from the PNG stills of the same name. Change a still
  and its video is stale until that is run again; the script fails if a video
  wouldn't end on its still. The motion is enode.com's reveal, and its values
  are constants at the top of the script.

### Share Images

`share-image.njk`, included by both layouts, emits the `og:image` and
`twitter:image` tags. A page with `image.src` uses the pipeline's 1200px
rendition of it; anything else gets the default photo, `share-image.png`.

Four standing pages have a composed picture instead of a photo:
`links-share.jpg` and `photos-share.jpg` (collages, made by hand),
`share-journal.png` (a sheet of six hero images), `share-library.png` (the
twelve newest covers) and `share-newsletter.png` (the covers of the twelve
books most recently recommended, matched from the Trema posts to their
Library entries by title). The last three are drawn by
`scripts/build-share-images.js` from what the pages contain: run
`npm run share-images` after adding books or a newsletter post, then commit
the PNGs. The Journal one lists its images by hand in the script. A cover
whose thumbprint nearly matches one already placed is passed over, so a run
of one publisher's series doesn't fill the grid.

A year-in-music post gets its share image from the same script: `node
scripts/build-share-images.js 2026-in-music` reads the ten album covers from the
post, in its order, and writes `assets/share-<slug>.png`. Run it again after
reordering the albums.

The `share-*` images are in `HIGH_QUALITY_WEBP_PATHS`, so the pipeline keeps a
full-size 2400px rendition, and `share-image.njk` points the tags at that one
for them.

### Tag System

Tags are normalized to slugs for URLs (lowercase, hyphens, special chars removed). The `slugify()` function in `.eleventy.js` handles this. Tag pages are automatically generated at `/links/{tag-slug}/` with pagination.

### RSS Feed Generation

RSS feeds are generated for:
- Global feed: All content from links and journal
- Links feed: Only links content
- Journal feed: Only journal content

The `rssSafe` filter ensures feeds don't contain scripts or complex embeds.

### Directory Structure

```
src/
├── _includes/        # Nunjucks templates
├── _data/           # Build-time data fetching
├── assets/          # Images, fonts, static files
│   ├── links/       # Images for links posts
│   ├── journal/     # Images for journal posts
│   ├── newsletter/  # Images for newsletter posts
│   ├── work/        # Images for work section
│   ├── fonts/       # Custom webfonts
│   └── favicon.*    # Favicon files
├── links/           # Markdown files for links
├── journal/         # Markdown files for journal
├── newsletter/      # Markdown files for newsletter
├── js/              # Client-side JavaScript
├── css/             # Source CSS (input for Tailwind)
└── *.njk, *.md      # Pages (index, library, now, etc.)

_site/               # Build output (gitignored)
```

## Important Notes

- The image optimization system requires Node with `--max-old-space-size=4096` flag due to processing large images
- Favicons are explicitly copied via passthrough (not processed by image optimization)
- The `optimizeImages` transform runs on all HTML output to catch images not using shortcodes
- Redirects are configured in `.eleventy.js` serverOptions (`/writing/*` → `/journal/:splat`, `/reading` → `/library`)
- A `_redirects` file in `src/` handles Netlify redirects
