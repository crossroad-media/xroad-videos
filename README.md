# XRV Video Gallery for WordPress

XRV is a free WordPress video gallery plugin by [Crossroad Media](https://crossroad.us). It shows videos from **YouTube, Vimeo, Wistia, Loom, TikTok and your own MP4 or WebM files** in one gallery. With the default settings, nothing loads from the video host until a visitor presses play.

**[Download the latest release](https://github.com/crossroad-media/xroad-videos/releases/latest)** · [Changelog](CHANGELOG.md) · [Import guide](https://github.com/crossroad-media/xroad-videos/blob/main/IMPORT.md) · [Get help](https://github.com/crossroad-media/xroad-videos/blob/main/SUPPORT.md) · [Questions and ideas](mailto:xrv@crossroad.us)

Needs PHP 7.4 or later. No page builder, jQuery, build step or YouTube API key required.

## Why it exists

A standard YouTube embed contacts `youtube.com`, `i.ytimg.com` and `google.com` as soon as the page loads, before the visitor has agreed to anything. A cookie banner (CookieYes, Osano, Cookiebot, Complianz and others) tries to block those requests, and that's where the trouble starts:

- a warning covering the player,
- a black or blank player that never loads,
- JavaScript errors when the banner and the video feed collide,
- traffic sources lost in GA4 when a page refresh is used to force the player to load.

XRV starts every video as an image stored on your own site with a play button on top. Until someone presses play there's no video-host request for the banner to block. The click loads the player, using YouTube's `youtube-nocookie.com` address for YouTube videos.

## What it does

- **Galleries and carousels.** A grid, a featured carousel, or both together (`layout="library"`), with playback in a lightbox or in place.
- **Search, filters and sorting** that run in the browser, with no page reload.
- **A page for each video**, with `VideoObject` schema, a transcript and clickable chapters. Chapters can be read from the video's description.
- **YouTube import** from a list of addresses, a channel or playlist, or a JSON file, with a preview before anything is saved. Without an API key, a channel or playlist brings in the latest 15 videos. A free key adds the full channel and video lengths.
- **Four consent modes**: no prompt, a prompt by region, the visitor's answer in the CookieYes banner, or a prompt for everyone. See [Privacy and consent](#privacy-and-consent).
- **Watch tracking.** Play, 25, 50 and 75 percent, and completion events for Google Tag Manager and GA4, with no extra script. Progress works for YouTube, Vimeo and self-hosted videos.
- **A call-to-action button** under the player, over a finished video, or both.
- **A video sitemap** of the videos that have their own page.
- **Local thumbnails.** Posters are saved to your media library, so showing a gallery never calls the host's image servers.
- **Collections and taxonomies.** Group videos by series, audience and topic, or save an ordered collection.
- **A block and a shortcode**, with site-wide defaults in XRV Video → Settings that either one can override.
- **WP-CLI commands** (`wp xrv`) for large moves from another video plugin: dry runs, logs, rollback, and handing over video addresses without changing URLs. See [IMPORT.md](https://github.com/crossroad-media/xroad-videos/blob/main/IMPORT.md#8-wp-cli).

Chapter lists, watch tracking beyond the play event, the call to action and the video sitemap are off until you turn them on.

## Install

1. Download `xrv-video-gallery.zip` from the [latest release](https://github.com/crossroad-media/xroad-videos/releases/latest).
2. In WordPress, go to **Plugins → Add New → Upload Plugin**, choose the zip, then install and activate it.
3. Go to **XRV Video → Add New** and paste a video address, or use **XRV Video → Import** for YouTube.
4. Add the **xroad/videos** block or the `[xroad-videos]` shortcode to a page.

Moving from 2.16.0 or earlier (the `xroad-videos` folder)? Install this one beside it and activate it. It switches the old plugin off and copies your settings, videos and collections across. Check the site, then delete the old plugin.

## Usage

```
[xroad-videos]
[xroad-videos layout="library" per_page="9" subscribe_url="https://youtube.com/@yourchannel"]
[xroad-videos series="webinars" columns="3" filter_ui="chips" consent_notice="geo" privacy_url="/privacy-policy/"]
```

Block: **xroad/videos** (a PHP-rendered dynamic block that shares the shortcode's render path). Every attribute below is also a block sidebar control, and anything left blank inherits the site-wide default from **XRV Video → Settings**, which a shortcode or block attribute always overrides.

### Sources

Editors never pick a provider by hand: paste a URL and the host is detected automatically (the **Provider** selector defaults to Auto-detect). Supported sources:

| Source | Paste | Metadata without an API key |
|---|---|---|
| YouTube | watch, `youtu.be`, Shorts, or embed URL | title, poster |
| Vimeo | `vimeo.com/...` (including unlisted `vimeo.com/{id}/{hash}`) | title, poster, duration, description |
| Wistia | a `wistia.com/medias/...` URL | title, poster, duration |
| Loom | `loom.com/share/...` | title, poster, duration |
| TikTok | a `tiktok.com/@user/video/...` link (vertical, rendered 9:16) | title, poster |
| Self-hosted file | a direct `.mp4` or `.webm` URL (pick **Self-hosted file**) | none; set the title and upload a poster yourself |

Hosted videos load on click as the host's privacy-enhanced player (Vimeo uses `dnt=1` with no title or byline chrome); **self-hosted files** play in a native `<video>` element, so they make no third-party contact at any point. Galleries can mix sources freely in one grid. Dailymotion is no longer supported: since February 2026 it refuses players without a Player ID from a Dailymotion account, and XRV doesn't send one. The bulk importer and channel sync are YouTube-only.

**Content and filtering**

| Attribute | Default | What it does |
|---|---|---|
| `series`, `audience`, `topic` | all | Pre-filter to one or more taxonomy term slugs (comma-separated). |
| `limit` | all | Cap how many videos render. |
| `filter_ui` | `select` | Facet filter style: `select` (dropdowns) or `chips` (clickable rows). |
| `controls` | `true` | `false` hides the search / sort / filter bar. |
| `orderby` | `curated` | `curated` (each video's Order number, then date, then ID; a collection keeps its own order), `newest` / `oldest` (upload date, else the post date, then the exact publish time, then ID), or `title`. The Sort menu starts on it and Reset returns to it. |
| `collection` | none | Render a saved Collection by slug (or ID). An unknown, trashed, draft or deleted collection renders nothing for visitors; logged-in editors see a short notice. An empty one shows "No videos found." |
| `ids` | none | An exact, ordered list of video post IDs (what collections ride on). |
| `shorts` | `all` | `all`, `only` (a swipe shelf), or `hide` YouTube Shorts. |

**Layout**

| Attribute | Default | What it does |
|---|---|---|
| `layout` | `grid` | `grid`, `carousel`, or `library` (a featured carousel above a browse grid). |
| `columns` | responsive | Fixed column count; blank gives responsive columns (masonry for `grid`, 3 for `library`/`carousel`). |
| `featured_limit` | `6` | How many videos feed the featured carousel. |
| `heading` | none | Optional centered section title above a `grid` or `carousel`. |
| `playback` | `lightbox` | `lightbox` pops the video into a centered overlay; `inline` plays it in the card; `lightbox-desktop` / `lightbox-mobile` use the overlay on that device class only (decided in the browser, so pages stay cacheable). |
| `lightbox_details` | `true` | Title, date and description under the player in the lightbox. |
| `lightbox_desc` | `collapsed` | `collapsed` (four lines with **Show more** / **Show less**) or `full`. |
| `lightbox_page_link` | `false` | `true` adds an "Open video page" link to the lightbox caption, to the same page as the card title. |
| `per_page` | `9` | Cards shown before a **Load More** button appears. |
| `load_more` | `3` | How many more cards each **Load More** click reveals. |
| `subscribe_url`, `subscribe_label` | off | Show a Subscribe button under the grid when `subscribe_url` is set; `subscribe_label` sets its text. |

**Card look**

| Attribute | Default | What it does |
|---|---|---|
| `card_meta` | `full` | Text under each poster: `full` (description + tags), `compact` (description), or `title`. |
| `card_align` | `auto` | `auto` (grids left, carousels centred), `left`, or `center`. Title, date, description and tags follow it. |
| `card_date` | `false` | `true` shows the upload date (or the post date) under each title as `<time datetime>`; format with the `xrvgal_card_date_format` filter. |
| `title_play` | `false` | `true` adds a play button beside each card title, at 768px and wider. It opens the same player as the poster, with the same consent rules; the title stays a link to the video page. Never shown on a watch page. |
| `watch_button` | `false` | `true` adds a full-width "Watch video" button at the bottom of each card, at every screen size. Buttons line up across a row. It opens the same player as the poster, with the same consent rules, and replaces the `title_play` button; the title stays a link to the video page. Corner radius: `--xrv-watch-radius`. Never shown on a watch page. |
| `desc_chars` | `0` | Trim the visible card description to N characters at a word boundary with "…" (0 = no trim). The lightbox keeps the full text. Screen-reader users also hear only the trimmed text on the card. |
| `show_duration` | `true` | `false` hides the running-time badge (the duration sort still works). |
| `hover_style` | `zoom` | `zoom`, `dim` (darkens the poster), or `none`. Also used on keyboard focus; reduced-motion visitors get no zoom or fade. |
| `thumb_link` | `none` | `watch` makes the poster a real link to the same page as the title: a plain click still plays, Ctrl / Cmd / middle click opens the page. |
| `subscribe_icon` | `brand` | `brand` (red YouTube mark) or `mono` (the button's text color, triangle cut out). |

**Tracking and call to action**

| Attribute | Default | What it does |
|---|---|---|
| `track_progress` | `false` | `true` pushes `video_progress` (25, 50, 75) and `video_complete` to the dataLayer. See [Analytics](#analytics-optional). |
| `cta_when` | `off` | `end` puts a button over the player when a video finishes. The site setting also has `below` (under the player on a video's own page) and `both`. |
| `cta_label`, `cta_url` | none | The button's text and link. Both are needed. |

Booleans accept `true` / `false` (also `1` / `0`, `yes` / `no`, `on` / `off`).

**Privacy and consent**

| Attribute | Default | What it does |
|---|---|---|
| `consent_notice` | `off` | `geo` = **Global** (opt-in prompt for EU/UK/EEA/CH; one-click + facade elsewhere), `cmp` = **Follow the cookie banner** (CookieYes; Global when no banner is found), `strict` = **Strict** (opt-in prompt for everyone), `off` = **Facade only** (no prompt). See [Privacy and consent](#privacy-and-consent). Watch pages and `[xroad-video]` embeds follow the site setting. |
| `consent_text` | built-in | Body text of the consent prompt. |
| `consent_button` | `Load video` | Accept-button label. |
| `consent_decline` | `No thanks` | Decline-button label. |
| `privacy_url` | WP privacy page | Privacy-policy link shown in the prompt. |
| `preconnect` | `false` | `true` opens a DNS + TLS connection to the video host when a visitor hovers or tabs to a video (a slightly faster start, but contact with the host before the click). Never while a consent prompt is required. Off by default since 2.11.0. |

Site-only settings (no attribute): **Watch page display** (text under the player, a plain or rich description, chapters, the video sitemap, and 301 or 302 for dedicated URLs) and Auto-sync's **Only videos published since**.

## Configuration filters

| Filter | Purpose |
|---|---|
| `xrvgal_org_id` | Pin the publisher `@id` to your SEO plugin's exact Organization `@id` so the two schema nodes merge instead of competing. |
| `xrvgal_seed_terms` | Pre-seed taxonomy terms on activation: return `[ taxonomy => [ slug => name ] ]`. Idempotent. |
| `xrvgal_synonym_map` | Extend the keyword index: return `[ term-slug => 'extra search aliases' ]`. |
| `xrvgal_video_schema` | Modify a single `VideoObject` node (add `transcript`, `regionsAllowed`, `about`, etc.). |
| `xrvgal_list_name` | Override the `CollectionPage` / `ItemList` name. |
| `xrvgal_consent_required` | Override the geo consent decision for the current request (force a region, plug in MaxMind, defer to your CMP, and so on). Return `true` to require the consent prompt, `false` to allow one-click play. |
| `xrvgal_card_date_format` | The PHP date format of the card date. Default `'F j, Y'`. |
| `xrvgal_inline_script_attrs` | Extra attributes for the inline `<script id="xrvgal-js-after">`, as `[ name => value ]` (`true` prints a bare attribute), e.g. `[ 'data-no-optimize' => '1', 'nowprocket' => true ]` to keep a "delay JS" optimizer away from the facade. Args: `$attrs, $id`. |
| `xrvgal_dedicated_redirect_status` | The status for a video's dedicated-URL redirect. Args: `$status` (the **Dedicated URL redirect** setting, 301 by default), `$post_id`. Clamped to 301 / 302 / 307 / 308. |
| `xrvgal_watch_page_off_url` | Where a video with its watch page off redirects. Args: `$url` (`home_url('/')`), `$post_id`. |
| `xrvgal_watch_page_off_status` | That redirect's status. Args: `$status` (302), `$post_id`. Clamped to 301 / 302 / 307 / 308; 404 or 410 serve the theme's not-found page with that status instead. |
| `xrvgal_poster_sizes` | The `sizes` attribute of card posters. Args: `$sizes` (`'(max-width: 782px) 100vw, 480px'`), `$attachment_id`. |
| `xrvgal_single_chrome_css` | The small CSS that hides the theme's byline and featured image on a watch page. Arg: `$css`. |
| `xrvgal_video_language` | `inLanguage` on a watch page's VideoObject. Args: `$lang` (`'en'`), `$post_id`. |
| `xrvgal_handover_query_vars` | The query vars WordPress serves when XRV steps aside at an address it has not been handed (the old page's). Args: `$alt_vars`, `$xrvgal_vars`, `$post_id` (0 when no published video has that slug). Return `$xrvgal_vars` to make XRV serve anyway. |
| `xrvgal_lock_stale_after` | Seconds after which a write lock with no heartbeat (a killed sync or WP-CLI run) can be taken over. Default 900. |

Action: `xrvgal_library_changed` fires with an array of post IDs after channel sync or a WP-CLI command writes videos (hook a cache purge to it).

## Styling tokens

Every gallery reads these CSS custom properties, so a theme can restyle XRV without overriding selectors. Set them on `.xrv` (or any ancestor).

| Token | Default | Styles |
|---|---|---|
| `--xrv-title-size` / `--xrv-title-weight` / `--xrv-title-color` | `16px` / `700` / `--xrv-primary` | Card titles. |
| `--xrv-date-color` | `--xrv-muted` | The card date. |
| `--xrv-radius` | `6px` | Poster, player and consent overlay corners. |
| `--xrv-button-weight` | `600` | Load more and Subscribe text weight. |
| `--xrv-loadmore-bg` / `--xrv-loadmore-color` / `--xrv-loadmore-radius` / `--xrv-loadmore-hover-bg` | `--xrv-text` / `#fff` / `5px` / `--xrv-primary` | The Load more button. |
| `--xrv-primary`, `--xrv-action`, `--xrv-accent`, `--xrv-link`, `--xrv-text`, `--xrv-muted`, `--xrv-border`, `--xrv-subscribe`, `--xrv-font` | brand defaults | Colors and font across the gallery (as before). |

Example, merging schema with Yoast/Rank Math's Organization node:

```php
add_filter( 'xrvgal_org_id', fn() => 'https://example.com/#organization' );
```

## Verify the privacy guarantee

1. Open a page using the gallery in DevTools (Network tab, cache disabled) and confirm **zero** requests to `youtube.com` / `youtube-nocookie.com` / `google.com` / `i.ytimg.com` before any click, and zero YouTube cookies / `localStorage`.
2. **Check for connection hints too.** A `preconnect` or `dns-prefetch` never shows in the Network tab, because it is a connection, not a request. Hover a poster, press Tab onto one, then in the Console run `document.querySelectorAll('link[rel=preconnect],link[rel=dns-prefetch]')`: with the default settings the list has no video host in it. To see the sockets themselves, record a `chrome://net-export` log while you hover and tab, and look for the host in it.
3. Repeat with your consent manager active and confirm no banner, overlay, or black screen.

If any video-host request or connection happens pre-click with **Warm-up on hover** off, that's a bug; open an issue.

## Privacy and consent

The gallery is a **click-to-load facade**: every card is a local first-party poster + a play button. With the default settings nothing (no request, cookie, connection, or `localStorage`) reaches the video host until a visitor deliberately clicks. The one opt-in exception is **Warm-up on hover** (`preconnect`), which opens a cookie-free connection when a visitor hovers or tabs to a video; it is off by default since 2.11.0 and never runs while a prompt is required. On click it injects the host's privacy-enhanced player (a `youtube-nocookie.com` iframe for YouTube, `player.vimeo.com` with `dnt=1` for Vimeo, the equivalent for Wistia / Loom / Dailymotion, or a native `<video>` for self-hosted files); **that click is the consent** that loads the embed.

On top of that baseline, the **Consent mode** (XRV Video → Settings, or `consent_notice=`) sets how consent is obtained:

| Mode | `consent_notice` | What the visitor gets | Pre-click contact with the host |
|---|---|---|---|
| **Global** *(recommended)* | `geo` | EU/UK/EEA/CH visitors get the opt-in "Load video" prompt; everyone else plays in one click | **none** (with Warm-up on hover turned on: none for prompted visitors, a hover connection for others) |
| **Follow the cookie banner** | `cmp` | one click when the visitor has granted every category in `consent_categories` (default `functional`) in the site's CookieYes banner; the opt-in prompt, with a link back to the banner's settings, when they declined or have not answered. No banner on the page: same as Global | **none** (with Warm-up on hover turned on: a hover connection only after consent) |
| **Strict** | `strict` | opt-in prompt for **every** visitor, worldwide | **none** for anyone |
| **Facade only** | `off` | no prompt or notice | **none** (with Warm-up on hover turned on: a hover connection, no data or cookies) |

The opt-in prompt is declinable (× / "No thanks"), so refusing is as easy as accepting. **Global** asks first in the EU, UK, EEA and Switzerland, and plays in one click elsewhere. Galleries, watch pages and `[xroad-video]` embeds all follow the same mode.

Key points:

- **The plugin sets no cookies of its own.** The only client-side storage it writes is a first-party `sessionStorage` flag caching the geo decision. That is not a cookie, not an identifier, and it clears on tab close.
- **Dismissible consent.** The prompt has an `×` and a **"No thanks"** button; declining closes it and loads nothing, so refusing is as easy as accepting.
- **Zero pre-click contact when gated.** Whenever a prompt is required (Strict for everyone; Global for EU/UK/EEA/CH), the opt-in hover `preconnect` is suppressed too, so the visitor's browser makes no DNS/TLS/HTTP contact with any Google domain until they accept.
- **Geo detection** reads an edge country header (`CF-IPCountry` / WP Engine / CloudFront) via a cache-safe REST call (`/wp-json/xrvgal/v1/region`); the page itself stays fully cacheable. With no header present it **fails safe** to showing the prompt to everyone. Override the logic with the `xrvgal_consent_required` filter.
- **Scope.** This governs the *video player* only. Other site trackers (analytics, ad tags, consent managers) are independent; gate those at your CMP / Google Consent Mode. The facade also doesn't forward video-viewing data anywhere (relevant to the US VPPA): the `video_play` dataLayer event is first-party; don't wire it to a third party with an identifier.
- **Not legal advice.** XRV reduces what is shared before a click. It doesn't make a website legally compliant by itself, so check your setup with your own counsel.

Settings for the prompt: `consent_text`, `consent_button` (accept label), `consent_decline` (decline label), `privacy_url` (defaults to your WordPress privacy page).

## Analytics (optional)

On play, the plugin pushes to `window.dataLayer`:

```js
{ event: 'video_play', video_provider, video_id, video_title, video_series }
```

With `track_progress` on, YouTube, Vimeo and self-hosted videos also push:

```js
{ event: 'video_progress', video_percent: 25 | 50 | 75, video_duration, /* same video_* fields as above */ }
{ event: 'video_complete', video_percent: 100, video_duration, /* same video_* fields */ }
```

`video_progress` counts seconds actually played, each once, so skipping ahead is not counted as watching. `video_complete` fires the first time the end is reached, however the visitor got there. A click on the end-of-video button pushes `video_cta_click` with `video_cta_url`. XRV reads the position from the player's own messages after the click, so no extra script loads. If GA4's Enhanced measurement also reports video engagement on your site, turn one of the two off.

Wire it in GTM with a Custom Event trigger on `video_play` and a GA4 event tag reading those data-layer variables. Because the facade never refreshes the page, it avoids the attribution corruption that page-refresh consent workarounds cause.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

GPL-2.0-or-later.

---

Built by [Crossroad Media](https://crossroad.us).
