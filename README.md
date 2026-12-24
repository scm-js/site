# scmjs.dev

The site around [scmJS](https://github.com/scm-js/scm-js): the home page with its three doors
(the editor, the game at `/play/`, replay analysis at `/replay/`) and the place to drop a map or
a replay, the account's library, the download list, the plugin list and the privacy page.
There is no build step. What is committed is what is served.

| File | What it is |
| --- | --- |
| `index.html` | the landing page, with a small script that adds to it |
| `plugins.html` | the plugin list, read live from the registry |
| `privacy.html` | the privacy policy |
| `stats/` | the numbers page (`index.html`, `stats.js`, and `names.js`, the editor's names for units, hotkeys and dialogs) |
| `globe.js` | the turning wireframe mark and the starfield behind it, copied from the editor's `WireSphere.tsx` and `starfield.ts` |
| `styles.css` | the editor's own palette (`src/styles/tokens.css` there) |
| `logo.svg` | the flat mark, shown until `globe.js` runs and to readers without JavaScript |
| `favicon.svg` | the same mark with a square behind it |
| `images/` | `editor.webp`, the editor picture from the guide, and `og.jpg`, the 1200×630 link preview |
| `ko/` | the Korean copies of `index.html`, `plugins.html`, `stats/index.html`, `library.html` and `replay/index.html` (see below) |
| `library.html`, `library.js` | the signed-in account's maps and replays, each with buttons that open it in the editor, the game or the replay analysis, and `Copy link`, which copies its link (making one when it has none). A map or a replay dropped on the page, or chosen with `Add a file…`, is kept on the account |
| `replay/index.html` | the Replays page, `/replay/`: where a replay is dropped, and the account's replays. The site's front-door worker passes `/replay/` here and sends `/replay/<token>`, a replay link, on to the editor |
| `open.js` | the drop zone, the sheet that asks what to do with a dropped file, and the hand-over of the file to the editor or the play page in a new tab |
| `header.js`, `header.css` | the top bar: the three doors, and its two live items (which game data this browser holds, and the scmjs.dev account). The play page loads both files too and has its bar built by the script |
| `lang.js` | remembers the language picked in the top bar, and offers the Korean page once to a browser that asks for Korean |
| `scripts/check-translations.mjs` | checks each Korean page against its English one |
| `scripts/stamp.mjs` | puts a new `?v=` stamp on every stylesheet and script address in every page. Run it after changing any of them: browsers keep those files for hours and a page for minutes, so without a new address a changed page is drawn with the old stylesheet |
| `robots.txt`, `sitemap.xml` | for search engines. The sitemap also lists `/editor/` and `/play/`, which other repositories serve |
| `llms.txt` | a short plain-text account of the site for AI assistants, with links into the docs (which have [their own](https://docs.scmjs.dev/llms.txt), listing every page) |
| `naver….html`, `_redirects` | proof of ownership for Naver Search Advisor, and the rule that serves it at its `.html` address instead of redirecting. Keep both |
| `wrangler.jsonc`, `.assetsignore` | the Cloudflare Worker that serves the site: every file but those listed in `.assetsignore` |
| `.github/workflows/deploy.yml` | deploys the site to Cloudflare on every push to `main` |
| `CNAME`, `.nojekyll` | left from GitHub Pages, which served the site until 2026-12-05 |

A new page goes in `sitemap.xml` and gets its own `<link rel="canonical">`. Both use the address
the page ends up at: no `.html`, since Cloudflare redirects `/plugins.html` to `/plugins`.

The site and the editor at `scmjs.dev/editor/` share one origin. That is how `header.js`
can read what the editor keeps in the browser: the game data stamps in the browser's
private file storage, and the session the editor's scmjs.dev plugin keeps in
`localStorage`. Signing in or out in the top bar does the same in the editor. A
signed-out visitor's page view asks the server nothing.

## Deploying

The site is a Cloudflare Worker with no script, only static files (`wrangler.jsonc`): a push
to `main` deploys it (`.github/workflows/deploy.yml`, with the `CLOUDFLARE_API_TOKEN`
secret), and `npx wrangler deploy` does the same by hand. Requests for static files are
not counted against the Workers plan's daily requests.

It answers `scmjs.dev/*`. The front-door worker (`cloudflare-link-previews`) has the more
specific paths (`/editor`, `/play`, `/replay`, `/nightly`, `/_e`, `/download`) and reaches
this one through a service binding for anything of the site's under them, such as the
Replays page. The apex's DNS record is proxied (orange cloud), and Cloudflare issues its
certificate. `www.scmjs.dev` is sent on to the apex by a Redirect Rule in the zone.

A page answers at its name with or without `.html`, and Cloudflare sends `/plugins.html` on
to `/plugins`, and a folder's name without its `/` on to the folder.

## Download links

Every link on the page is fixed. The links are `https://scmjs.dev/download/<name>` and
`https://scmjs.dev/download/nightly/<name>`, which the front-door worker
(`cloudflare-link-previews`) counts and sends on to GitHub. The stable ones go to GitHub's
`/releases/latest/download/<name>` redirect, which goes to the newest release that is not
a prerelease. The buttons never need updating and never land on a nightly. The nightly
links go to the `nightly` tag, a single prerelease whose files are replaced each night.

The worker cannot read the visitor's `scmjs.counting` entry, so where it is `off` the page's
script adds `?nocount` to every download link (`markUncounted`), and the worker passes that
download on without counting it.

The redirect only works with fixed file names. That is why the editor's
`electron-builder.yml` keeps the version out of the asset names. **The file names on this
page and the `artifactName` fields in the editor must change together, or the downloads
break.**

The script at the bottom of `index.html` is optional. It puts the version and date next
to the launch buttons (one anonymous request each to the releases API, which allows 60 an
hour per IP) and marks the table rows for the visitor's platform. Both fail quietly, and
the page reads correctly without them.

## The globe and the stars

`globe.js` is the drawing from the editor's About dialog and splash screen, ported from
`src/components/ui/WireSphere.tsx` and `src/components/splash/starfield.ts` with only the
types removed. It is a copy because this site has no build step and should not depend on
the editor's bundle. It holds still for readers who asked for reduced motion, and stops
while the tab is hidden or the hero has scrolled off.

The stars are one full-width canvas (`#stars`) across the top of the page, drawn in the
same animation loop as the globe and masked away above the launch buttons. `plugins.html`
does not load the script. Readers without JavaScript see the pink gradient on `body`.

## The plugins page

`plugins.html` fetches `scm-js/registry`'s `index.json` from raw.githubusercontent.com
and shows a card per plugin. It is the same index the editor's **Plugins ▸ Browse
Plugins…** reads, so the two match. If the fetch fails, the page says so and links to the
registry.

The index does not record two things:

- Which plugins are on by default. That list is in the editor's
  `src/plugins/defaults.ts` (`DEFAULT_REMOTE_PLUGINS`) and is copied into the `DEFAULTS`
  array in this page's script. Change both together.
- Icon addresses. A manifest's `icon` is usually a file beside it, so the page builds
  `raw.githubusercontent.com/<owner>/<repo>/<commit>/<icon>` from the entry's `repo` and
  `commit`, as the editor's loader does. An emoji is used as it is, and an icon that fails
  to load falls back to the app mark.

## The numbers page

`stats/index.html` reads `api.scmjs.dev/v1/stats` and draws it: the tilesets and sizes of
maps made and opened, edits by layer, undo, units placed, hotkeys, dialogs, the hours people
edit in, map versions, languages and plugins. The server has already added the numbers up
and left out anything too few people sent (ai-server, `src/stats/public.ts`); the page only
draws what it is given. Until the server has `stats.public.enabled` on, it answers 404 and
the page says no numbers are published yet. `?server=http://localhost:<port>` points the page
at a local ai-server.

The counts carry ids (a unit's number, a dialog's id), never names. `stats/names.js` holds
the names the page shows for them, in English and Korean, taken from the editor's own
tables and its `src/i18n/ko.json`. When the editor renames something, regenerate that file
from the editor rather than editing it by hand. An id the file does not know is shown as
the id.

The chart colours are darker steps of the site's gold and teal, checked for colour-blind
separation on the page's dark surfaces. Every chart has a table view under it.

## The Korean pages

`ko/index.html`, `ko/plugins.html`, `ko/stats/index.html`, `ko/library.html` and
`ko/replay/index.html` are hand-kept copies of the English pages. They have the same
markup, file names and scripts, with the words in Korean, and their links go to the Korean
pages where there is one. They are real pages, so search engines index them, and the first
two work without JavaScript (the numbers page needs it to read the numbers, the library its
list; the Replays page reads a dropped replay with it). The scripts take their words from the
page's `lang`. Each pair names the other with
`<link rel="alternate" hreflang>`, English is the `x-default`, and every Korean address is
in the sitemap.

**A change to an English page needs the same change in its Korean copy.**
`node scripts/check-translations.mjs` fails when a pair disagrees on an outside address
(above all the download file names) or on an element id the scripts write into, and when
a Korean page links to an English page that has a Korean copy (the language switch aside).
It cannot check the words. The bar `header.js` builds for the play page, and the account
menu's Library, go to the Korean pages for a Korean reader.

The language switch in the top bar shows the other language's name. Nothing redirects.
On the English page, `lang.js` shows a one-line offer of the Korean page to a browser
whose languages include Korean. A click on either language, or closing the offer, is
remembered. A page without a Korean copy has no `hreflang="ko"` link and offers nothing.

These stay in English on the Korean pages, and the Korean footer marks links to them
with `(영문)`:

- each plugin's name, description and tags (the registry is English only)
- the docs site
- the privacy page

Where the Korean pages use words the editor also uses, they take the editor's own Korean
(`src/i18n/ko.json` there), for example 플러그인 찾아보기, 장식물, 로케이션 and
도움말 ▸ 버그 신고 내용 복사.
