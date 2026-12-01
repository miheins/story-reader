# Folio: handover

Everything you need to pick this project up again. The user guide is in [README.md](README.md); this file covers how it's built, where things are, and what's still open.

*Last updated 16 Nov 2026.*

## At a glance

| | |
|---|---|
| **What it is** | A reader that turns article links into Instagram-style stories: one paragraph per slide, typography first. Queue, reading lists, categories, notes, card stack. |
| **Live site** | https://miheins.github.io/story-reader/ (GitHub Pages, deploys from `main` in about a minute) |
| **Repository** | https://github.com/miheins/story-reader (public) |
| **Design file** | Paper: [Article Folio](https://app.paper.design/file/01M6429AMHNHA15K5JK8ZC36AA). Page *v2 · Product Starter* (added 6 Nov) is the current design: mobile stack and list, text slide, cover, settings, menu and note sheets, desktop slider, and a tokens board, built on the `--ps-` tokens. A dark row underneath (stack, list, text slide, settings, desktop slider) uses `--ps-dark-*`; Paper tokens hold one value each, so dark is a separate token set. Pages *Screens* and *Design system* are the original v1 (blue accent, Hanken Grotesk), kept for reference. |
| **Claude artifact** | Retired. An early preview copy on claude.ai; it isn't updated any more, because it can't load the design system's files or the licensed fonts. |
| **Stack** | One HTML file, no build step, no framework. Product Starter design system (`styles/product-starter/`). Newsreader from Google Fonts for reading. Jina Reader for fetching articles. |

## Where things stand

**Working**
- Paste links; each plays as a story with one paragraph per slide. By default every slide uses the reading size (*Aa* → *Slide text* → *Same size*); *Larger when short* steps short paragraphs up (1×–1.85×). Long paragraphs split between sentences.
- Overview as a **card stack** (default) or a **list**, with a toggle. On desktop (720px and wider) the stack becomes a **horizontal slider** of wider cards.
- **Reading lists**, each with its own address (`#list-<slug>`). The switcher is hidden; on desktop **L** shows it.
- **Categories** with six colours, a filter to highlight one, and **Read next** that respects it.
- **Notes** per slide, collected in the Notes tab with the passage each refers to. Copy all as text.
- Article addresses (`#read-<id>`), so Back, Forward and reload all behave.
- Installable on the home screen with the AF monogram icon.
- Article extraction from the page's `<article>` via Jina Reader's HTML, with markdown and paste-in fallbacks (text or page source).
- **Lists online**: lists stored in this repository, editable only after unlocking with a passphrase. Built and switched on, but **not yet set up or tried against real GitHub**.

**Switched off or hidden (kept in the code)**
- `SHOW_LOCK=false`: the **Lock** button in the online section.
- `ONLINE`: currently `true`. Setting it to `false` turns the whole online feature off and goes back to device-only.

## How the code is laid out

Everything is in `index.html`. Search for these section markers:

| Marker | What's there |
|---|---|
| `Library` / `Reader (story)` / `Sheets` (CSS) | Folio's styles on top of Product Starter. Folio's token aliases and accent are at the top of `<style>`; component placement is under *Product Starter components in Folio's layout*. The desktop layout (the same narrow column, centred, no frame) is the `@media (min-width:720px)` block. |
| `Settings` | Typeface, size (six Aa buttons: 16, 19, 22, 25, 28, 31 px; default 22 px unless the reader picked one, `sizeSet`), slide text, line spacing, theme, auto-advance. |
| `Queue` | Queue model, list view rendering, drag-to-reorder, adding links, clear finished. |
| `Categories` | Category model, filter chips, row dropdown, menu editing, home-screen install. |
| `Card stack view` | Stack rendering, swipe and keys, the `VIEW` toggle. On desktop, `renderSlider()` replaces the stack (see *Desktop slider*). |
| `Reading lists UI` | List switcher (L, with *Manage …*), menu list management. |
| `Data layer` | `Repo` (named commands for lists and articles) and `can()` (the one permission check). The seam for Supabase; see [docs/supabase.md](docs/supabase.md). |
| `List admin` | `#admin-<slug>`: name, items, notes, move to, remove, delete list. |
| `Supabase` | Lists unlocked by a key, no accounts: `sbRpc`, `sbPushList` / `sbApplyList`, `sbUnlock`, `sbPublish`, the menu section, the unlock sheet, the admin page's *Online* section. Set-up, protection and limits: [docs/supabase.md](docs/supabase.md); tables and functions: `supabase/schema.sql`. |
| `Lists online` | GitHub storage, encryption, owner set-up and unlock, read-only mode. Flags `ONLINE` and `SHOW_LOCK` are near the top. |
| `Notes` | Notes model, Notes tab, note sheet. |
| `Parsing` | Jina fetch, HTML and markdown to blocks, `clean()` (keeps only the main reading text). |
| `Story building` | Fits each paragraph to the largest size step that fits the slide. |
| `Reader` | Slides, progress bars, timer, gestures (tap, swipe, hold, swipe down). |
| `Routes` | Addresses: `#list-<slug>`, `#admin-<slug>`, `#read-<id>`, `#notes`. Back-button handling. |

**The list admin changes data only through `Repo`**, and checks permission only through `can()`; new list or article features should do the same, so the Supabase move stays a matter of re-implementing those two. Underneath, **every change to queue, list or category data goes through `edit(message, fn)`.** It applies `fn` here at once and, when unlocked online, queues the same `fn` to run against the latest file on GitHub. New features that change those lists must use `edit()` too, or their changes won't sync.

## Design system

**v3 (7 Nov 2026), from the user's own edits in Paper** (page *v2 · Product Starter*, artboards *v3 · Overview — Stack*, *v3 · Overview — List*, *v3 · Sheet — Note*):
- Hand-drawn blackletter **Folio** wordmark (inline SVG, `currentColor`); the visible app name is now *Folio*. The stored-password label and encryption metadata still say *Article Folio* on purpose, so saved logins keep working.
- White ground (`--bg:#FFFFFF`; dark keeps the kit's dark ground), moss-green accent `#304F0C` (covers, reader avatar, small accent text; dark accent text `#8FB860`), **ink cards** (`--card` = text colour, so they invert in dark), 2px small radius.
- Adding links moved from the top of the page into an **Add new item** sheet (*Add to list*, *Add and read*); the reader-service note moved there too. *Read next* as a separate button is gone: the top card is the next article.
- Full-width view toggle; category filters only in the list view, as small mono chips; no *Up next* pill; borderless deck arrows; no swipe hint.
- List rows: vertical-dot drag handle, mono site, serif title, category as a mono chip (tap to change), status with reading time, a thumbnail when the article has an image, and remove. Opening the original moved to the reader only.
- **Undo** after remove, clear finished and category delete: the notice sits at the bottom on every screen size, names the article, has a filled *Undo* button, and stays 8 seconds (paused while hovered or focused).
- **Just link** (Add panel): an article with `kind:'link'`; `fetchLinkMeta()` reads `og:title`, `og:image` and `og:site_name` through the reader service and stores them on the article (`title`, `img`, `site`), so they sync with Lists online. Opening goes to the original page and marks it opened; *Read next* and the reader's next-article offer skip links. The last choice is remembered (`folio.addKind`).
- **Remember** (reader, bookmark in the top bar on text and image slides): keeps the passage as a note with no text (`like:true`); shown as *Remembered* in Notes; syncs with online lists.
- The L switcher also offers *Add an article to …* and, with Supabase connected, *Unlock a list…*.
- Quoted passages (note sheet, Notes tab) sit on soft green; text fields have an ink outline; note-sheet buttons are equal width.
- Decisions that depart from Paper: list status text is 11px, not 8px, and the site label 10px, not 9px, for legibility; the tab shows the open list's name ("Reading list" by default), so switching lists is visible on phones.

The interface uses **Product Starter** from the private starter kit (`miheins/starter-kit`, `design-systems/product-starter`, copied at commit `8a9b920`).

- **Files:** `styles/product-starter/tokens.css`, `bundle.css` and `fonts/`, loaded in the `<head>` before Folio's own styles. Don't edit them here; re-copy them from the kit when it changes.
- **Fonts:** the kit's own fonts (Labil Grotesk, GT Alpina Typewriter) are web-licensed to More Yum and are **not** included, so the repository can stay public. Folio overrides `--font-sans` with **Inter** (Google Fonts) and `--font-mono` with **Bitcount Single** (bundled in `styles/fonts/`, SIL OFL), set to medium weight with round pixels (`ELSH` 100). It's the free Google Fonts version of the *Bitcount Mono Single* used in Paper. Compagnon is still in the kit's `fonts/` folder but no longer used.
- **Theme:** the kit switches on `data-theme="light|dark"` on `<html>`. Folio's *Auto* setting follows the system and sets that attribute; a small script in the `<head>` sets it before first paint.
- **Folio's layer** (top of the `<style>` block): Folio's older token names (`--fg`, `--muted`, `--rule`, `--chip`, `--sheet`, `--ink`) are aliases of the kit's semantic tokens. The only colours of Folio's own are:
  - `--accent` `#EA0000` (fills, covers, cards) with `--on-accent` white (4.7:1);
  - `--accent-text` for small red text: `#C80000` light (5.7:1), `#FF5C5C` dark (6.2:1), because `#EA0000` itself is just under 4.5:1 as small text;
  - category colours `--c1`…`--c6` (`--c2` is graphite; rust was too close to the accent).
- **Type:** Inter for the interface and the wordmark, Compagnon for labels (`.st-field__label`, `.kick`, badges). The story slides keep **Newsreader**; the reader's sans option is Inter. The kit's weight scale (400, 500, 600) is kept, with text at 14px or smaller at 500. Inter's 400 is Regular, slightly heavier than Labil's Light, so the interface reads a little bolder than the kit's showcase.
- **Components** are built as plain HTML with the kit's `st-` classes (no React): Button, IconButton, TextField, Textarea, Select, Checkbox, Switch, SegmentedControl, Tabs, Toast, StatusMessage, StatusBadge, EmptyState, Spinner, Card, and Dialog styling for the sheets. Icons use the kit's paths (24px grid, 1.75 stroke) through `ic(name)`; a few extra icons (menu, list, stack, external) follow the same rules.
- **Folio's own** (no kit equivalent): story slides and reader controls, the card stack, coloured category chips and row dropdowns, drag handles, the size stepper, the paste box.
- The slide container class is `.slide-body`, not `.body`, because the kit's `tokens.css` defines a global `.body` text style.

## Desktop slider

- At 720px and wider, the card stack is shown as a horizontal row of cards (`.slider`), from the kit's Carousel slot: **Blossom Carousel** `@blossom-carousel/core@1.1.9`, loaded from jsDelivr only on mouse or trackpad devices (`hover: hover` and `pointer: fine`). It adds mouse dragging with momentum and snapping. Version is in `BLOSSOM_V`.
- Without Blossom (touch-screen laptops, or if jsDelivr fails) the row still works with native sideways scrolling and snapping; nothing breaks.
- The row breaks out of the narrow column to the window edges; the first card lines up with the column. Cards are `clamp(440px, 36vw, 560px)` wide.
- Controls: ← → buttons and arrow keys scroll one card; click or Enter opens a card. A drag of more than 6px doesn't open.
- Phones keep the swipeable stack. The tests stub `matchMedia`, so they cover the stack only; the slider was checked in a browser at 1440px (light and dark: drag, buttons, click to open).
- **Licence note:** npm lists Blossom as MIT, but the package's `LICENSE` file is Apache 2.0. Both permit this use; the kit's entry (`entries/0001-blossom-carousel.md`) says MIT and should be corrected.
- Blossom's own agent skill (`npx skills add https://blossom-carousel.com`) installs on a local machine only and wasn't installed.

## Where data lives

**On each device (`localStorage`)**

| Key | Contents |
|---|---|
| `folio.queue` | Articles: id, url, title, site, list, category, plus this device's status, position and progress |
| `folio.lists`, `folio.alist` | Reading lists (id, name, slug, old slugs) and the open one |
| `folio.cats`, `folio.filter` | Categories and the selected filter |
| `folio.notes` | Notes (article, position, quoted passage, text, time) |
| `folio.c.<id>` | Cached, cleaned article text |
| `folio.settings`, `folio.view`, `folio.tab` | Reading settings, stack or list, current tab |
| `folio.canFetch` | Whether this copy can reach the reader service (paste mode otherwise) |
| `folio.remote` | Last copy of the online lists, for instant start-up |
| `folio.owner` | The decrypted GitHub token while unlocked (30 days or the session) |
| `folio.stash`, `folio.stashDone` | This device's own articles, kept aside until first unlock so they can be merged |

**In the repository (only once Lists online is set up)**
- `data/folio.json`: `{ v, updated, lists[], categories[], articles[] }`. Articles hold `id, url, title, site, list, cat?, added`. No progress or notes.
- `data/owner.json`: the GitHub token encrypted with the passphrase (PBKDF2-SHA256, 600,000 rounds, AES-256-GCM, random salt and IV). Safe to be public, provided the passphrase is strong.

Article ids are a hash of the URL, so the same link has the same id on every device.

## Working on it

- **Edit `index.html` directly**, then push to `main`. Pages redeploys in about a minute.
- **When the online lists are in use, the app commits `data/folio.json` itself.** Pull before pushing (`git pull --rebase`) to avoid conflicts.
- **Tests** (simulated browser, about 30 seconds): `cd tests && npm install && npm test`.
  - `routes`: article addresses, Back, Forward, close, opening an article link directly.
  - `stack`: stack default, flipping, toggle, opening.
  - `lists`: list addresses, the L key, opening a list link directly, unknown lists.
  - `link`: Just link saves title, image and site from Open Graph, shows *Link* and a thumbnail, opens the original page.
  - `admin`: `#admin-<slug>`, rename (address follows), move and remove with Undo, notes, the L switcher's *Manage*, Back.
  - `supabase`: a stand-in for the database functions, two devices: put online, wrong admin key, unlock by address and key, private lists stay private, removal and rename travel, key change locks the other device, missing set-up.
  - `remember`: Remember on a slide, the Notes tab, *Add an article* in the L switcher.
  - `online`: a stand-in for GitHub across four devices: set-up, publish, visitor read-only, unlock and merge, wrong passphrase, simultaneous adds, opening a list link on a fresh device.
- **Design round trip:** edit in Paper, preferably by changing tokens, then ask Claude to "pull the Paper changes". It reads exact values from the file, not screenshots.

## Open items

0. **First real Supabase run.** The SQL passed on a local Postgres and the app passed against a stand-in, but nothing has touched a real project. Needs: a project, `supabase/schema.sql` run, an admin key set, then Connect and *Put online*.
0. **Keyboard and sheets on a real phone.** Sheets now lift above the on-screen keyboard (visual viewport, `--kb`); untested on a device.

1. **First real set-up of Lists online.** Only tested against a stand-in for GitHub. Watch for: the token check, the first publish, and unlocking on a second device. If something fails, note the exact error text.
2. **Article extraction for itsnicethat.** Reworked to read `<article>` from Jina's HTML. Not yet confirmed on the live page. It also depends on Jina accepting the `X-Return-Format` header from a browser; if not, it silently falls back to markdown.
3. **Swipe feel on a real phone** (stack and reader). Thresholds: 25% of the width, or a fast flick.
4. **Mobile list switching.** With the switcher hidden, phones switch via ☰ → Reading lists, or by bookmarked list addresses. A tappable list name may be needed.
5. **Repository rename** to `article-folio`. Changes the site address to `…/article-folio/`. Saved data survives, because it's tied to `miheins.github.io`, not the path. Update the README link at the same time. Can only be done in GitHub Settings.
6. **Large icon (512px)** is upscaled from a 420px source and slightly soft. A larger or SVG monogram would fix it.
7. **Rate limits.** Visitors who aren't signed in get 60 GitHub requests an hour from each connection; beyond that the app shows the published copy, about a minute behind.
8. **Notes and progress are per device.** Syncing them would need private storage, not the public repository.
9. **Dark theme in Paper** is a parallel `--ps-dark-*` token set, not a mode switch. Change a colour in both sets.
10. **Paper v1 leftovers.** On the v1 *Screens* page, *Menu: unlocked* is still only a header. The v2 page has complete menu and note sheets, so v1 can stay as it is. Still missing from v2: dark versions of the cover, menu and note sheets (structure is identical to light), and the menu's owner states (unlocked, setup).
11. **Slider on a real desktop.** Check the drag feel on a trackpad and mouse, and that jsDelivr loads (the build was tested with a local copy of Blossom 1.1.9).

## Decisions so far, and why

- **Single file, no build:** easy to host, easy to hand to Claude, nothing to install.
- **One paragraph per slide, with a fixed size scale:** feels like a story, and the steady scale keeps the rhythm.
- **GitHub as the database:** you already have it, no new service, every change is versioned. The cost is that lists are public.
- **Passphrase rather than an account:** no sign-up. The token is encrypted in the repository; lose the passphrase and you set up again with a new token.
- **Repository name kept as `story-reader` for now,** even though the app is called Article Folio.

## Resuming with Claude

Start a conversation, attach or link this repository, and say: *"Read HANDOVER.md in miheins/story-reader and continue with Article Folio."* For design work, also share the Paper link above.

## Note button position
- `S.notePos`: `'bottom'` (default, green round `#noteFab` in `.frame`, outside `#stage` so it never triggers tap/swipe) or `'top'` (`#noteBtn` in the reader bar). Set via `#segNotePos`; applied as `html[data-notepos]`, CSS hides the other button. Both call `openNote(null)`; badge mirrored in `#noteCount2`.
- Green line (`.frame.noted`) shows for written notes and remembered slides (`n.text||n.like`).

## Same article in several lists (copies)
- An article can sit in several lists as independent copies (own progress, own notes). Admin → Manage list → "Move or copy to" → Copy. Adding a link that already lives in another list adds a copy to the current list; adding it twice to the same list is refused.
- Ids: the first copy keeps `hash(url)`, copies get `hash(url + '|' + listId)` (`idFor`). Supabase needs no change: `folio_articles` is keyed by (list_id, id).
- `Repo.copyItems(ids, to)` skips articles whose URL is already in the target list, copies the cached text, returns an undo.
- Notes belong to one list: `noteList(n)` = the list of the article the note sits on, else `n.list` (stamped on new notes), else the first list. The Notes tab, its count and "Copy all as text" show only the open list's notes; switching lists re-renders them.

## "Why I added this"
- Optional field in Add new item (`#why`, max 280 chars), saved as `item.why` on every link added in that go. Shown in italics under the headline in list rows (`.qwhy`) and on stack cards, where it replaces the pulled opening line (`.cwhy`). Deck is taller: `clamp(340px,50vh,460px)`.
- Supabase: `folio_articles.why` (needs the updated schema.sql); changing it needs the admin key, like other article fields.

## Sharing (public / unlisted / private, start page)
- `folio_lists.visibility`; `folio_open(ref, key)` opens public/unlisted lists with an empty key (`write:false`), else needs the pass phrase (`write:true`). `folio_directory()` lists public lists. `folio_set_visibility` (admin). No lock-out (dropped: it let anyone lock a list for everyone); instead `genPhrase()` makes five-word phrases from `WORDS` (~52 bits) and the database needs ≥16 characters. All API functions return `{error}` instead of raising; `sbRpc` turns that into a thrown error with `.code`.
- Client: a list opened without the phrase has `l.open=true` and no entry in `SBK`; `sbOnline()` includes it for pulls, `sbPushList` skips it; `sbReadOnly(l)`. `notesLocked(listId)` opens the unlock sheet in 'write' mode before any note or Remember.
- Unlock sheet modes (`openUnlock(ref, mode)`): 'open' (name + phrase), 'link' (phrase only, neutral, no list name), 'write' (phrase to add notes).
- Start page: `#start`, `openStart()/closeStart()`, shown automatically on a first visit (`FIRST_VISIT`: nothing saved on the device) when Supabase is configured.

## Reader drawer
- Opening an article: the reader (`#reader`) is a card that springs up from below to 20px under the top (12px on phones), 1.1s ease-out, then (`.full`, after 750ms) grows to fill the screen in .6s. The card shape is a `clip-path` plus a shift on a reader that stays full-screen, so slides never re-lay out; the list behind blurs (`#rdim`, also closes on click) and `#lib` shrinks to 93% about the middle of the screen (`html.rback`). Closing drops it in .6s (ease-in) and the list grows back a beat later. Swiping down pulls the whole drawer; past 110px it closes.
- `drawer(on)` inside `showReader`. On close, `reader.hidden` is set at once (the app's logic reads it) while `.closing` keeps it on screen for 750ms. Reduced motion: no animation.
