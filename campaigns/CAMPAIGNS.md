# Campaigns — Cadenza Arthouse

**This is the one place that says what a campaign is on cadenzaarthouse.com, how a campaign
folder is shaped, and what `campaign.json` must contain.** `PUBLISHING.md` at the repo root
governs articles; this file governs `/campaigns/`. Registered in CAMT's
`DOCUMENTATION_REGISTER.md`. Created 2026-09-02, on the owner's instruction, with the first
campaign (0001, the Cadenza Arthouse Instrument Library).

> **Cadenza Arthouse is Frankie Mohammed's company. He owns it.** The business is named
> **"Cadenza Arthouse" — always both words**, never "Cadenza" alone. A client or a venue is a
> *field on a record*, never the identity of the work: a campaign page never names a client
> school, district, venue or organization in a heading, and names one in the body only when the
> campaign is genuinely about it. Full statement: `F:\README.md`.

---

## 1. What a campaign is

A campaign is a **story with a number on it**: a concrete objective, a first-person account of
why it matters, and Square checkout links that let a stranger put money on it. The
buttons open Square's own checkout page. It is an **appeal, not reporting** — every campaign page says so in its meta line
(`Campaign · first-person appeal`) and in its closing note, so a reader never mistakes it for
journalism (CAS §12.6, type of work).

The system is called **Campaigns**, not fundraising. Fundraising describes the money; a
campaign is story + objective + audience + money + outcome. The first campaign funds
instruments; later ones may fund a photography project, an archival preservation job,
equipment, or a specific person's need the publication has come across.

**Square is the payment processor. Cadenza Arthouse owns the campaign.** Square is
authoritative for what was actually paid; the campaign record is authoritative for what the
campaign is, what it set out to do, and what it did.

**0001 changed its objective on 2026-12-05, on the owner's direction in session.** It began as ten
flutes for a class he taught at a Houston middle school. He stopped teaching that class on
2026-12-04, so the same campaign, at the same address, is now three loaner flutes for people of any
age who want lessons with him and have no instrument. What changed: title, summary, goal (345.00,
an estimate from the 2026-09-25 price, to be priced again at checkout), `objective.count` (3), the
story, and the share image (a new filename; the old `share-card.jpg` stays). What did not: the id,
the address, the five Square links and their titles, the ledger, the game. The page says in its own
text that it was rewritten and that earlier gifts count toward the three flutes. It does not invite
those givers to write in (owner, 2026-12-05: "i'm not inviting people to communicate"). The same
day he ruled that how the money moves is explained once, on the section page, and not repeated on
an individual campaign: a campaign's "About this page" note says it is an appeal and links to
`/campaigns/` for the rest. The JSON
example in section 3 keeps the original title as an example of shape only.

## 2. Folder structure

Campaigns are sequential numbered folders under `/campaigns/`, four digits, zero-padded —
the same convention as articles at the root, chosen by the owner so every campaign is one
self-contained folder.

```
campaigns/
  index.html          ← section landing; auto-discovers NNNN/ folders (§5)
  campaigns.css       ← the section's styles (style.css still supplies masthead + type)
  CAMPAIGNS.md        ← this file
  0001/
    index.html        ← the campaign page (§4)
    campaign.json     ← THE RECORD — canonical, machine-readable (§3)
    share-card.jpg    ← the share image, 1200×630 (Open Graph / cards), NAMED BY the record's
                        `share_image` (§3). NEVER overwritten: link-preview scrapers and the Cloudflare
                        edge cache by URL (query strings ignored), so a changed card gets a NEW filename,
                        the record is pointed at it, and the old file stays where it is. 0001's first
                        card was thumb.jpg (2026-09-02), retired 2026-09-26 because it carried a dollar
                        figure that moved; a share image states no figure.
    randy.png         ← 0001 only: Randy for the game's share picture (296×600)
    flutiecats.js     ← 0001 only: the Flutie Cats flying game (§4)
    images/           ← optional photographs; same publication rules as articles
```

The section index and the campaign page both read `campaign.json` at load. **`campaign.json`
is the authoritative campaign data. The HTML must not contain an independently maintained copy
of any financial or progress value** — the page renders those from the record and shows
"unavailable" if it cannot. The one thing the HTML does carry is the give buttons' `href`s,
because a stranger must be able to pay with scripts off; each must equal the `url` of a tier in
the record, and the ADR-0011 manager's repo scan is what catches a mismatch.

## 3. `campaign.json` — the record (schema_version 2)

```json
{
  "schema_version": 2,
  "id": "0001",
  "title": "Three flutes. For people who want to learn and do not have one.",
  "summary": "One or two sentences. Reused by the section index card and by CAMT.",
  "share_image": "share-card.jpg",
  "author": "Frankie Mohammed",
  "status": "active",
  "created": "2026-09-02",
  "closes": null,
  "goal":      { "amount_cents": 100000, "currency": "USD" },
  "objective": { "label": "flute", "count": 10 },
  "progress":  { "raised_cents": 0, "successful_contributions": 0, "as_of": "2026-09-03T02:19:05Z", "source": "manual" },
  "funding": {
    "provider": "square",
    "tiers": [
      { "label": "$25",  "description": "A quarter of a flute", "amount_cents": 2500,  "url": "https://square.link/u/<code>", "square_link_id": "XXXXXXXXXXXXXXXX" },
      { "label": "$100", "description": "One flute",            "amount_cents": 10000, "url": "https://square.link/u/<code>", "square_link_id": "XXXXXXXXXXXXXXXX" }
    ]
  },
  "beneficiary": { "program": "Cadenza Arthouse Instrument Library" },
  "outcomes": []
}
```

| Field | Required | Consumer | Notes |
|---|---|---|---|
| `schema_version` | yes | everything | Integer. **Additive-only**: fields are added, never renamed, removed or repurposed. Bump when a field is added. 1 → 2 on 2026-09-26 for `share_image`. |
| `id` | yes | index, page, CAMT | The folder name. Stable identity; the title may change, the id never does. |
| `title` | yes | index card, page | The headline. |
| `summary` | yes | index card, CAMT | One or two sentences. |
| `share_image` | no | index card, page meta | The filename of the campaign's share image inside its folder, e.g. `share-card.jpg` (1200×630; the page's `og:image`, `twitter:image` and JSON-LD `image` name the same file). **The record names its own picture** because the filename is allowed to change: a share image is never overwritten (scrapers and the edge cache by URL), so a changed card gets a new filename and the record points at it. Absent, the index falls back to `thumb.jpg`, the convention before this field existed (0001 used it 2026-09-02 to 2026-09-26). Added 2026-09-26, after 0001's card was replaced and the index template was found hardcoding `thumb.jpg`: a rule the code cannot express is a rule that gets broken by someone following the code. |
| `author` | yes | page meta, CAMT | The person whose first-person account the page is. |
| `status` | yes | index (ordering + label), page | `active` · `funded` · `closed`. `funded` = goal reached, still accepting; `closed` = no longer accepting. |
| `created` | yes | CAMT | `YYYY-MM-DD` the campaign went live. |
| `closes` | yes | CAMT, page (future) | `YYYY-MM-DD` or `null`. Null means open-ended. |
| `goal.amount_cents`, `goal.currency` | yes | index, page | The money target, in cents. **The goal is the gross figure to raise, Square's fee included** (since 2026-09-26, 0001's correction): a goal set at what the purchase costs comes up short by the fee, because the goal is what people give and the cost is what arrives. The story states the net cost, the fee, and the gross goal, in that order. The page shows cents when the goal has them. Compute the gross from the figure on the real checkout, not from a model of it, and round Square's fee half-up to the cent (its real payments prove it). |
| `objective.label`, `objective.count` | no | index, page | What the money buys, countable. **Deliberately separate from the goal**: the schema does not assert that `goal ÷ count` is the price of one unit — that figure belongs in the story. Omit the block for a campaign with no natural unit; the page then shows a percentage. |
| `progress.raised_cents` | yes | index, page | What has come in. **Square is the truth; this is a dated copy of it.** |
| `progress.successful_contributions` | yes | page, CAMT | Count of **completed Square payments** against the campaign's links — not people, not attempts. Named precisely so it is never read as either. |
| `progress.as_of` | yes | page | ISO-8601 UTC. Shown on the page as "Figures as of …", so a reader can see how current the number is. |
| `progress.source` | yes | CAMT | `manual` (a person copied it from Square) or `square_ingest` (CAMT wrote it from the campaign ledger — the live path since 2026-09-09, §7). No field was renamed for that change. |
| `funding.provider` | yes | CAMT | `square`. A campaign has one provider. |
| `funding.tiers[]` | yes | page buttons, CAMT, `jobs/square_links.py` | `label` (the amount as shown), `description` (what the amount means, in words), `amount_cents`, `url`, `square_link_id`. `url` is `https://square.link/u/<code>` with no tracking parameters — the `<code>` is the identity the ADR-0011 registry is keyed on, so the manager's repo scan finds it. `square_link_id` is Square's own payment-link id, kept so the V2 ingest can match orders to a tier without parsing URLs. **A `url` whose code is not in the registry with `tested: true` may not be published.** |
| `beneficiary.program` | yes | CAMT | Which Cadenza Arthouse program receives the outcome. Free text today; becomes a registry pointer when programs are minted. |
| `outcomes[]` | yes (may be empty) | page ledger, CAMT | Append-only. Each entry: `{ "date": "YYYY-MM-DD", "type": "purchase" \| "loan" \| "return" \| "gift", "quantity": 10, "unit": "flute", "note": "…" }`. **Never edit or delete an entry; append a correcting one.** Loan tracking beyond this list is not V1. |

**Every field has a consumer or a documented future contract.** Do not add a field because
"everything has a kind"; the folder already says this is a campaign.

## 4. The campaign page

Copy `0001/index.html` and change the content. The page is:

1. Kicker (`Campaign NNNN · <program>`), headline, lede, meta line — the meta line **must**
   carry `Campaign · first-person appeal` (or another honest type), the author, and the start date.
2. **The goal block above the fold** — raised, goal, percent of the goal (never a count of units; those come only from `outcomes[]`), progress bar, status, "Figures as of".
3. **The give tiers** — one `<a class="cmp-tier">` per Square link. A stranger must be able to
   give from this block without scrolling past it.
4. The story, in `.cmp-story`. Headed sections; the author's own observations; no claim that
   could damage a named party without the CAS §12 treatment.
5. **Where the money goes** — a list, including the processing fee and what happens over goal. Since 2026-09-26 it also states what each tier delivers after the fee (the give tiers' labels say the same), the smallest amount asked for and why, and a real way out for anyone who would rather not give: play, share, and that is enough. **No copy may imply a fixed price per unit** once the unit is bought in a batch; the story carries the arithmetic.
6. **The ledger** — rendered from `outcomes[]`, "No purchases yet" until there are some.
7. The italic provenance line (who wrote it, from what, over what dates, what is deliberately
   not named) and the "About this page" note that says a campaign is an appeal, not reporting.

`?thanks=1` on the URL shows the thank-you block; every Square link's `redirect_url` points
back at the campaign page with that parameter.

**0001 only: the Flutie Cats flying game** *(added 2026-09-18, at the owner's request)*. Between
the goal block and the give tiers, 0001 carries a small game: `flutiecats.js`, with its styles
in the page's own `<style>` block. It is not part of the template: a campaign copied from 0001
drops the `fc-embed` section, that `<style>` block and the script tag unless the owner asks for
the game there too. What it must keep doing: stay hidden with scripts off; run and sound nothing
until the visitor presses Play; take keys and touches only while it has focus and a game is
live; store nothing in the browser; never cover, move focus to, or change the give tiers.

**The high-score table** *(added 2026-09-24, at the owner's request: a table that persists, so a
score with initials on it stays there for everybody to see, with the date)*. Under the game's
score line the page shows the top ten scores made on it, and a run that makes the ten opens a
small form for the player's initials (Save or Skip). The table lives outside the repo, because
the site is static: the Cloudflare Worker **`campaign-board`** (CAMT `shell\campaign-board.worker.js`,
deployed by `shell\campaign-board.ps1`) answers `GET` and `POST /campaigns/NNNN/board` from a KV
namespace, one key per campaign. **That is the game's only network traffic**: one read when the
script starts, one write when a run ends (the lifetime counters, below), one write when a player
saves, and nothing else. What crosses and what is kept: initials (one to three letters or digits,
upper-cased), the score, and the moment the server received it. No name, no address, no cookie,
no browser storage. Three characters identify no
student, which is what keeps the table inside "What may not appear" below; the Worker also
refuses a short list of initials nobody should read on a page that takes money. If the Worker
is unreachable the game plays as before and the table says the scores are unavailable. The
score is the browser's word (the Worker bounds it and checks the request came from this site,
no more); this is a classroom board, not a contest with a prize. To remove an entry, edit the
KV key `board:NNNN` in the Cloudflare dashboard. A campaign copied from 0001 that keeps the
game also needs its own route bound: run the deploy script with its number.

*Look and the shortcut (2026-09-24, owner's ask):* the score line, the initials entry and the
table sit in one dark "cabinet" panel under the canvas, in the arcade pixel font Press Start 2P
(added to the page's existing Google Fonts request; monospace fallback), with 1st/2nd/3rd in
gold, silver and bronze and the player's new row blinking (`prefers-reduced-motion` stops it).
The cabinet also carries **Save to home screen**: `manifest.json` in the folder (scoped to this
page, `start_url` back to the game, the Flutie Cats icons copied beside it) lets Chrome, Edge and
Android install the page as "Flutie Cats"; the button opens that prompt where the browser offers
one and otherwise shows the device's own one-line instruction. Hidden when already installed.
No storage and no request beyond the manifest link in the head.

*Lifetime counters (2026-09-24, owner's ask: "how many times, and lifelong stats the game has
total", updated every time somebody plays):* one line under the table, for everybody who has ever
played here: flights, time in the air, trees cleared, flaps. The same Worker keeps them, in a
second KV key per campaign (`stats:NNNN`, four whole numbers only ever added to). Every run posts
one record when it ends, scored or not: seconds in the air, gates cleared, presses, each bounded
by the Worker. Nothing in it says who flew. The line is hidden until the first run and whenever the
Worker is away.

*Share (2026-09-24, owner's ask: a share button with a picture of the score, for X, Facebook and
TikTok, with a rotating outrageous headline):* after a run that scored, the cabinet shows a
1200×630 picture drawn in the browser on a canvas: Randy in his suit with his flute (`randy.png`
in the folder, the same art flutiecats.com uses for him), a headline picked at random from a
short list in `flutiecats.js` ("This game is so infuriating I can't believe it's free", and so
on), the score, the initials if they were saved, and this page's address. **The picture never
leaves the browser until the visitor presses a button, and the page loads no social script.**
*Share…* opens the device's own share sheet (Web Share), with the picture attached where the
browser allows files (phones; the sheet then offers X, Facebook, TikTok and the rest). *X* and
*Facebook* on a device without that open the site's own compose page in a new tab with the text
and the link, after saving the picture to the visitor's downloads so it can be attached. *TikTok*
has no web compose page: on a phone it is the share sheet, elsewhere the saved picture and a
one-line hint. *Save picture* saves it. The headline list is the only editorial text in the
feature; keep it family-safe, this is a page that asks strangers for money, and never let it name
a student, a school or a district (below).

### What may not appear on a campaign page

- **A student's name, photograph, voice, quote, or anything that identifies one.** The
  education program's `internal_only` gate is untouched by campaigns (arts program rulings
  R2, R6–R8; CAS §9.13).
- **A client, district or venue as identity** — not in the kicker, headline, or a heading, and
  not in the body unless the campaign is genuinely about that organization and CAS §12.3
  (seeking comment) has been satisfied for any claim that could damage it.
- **The bare word "Cadenza."**
- **A photograph from an archive event whose `publication` is `internal_only`.** The share
  image for 0001 is a typographic card with the master logo for exactly that reason.

## 5. Discovery

`campaigns/index.html` lists `campaigns/NNNN/` folders through the GitHub contents API (the
same call the homepage uses for articles), falling back to probing `0001/campaign.json`,
`0002/…` in sequence if the API is unavailable. It reads each `campaign.json` and orders cards
**active → funded → closed**, newest first within each. Nothing is registered by hand.

## 6. Square links — governed by ADR-0011

- **Only reusable links, and only the Square Dashboard makes them.** *(Amended 2026-09-18, in the
  open.)* This rule used to say "only reusable `quick_pay` links", on the belief that an API-made
  `quick_pay` link is reusable. It is not. Square's Quick Pay Checkout documentation: "The buyer can
  use the payment link only once." All four original 0001 links were API-made; the owner's real $50
  gift on 2026-09-18 consumed the $50 one, which from then on sent every visitor straight to his
  confirmation redirect without charging them. A reusable link is made in the Square Dashboard
  (Payment links, Create link), resolves to `checkout.square.site/merchant/<id>/checkout/<checkout id>`
  and opens a fresh order for each buyer. An API-made link resolves to `.../order/<order id>`: one
  order, one buyer. **Never publish a link that resolves to `/order/`.**
- **Title every campaign link `Campaign NNNN · <beneficiary> · <tier>`.** The ingest knows a gift by
  its line-item name (`CAMPAIGN_LINE_RE` in CAMT's core), and Square takes that name from the link
  title. A gift under any other title reaches the Attention Desk instead of the total.
- **Every link redirects to `/campaigns/NNNN/?thanks=1`** (the Dashboard's "Redirect to a website
  after checkout"), which shows the page's thank-you note.
- **A tier may let the giver type the amount** (a Dashboard "Accept a donation" link). Its
  `amount_cents` is `null`; the ingest takes the amount from the order.
  0001's minimum is $25 (owner, 2026-09-25: Square's whole fee takes about 9% of a $5 gift); the page says
  so, and the Dashboard link's minimum, where Square offers one, should agree.
- **Every published link is registered** in `F:\Media\registry\square_links.yaml` and
  **fresh-visitor tested** before it goes live: it resolves to a `/checkout/` URL and, opened in a
  browser with no history, shows the right title and amount. `tested: true` and a dated note record
  that. `jobs\square_links.py` reads Square's payment-links API, which does not list
  Dashboard-made links, so it reports them as unknown to Square; until the manager tests a link by
  resolving it, a Dashboard link that passed the fresh-visitor test is recorded by hand.
- **Run the manager before any change that adds, moves or removes a link.** A `DEAD` link
  (referenced in the repo, unknown to Square) or a published `UNTESTED` one blocks the change. The
  one exception is a Dashboard link that passed the fresh-visitor test above: the manager cannot see
  Dashboard links, so it calls them `DEAD` falsely.
- Canonical form: `https://square.link/u/<code>`, no tracking parameters.

## 7. Progress updates itself — CAMT (since 2026-09-09)

CAMT's ticketing ingest polls Square every ten minutes. A payment on a campaign link is an order
whose line item begins `Campaign NNNN ·`; the ingest **records** it once in the campaign ledger
(`F:\Media
egistry\campaign_payments.yaml`, no buyer identity), **announces** it to the
owner's phone (`campaign.paid`), then **rewrites this folder's `campaign.json`** — `progress`
from the ledger with `source: square_ingest`, `status: funded` when the goal is met — and
commits and pushes the site. The page shows the new figure within minutes of the gift. Contract on
the CAMT side: `TICKETING.md`, *Campaign payments*.

**By hand, when needed** (the ledger is still the source):

- `py -3.11 jobs\tickets.py campaign NNNN --dry` prints the ledger totals;
  without `--dry` it rewrites `campaign.json` and pushes.
- A refund: **nothing to do.** The same poll reads Square's refund list, reduces the gift by exactly the refunded amount (a full refund removes it), republishes the page, and sends a receipt-grade ping. Refund in Square wherever you like — dashboard, app, CAMT — the page follows within ten minutes. The command above forces it sooner.
- `status: closed` (stop accepting) is a hand edit; CAMT only ever raises `active` → `funded`.
- When the money buys something, **append** to `outcomes[]` by hand, validate
  (`py -3.11 -c "import json;json.load(open('campaign.json',encoding='utf-8'))"`), commit, push.

`progress.source: manual` is still valid for a campaign CAMT does not know about; the first
CAMT-recorded gift flips it to `square_ingest` and it stays there.

## 8. Pre-publish checklist

- [ ] Folder is the next sequential 4-digit number; `id` matches it.
- [ ] `campaign.json` parses; `schema_version` present; every required field filled.
- [ ] The file named in `share_image` exists in the folder at 1200×630, matches `og:image:width`/`height`, and is the file `og:image`, `twitter:image` and the JSON-LD `image` name; it carries no dollar figure. A replacement gets a new filename and a new `share_image`; the old file stays.
- [ ] Meta line declares the type of work; author and start date present.
- [ ] Give tiers above the story; every `href` is in `funding.tiers[]` and equal to it.
- [ ] Every Square link is reusable, registered, and `tested: true`.
- [ ] No student identity; no client/venue as identity; no bare "Cadenza"; no `internal_only` photograph.
- [ ] Provenance line and "About this page" note present.
- [ ] `sitemap.xml` updated with the new page.
