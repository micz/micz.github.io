# CLAUDE.md

Hugo source for the micz.it website (mostly Thunderbird add-on pages and ThunderAI docs).

**Keep this file up to date.** When a change makes something here wrong or incomplete (build steps,
config params, theme structure, conventions, quirks), update CLAUDE.md in the same change. Remove
notes that no longer apply instead of leaving them as history.

## Build and dev

- Deploy: `.github/workflows/hugo.yml` builds the site (`hugo build --gc --minify` into `public/`)
  and deploys it to GitHub Pages on every push to `master` (or by hand). Nothing built is committed.
  On a push the build first waits `DEBOUNCE_SECONDS` (60): the `build` job has its own concurrency
  group with `cancel-in-progress: true`, so a newer push cancels the older run while it waits and
  several PRs merged in a row are deployed once. The `deploy` job is in a separate group that is
  never cancelled. A manual run skips the wait.
- Local production build: `hugo --gc --minify` writes to `docs/` (`publishDir`), which is
  gitignored. Hugo does not delete stale files in it; use `--cleanDestinationDir` for a clean build.
- **`docs/` belongs to the user.** Never build into it, edit it, or use it to check results. For
  every test, render the site into a temporary dir (`hugo -d <tmp>`, or
  `hugo server --renderToMemory`), check the output there, and delete the temp dir yourself when done.
- Dev server: `hugo server`.
- `CNAME` is in `static/`, so every build copies it into the output.

## Site config (`config.toml`)

- Single theme: `themes/miczit_2027`.
- Languages: en (default, served at the root), it, de, fr, es, ja. RSS, taxonomy and sitemap are disabled.
- `content/**/*.json` is excluded from rendering (`ignoreFiles`). Shortcodes read these files as data.
- `security.allowContent = ['! ^text/org$']`: newer Hugo versions (the local 0.169) refuse `text/html`
  content files by default, and most pages here are `.html`. Keep it; it also works with the
  0.157.0 pinned in `hugo.yml`.
- `params.forceCSSReloadID` (YYYYMMDD) is the `?v=` cache-buster on `theme.css`. **Bump it whenever
  `theme.css` changes.**
- `params.goatcounterURL`: GoatCounter analytics, loaded in `partials/head-extra.html`. There is no
  Google Analytics and no cookie consent.
- `markup.highlight.noClasses = false`: Chroma outputs classes, and the `.chroma` rules in
  `theme.css` color them for both dark and light.

## Theme `miczit_2027`

A dark-first editorial theme. The light/dark toggle is saved in localStorage under the key
`user-color-scheme`. Fonts are self-hosted and OFL-licensed (`static/fonts/`). The home page is a
full-bleed black-and-white photo.

```
themes/miczit_2027/
├── i18n/{en,it,de,fr,es,ja}.yaml
├── layouts/
│   ├── _default/{baseof,single,list,redirect}.html
│   ├── index.html          home hero on the photo (does not render .Content)
│   ├── robots.txt
│   ├── partials/           head, head-extra, theme-init, header, footer, lang-switcher,
│   │                       theme-toggle, doc-title, ph-list-script, addon-nav
│   └── shortcodes/         project shortcodes (page_title, list-thunderbird-pages, *_list, lang_*,
│                           ui_button, themed_screenshot, status_list, page_lastmod)
└── static/
    ├── css/theme.css       dark tokens on :root, light tokens on [data-theme="light"]
    └── fonts/
```

- Font tokens: `--serif` (Newsreader), `--mono` (JetBrains Mono), `--text` (Inter, body text),
  `--display-sans` (Inter Tight, header breadcrumb).
- `_default/redirect.html` builds the language redirect stubs (`/it/`, `/de/`, `/fr/`, `/es/`, `/ja/`, …)
  and the legacy `thunderdbird-addon-*` aliases. Do not change this behavior.
- Page titles are short: `Title` is the page's own name only ("Ollama", "Setup guides", "ThunderAI",
  "Donate"), with no add-on name or "Thunderbird Addon" in it. Breadcrumb, add-on cards and sidebar
  show it as is. `partials/doc-title.html` builds the `<title>` tag: the page, its ancestors up to
  the top-level page, then the site title ("Ollama - Setup guides - ThunderAI - Mic's"); the main
  page of an add-on also gets the i18n "Thunderbird Addon" ("ThunderAI - Thunderbird Addon - Mic's").
- Hugo sorts pages by `linkTitle` (after weight and date): `list-thunderbird-pages` sorts by
  `Title` explicitly, so the "Overview" linkTitle of ThunderAI does not move its card.
- `partials/header.html` shows the wordmark and then a breadcrumb:
  - it skips Home, because the wordmark already links there;
  - language stubs have no Title, so it takes the title from a translation and links that
    translation, not the stub (the wordmark too: on a stub home it links the default home);
  - links in content to a page that exists only in English (or only as a stub) use the absolute
    English path (`/thunderbird-addon-thunderai/chatgptweb_status/`), not a relative one;
  - add-on pages are siblings of `thunderbird-addons/` in `content/`, not children of it. So when
    the top-level ancestor has `addon_status`, the breadcrumb puts the `/thunderbird-addons` page
    in front. Another top-level page can name a parent with `breadcrumb_parent = "/<path>"` in its
    front matter (used by `thunderbird-addon-development-discontinued`): the parent goes in the
    breadcrumb and in the `<title>`. On a nested page, `breadcrumb_parent` puts that page right
    before the page's own title, in the breadcrumb and in the `<title>` (used by `chatgptweb_status_archive`:
    "… / ThunderAI / ChatGPT Web Status / Archive").
- `baseof.html` adds `class="home"` to `<body>` on the home page. The photo background
  (`body.home .page-shell::before`) needs this class. Areas on the photo use the fixed
  `--photo-ink` color, so the theme toggle does not change the home page.
- Mobile breakpoint: 880px (one column below it).
- Add-on sidebar (`partials/addon-nav.html`, used by `single.html` and `list.html`): shown on every
  page of a top-level section that has `content/<section>/addon-nav.json` (today only ThunderAI),
  except the section's own page and redirect stubs. The JSON holds only the structure: groups (the
  title is an i18n key, e.g. `addonNavSetup`) and entries (`page` path relative to the section,
  optional `children` and `also` = other pages that mark the entry as current). An entry links the
  page in the current language, or the default-language page when there is no translation or it is
  a redirect stub, and shows that page's `LinkTitle`, i.e. its short `Title` (a `linkTitle` is set
  only where the entry differs: "Overview" on the ThunderAI page). So pages in English only show an
  English entry in every language. To add a page: list it in the JSON. The sidebar widens the
  layout, so the reading column keeps its width.
  At 1100px and below it becomes a collapsed box above the page. Do not use `merge` on a dict
  that holds a Page: the build hangs. The "Go back" / "Next" links at the bottom of the pages stay.
- Add-on screenshots come in two versions: the dark file, and the light one with the same name in a
  `light/` subfolder. The `only-dark` / `only-light` classes in `theme.css` show the one that matches
  the site theme. `ui_button` puts a button image in a line of text, at its real size (captured at 1x).
  `themed_screenshot` puts a screenshot linked to its full-size file.
- Add-on pages: clickable links go in `.doc-grid` as `.doc-card` (bordered cards). Non-clickable
  short sections (How does it work, Privacy, Requirements) go in `.info-grid` as `.info-card`: plain
  text blocks with a side rule and a small mono label, not cards. Do not mix the two in one grid.
  `.doc-grid-3` (e.g. ThunderStats, ThunderAI) gives three equal columns and centers a lone last card with the
  same width (2 columns below 880px, 1 below 560px). `.doc-grid-single` is a separate grid with one
  centered card, max 340px wide.
- `page_lastmod` prints the page's `.Lastmod` in the page language, in a `<time>` tag (optional
  param: a `time.Format` layout, default `:date_long`). With `enableGitInfo = true` in `config.toml`
  that is the date of the last commit touching the file, so it needs the full git history:
  `fetch-depth: 0` in `hugo.yml` must stay. Uncommitted changes show the previous commit's date.
  Used by the "Last updated" note of the enterprise configuration guide.
- GitHub icon: `theme.css` puts the GitHub mark in front of every link whose `href` contains
  `//github.com/` (on `.doc-card` links it goes before `.doc-card-title`). It is a CSS mask filled
  with `currentColor`, so one icon works in both themes. No markup is needed in the content.
- External links: every other `http(s)` link outside `micz.it` gets an external-link arrow after
  it, made the same way. Links that hold only an image (the PayPal donate buttons) are skipped;
  the Weblate badge links keep the arrow.

## ThunderAI languages sync

- `content/thunderbird-addon-thunderai/languages.json` feeds `lang_list_weblate`, which sorts by
  `lang_name` itself, so the file order is only for readability: by native name (romanized
  part, before the parenthesis), last entry is the "Translate in a new language" sentinel.
- `scripts/sync-thunderai-languages.mjs` (plain Node) adds/publishes locales; run it with
  `--dry-run` to see the JSON summary. It rewrites the file with `JSON.stringify(…, null, 4)` and
  refuses to run if the file is not already in that exact format, so keep it that way.
- `credits` of an entry is a list; `lang_list_weblate` builds the text from it (link when `url`
  is set, `", "` between items, only for released languages). Items: `{ name, url?, github?,
  weblate?, first?, hidden? }` or `{ "generated": true }` ("Generated automatically").
  `hidden: true` keeps a person off the page and stops the sync from adding them again: use it
  instead of deleting an item. The sync refuses a file whose `credits` is not a list.
- Payload `contributors` (both modes): `{ locale: [{ name, email, github, weblate, url, first,
  last, strings, lines }] }`, the FULL list of every locale, not a delta, sorted by contribution
  (old `["Name"]` still accepted, kept in payload order). Merged by email, then by GitHub login
  (first = min, last = max, strings and lines summed). The credits of every locale in the payload
  are synced, released or not; the PR is the approval step:
  - an item matches a person by GitHub login, then Weblate login (also taken from a
    `hosted.weblate.org/user/<login>/` url in the payload), then profile link, then name. A
    matching item only gets the keys it lacks (a key set by hand, even to `null`, wins; `first`
    only moves earlier), except `github`: a login in the payload is always written, even on a
    hand-made item. An unmatched person gets a new item without null fields; items matching
    nobody are manual credits and stay. Nothing is ever removed;
  - GitHub always wins over Weblate: an item with `github` has `url` =
    `https://github.com/<github>` (the sync writes it, and `lang_list_weblate` links GitHub
    whatever `url` says); `weblate` stays as data only;
  - order: people of the payload by strings, then lines (descending), then name; then manual
    items in their order. `"keep_credits_order": true` on an entry keeps the hand-made order
    and only appends new names;
  - no emails, `last`, `strings` or `lines` in the file (they change every commit; the order
    already reflects them). The PR body lists them instead: "Contributions in the last event",
    one collapsed table per locale of the event (hidden people left out);
  - "Generated automatically" is never sent; it is kept and always last.
- Emails never reach the file, the PR or the logs: an email inside `name` is removed (empty name
  → GitHub login, then Weblate login, else the person is dropped), and a `url` with `@` is not
  used. `languages.json` is not published (`ignoreFiles`).
- `.github/workflows/thunderai-languages.yml` runs it on `repository_dispatch`
  `thunderai-languages` (or by hand) and keeps one open PR on branch `thunderai-languages-sync`.
  It needs "Allow GitHub Actions to create and approve pull requests" in the repo settings.
  By hand it takes `mode`, `locales` and an optional `contributors` JSON.
- `.github/workflows/thunderai-readme-dispatch.yml` runs on every push to `master` touching
  `languages.json` (e.g. that PR merged) or by hand, and sends `repository_dispatch`
  `thunderai-readme-languages` to micz/ThunderAI, whose `readme-languages.yml` rebuilds the
  README translations list from `master` and opens a PR there. Needs the secret
  `THUNDERAI_DISPATCH_TOKEN` (fine-grained PAT on micz/ThunderAI, Contents: Read and write).

## ThunderAI release badges

- `static/badges/thunderai/{release,prerelease,dev}.svg` (served at `https://micz.it/badges/thunderai/…`)
  are the version badges of the ThunderAI README: blue, orange (badge-maker named colors) and
  `#BC2997` (magenta). `dev` = `version` of `manifest.json` on ThunderAI's dev branch, shown with a
  leading `v` added by the script (`5.3.0dev` → `v5.3.0dev`).
  `.github/workflows/thunderai-release-badges.yml` rewrites them on `repository_dispatch`
  `thunderai-release-badges` (sent by ThunderAI's `update-release-badges.yml` on releases and on
  pushes to dev touching `manifest.json`; payload `{ stable, prerelease, dev, url }`) or by hand
  (inputs `stable`, `prerelease`, `dev`).
- `scripts/thunderai-release-badges.mjs` makes them with `badge-maker`, pinned to an exact version
  in `scripts/package.json` (lockfile committed, `scripts/node_modules` gitignored; the package.json
  is in `scripts/`, not at the root, so `hugo.yml` does not run `npm ci`). On a dispatch the script
  reads the payload itself (`--event "$GITHUB_EVENT_PATH"`), because a GitHub expression cannot tell
  a missing field from `""`. An empty value writes an empty transparent SVG (badge hidden); a field
  missing from the payload (older ThunderAI workflow) leaves that SVG as it is; a value that is not a
  string, or not matching `^v?[0-9]+\.[0-9]+\.[0-9]+[A-Za-z0-9.]*$`, fails the run before anything is
  written. The commit and PR title show each badge's value, `hidden` or `unchanged`.
- Like the Weblate badges workflow it opens a PR (branch `thunderai-release-badges`), or updates
  the open one, only when a file changed; the site is deployed when the PR is merged.
- ThunderAI Sparks has the same three badges in `static/badges/sparks/` (served at
  `https://micz.it/badges/sparks/…`, same labels, colors and rules), written by
  `.github/workflows/sparks-release-badges.yml` on `repository_dispatch` `sparks-release-badges`
  (sent by micz/ThunderAI-Sparks' `update-release-badges.yml`, same payload) or by hand. It runs the
  same script with `--dir static/badges/sparks` and opens its PR on the branch `sparks-release-badges`.
- ThunderAI Privacy has the same three badges in `static/badges/privacy/` (served at
  `https://micz.it/badges/privacy/…`, same labels, colors and rules), written by
  `.github/workflows/privacy-release-badges.yml` on `repository_dispatch` `privacy-release-badges`
  (sent by micz/ThunderAI-Privacy's `update-release-badges.yml`, same payload) or by hand. It runs the
  same script with `--dir static/badges/privacy` and opens its PR on the branch `privacy-release-badges`.

## ThunderAI privacy policy

- `content/thunderbird-addon-thunderai/privacy.html` shows the policy through the shortcode
  `thunderai_privacy`, which renders `assets/thunderai/PRIVACY.md` as Markdown and drops its first
  `# ` heading (the page title comes from `page_title`). A missing or empty file fails the build.
- `assets/thunderai/PRIVACY.md` is a verbatim copy of `PRIVACY.md` of micz/ThunderAI. **Never edit it
  here**: edit it in ThunderAI. `.github/workflows/thunderai-privacy.yml` writes it on
  `repository_dispatch` `thunderai-privacy` (sent by ThunderAI's `sync-site-privacy.yml` on every push
  to `dev` touching `PRIVACY.md`, payload `{ ref, url }`) or by hand (input `ref`, default `dev`). It
  reads the file from ThunderAI at that ref with the workflow token (public repo), refuses a file
  that is empty or nearly so, and opens or updates one PR on the branch `thunderai-privacy-sync`.
  The PR is the approval step: merge it when the policy should go live.

## Known quirks (not theme bugs)

- `content/_404.html` is bilingual (IT + EN) on purpose.
- The `ollama-cors-*` pages have inline `<style>` blocks for their tables. They are kept on purpose:
  overriding them breaks the borderless ollama-cors table layouts.
- ThunderAI setup guides (`guides/*`): the summary table at the top uses `class="guides"`, the
  same theme style as the comparison table in the guides index: one `<thead>` row with the labels
  and one body row with the values. Every table in the guides uses `class="guides"`, and the guides
  have no inline `<style>`.
- Table cells: `<code>` in any column but the last stays on one line (`white-space: nowrap`),
  so keys are not broken letter by letter; it wraps again below 600px. Put long values (paths)
  in the last column. `<code>` in a `<thead>` cell is not uppercased like the rest of the header.
- `chatgptweb_status.{de,es,fr,it,ja}.html` are redirect stubs (`layout = "redirect"`), so a translated
  `/<lang>/thunderbird-addon-thunderai/chatgptweb_status/` goes to the English page instead of a 404.
- The status pages used to live at `/thunderbird-addon-thunderai/status/` (and `status/archive/`):
  `aliases` on the pages and on the stubs keep those old URLs (also `/<lang>/…/status/`) redirecting.
- The ThunderAI ChatGPT Web status pages (`chatgptweb_status.html`, `chatgptweb_status_archive.html`) get their notices
  from `content/thunderbird-addon-thunderai/chatgptweb_status.json` through `status_list`: entries
  `{ date: "YYYY-MM-DD", active, text: [HTML lines] }` (`""` = blank line), newest first.
  `active="true"` (status page) shows the active ones, or "No issues present." when there is none;
  `active="false"` (archive) shows the others. To publish an issue add an entry with
  `active: true`; to archive it set `active: false` (and add the fix line to `text`).
  The pages center their header with inline CSS on `.title-block`. Each notice is an `<h1>` that
  opens and closes with `<br>`. `.content h1` in `theme.css` styles these notices and hides those
  two `<br>`. The archive page sets a smaller size inline.
- Headless Edge has a minimum layout width of about 500px. A "390px" screenshot is a crop of a
  wider page, so overflow seen in it is not real.
