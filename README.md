# Food log

A phone-first food diary that runs as a **Claude artifact** (a page published in
someone's own Claude account) with its own private database. Claude is the main way
food goes in: you tell or show Claude what you ate, and Claude writes it to the log.
The page also has forms to add or edit things by hand.

What it shows:

- **Day:** calories eaten against a daily budget in a ring, protein, carbs and fat
  (with their share of calories), meals grouped as breakfast, lunch, dinner and snacks,
  a week strip to move between days, micronutrients for the day, and a **Log with
  Claude** chat: type what you ate, attach photos of the plate, label or scale, or both.
  Claude logs it straight away, shows each entry (tap one to edit it) and the day's
  total and what's left, and may ask one short follow-up you can answer in the same box.
- **Trends:** 7, 30 or 90 days of calories or a macro, weekly totals against budget,
  micronutrient averages, and a weight chart with a smoothed trend line.
- **Prep:** meal prep batches split into equal portions that count down as you log them.
- **Me:** the profile behind the budget, daily supplements, and weigh-ins.

Nothing personal is in this repository. Each copy starts with an empty database that
belongs only to the person who publishes it.

**Version 1.3.0.** The same number is in `index.html` as
`<meta name="food-log-version" content="1.3.0">`, so an installed copy can be compared
with this repository. See the changelog at the end.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: HTML, CSS and JavaScript in one file. |
| `capabilities.json` | The artifact declaration the page needs: a `db` capability whose only rule makes all data readable and writable by the owner (admin) alone, and `sample` with images, which lets the page ask Claude to estimate food from photos. |
| `README.md` | This file, written so a Claude can set up a copy. |

---

## For Claude: publish a copy for the person asking

The person who asked you is the owner. Do it in their account; do not copy anyone
else's data, and do not share the result with anyone unless they ask.

1. **Get the files.** Fetch `index.html` and `capabilities.json` from this repository
   (raw files from the default branch). Use them as they are.
2. **Read your artifact guide.** Call the claude-artifacts `guide` tool (topic `pages`)
   before publishing, as your tools require.
3. **Publish `index.html` as a new artifact** titled `Food log` with the
   claude-artifacts publish tool (omit `slug` so it creates a new one; it starts
   private to the owner).
4. **Declare the database.** Call `read_declaration` on the new artifact for its
   version, then `declare_capabilities` with `base_version` set to that version and
   `capabilities` set to the `capabilities` object from `capabilities.json`:
   `{"db":{"rules":[{"path":"","read":"admin","write":"admin"}]},"sample":{"images":true}}`.
   Keep the db rules: they make every record private to the owner. `sample` powers the
   photo button; without it the button stays hidden and the rest still works.
   Republish `index.html` once after declaring, so the page picks up the declaration.
5. **Check it is empty.** `db_list` on `entries`, `batches`, `weights` and `profile`
   should return nothing. Do not add sample rows. If you test a write, delete it.
6. **Set up the profile with the owner.** Ask them for sex (used only by the formula),
   birth year, height, activity level, goal (maintain, lose or gain) and weekly rate,
   and their current weight. Write `profile/me` and one `weights` doc (schema below),
   or let them fill the Profile and Log weight forms on the Me tab.
7. **Give them the link** and tell them they can now tell you what they eat, send
   photos of food or labels, and you will log it.

### Logging with Claude on the page

The Day tab's **Log with Claude** button opens a chat. Each message (text, up to 4
photos shrunk to at most 1568 px, or both) goes to Claude through `sample` (top tier,
no caching) with the day's entries, active meal prep batches, and the owner's last 40
distinct foods as known foods, so usual items reuse their logged numbers. Claude
answers with JSON: `reply`, `add` (new entries with every micros key), `update`
(fields to change on that day's entries), `remove` (only entries made in this chat)
and an optional one-line `question`. The page validates and writes the entries
itself, notes them "Logged with Claude", and shows the day's total under the reply.
The chat is kept only while the page is open. The first use asks the owner's consent
for the page to ask Claude.

### Logging food for the owner (ongoing)

When they tell you what they ate, estimate calories, protein, carbs and fat (and
micronutrients where you can), then write one doc to `entries` with `db_write`.
Use their local date and time. Write every micronutrient key you can estimate,
including zeros, so the day can be judged complete. For a meal prep batch, set
`batch` and `portions` and multiply the batch's per-portion numbers by portions.

---

## Data schema

All collections hold one document per item. Ids are free-form strings
(the page uses a letter prefix plus a random suffix, like `e…`, `b…`, `w…`).

### `entries/<id>` (food eaten)

| Field | Type | Notes |
|---|---|---|
| `day` | `"YYYY-MM-DD"` | Required. Owner's local date. |
| `time` | `"HH:MM"` 24h | Optional. |
| `meal` | `breakfast` \| `lunch` \| `dinner` \| `snack` | Optional. If missing it is inferred from time: before 10:30 breakfast, before 15:00 lunch, 17:00 to 22:00 dinner, otherwise snack; no time means snack. |
| `food` | string | What was eaten. |
| `calories` | integer | |
| `protein`, `carbs`, `fat` | number, grams | One decimal. |
| `note` | string | Optional (portion, brand, grams). |
| `batch` | string | Optional `batches` doc id. |
| `portions` | number | Portions of that batch eaten; defaults to 1 when `batch` is set. |
| `micros` | object | Optional. Keys below. A missing key means unknown; 0 means known zero. |

Entries keep their own numbers, so editing a batch later doesn't change past entries.

### `batches/<id>` (meal prep)

| Field | Type | Notes |
|---|---|---|
| `name` | string | |
| `day` | `"YYYY-MM-DD"` | Date made. |
| `portions` | integer | Equal portions the batch makes. |
| `ingredients` | array of `{name, grams, calories, protein, carbs, fat, micros?}` | Amounts for the whole ingredient. |
| `calories`, `protein`, `carbs`, `fat` | numbers | Batch totals. When `ingredients` is non-empty, the page uses the sum of ingredients. |
| `micros` | object | Optional, whole batch, only used when there are no ingredients. |
| `note` | string | Optional. |
| `done` | boolean | Optional; true moves it to Finished. |

Per portion = totals ÷ portions. Portions left = `portions` − sum of `portions` of
entries with this `batch` (not stored). A batch micronutrient counts per portion only
if every ingredient has that key.

### `profile/me`

| Field | Type | Notes |
|---|---|---|
| `units` | `imperial` \| `metric` | Display only; weight is always stored in kg, height in cm. |
| `sex` | `male` \| `female` | For the formula and nutrient targets. |
| `birthYear` | integer | Age = current year − birthYear. |
| `heightCm` | number | |
| `activity` | `sedentary` \| `light` \| `moderate` \| `active` \| `very` | |
| `goal` | `maintain` \| `lose` \| `gain` | |
| `weeklyRateLb` | `0.25` \| `0.5` \| `0.75` \| `1` | Ignored for maintain. |
| `supplements` | array | Optional daily supplements, see below. |

`supplements` items: `{name, since: "YYYY-MM-DD", until?: "YYYY-MM-DD", calories?, protein?, carbs?, fat?, micros}`.
The page adds each one to every day from `since` (to `until`) up to today: micros
always, calories and macros only on days with food logged. Write zeros for keys the
supplement doesn't contain. To stop one, set `until`; to change a dose, end the old
one and add a new one. The profile form keeps the stored array when it saves.

### `weights/<id>`

`{day: "YYYY-MM-DD", kg: number}`. The latest by `day` is used for the budget.

---

## How the daily budget is worked out

1. Resting rate, Mifflin-St Jeor:
   `10 × kg + 6.25 × cm − 5 × age + 5` (male) or `− 161` (female).
2. Times activity: sedentary 1.2, light 1.375, moderate 1.55, active 1.725, very 1.9.
3. Goal: minus (lose) or plus (gain) `500 × weeklyRateLb` calories.
4. Floor: never below 1,500 (male) or 1,200 (female).

No budget shows until sex, birth year, height, activity and one weigh-in exist.

## Micronutrient targets

Daily amounts from the NIH RDA/AI tables, chosen by profile sex and age
(men's 31 to 50 values are used until sex and birth year are set).

| Key | Unit | Men | Women |
|---|---|---|---|
| `fiber` | g | 38 (30 over 50) | 25 (21 over 50) |
| `sugar` | g | amount only, no target | |
| `sodium` | mg | upper limit 2,300 | upper limit 2,300 |
| `potassium` | mg | 3,400 | 2,600 |
| `calcium` | mg | 1,000 (1,200 over 70) | 1,000 (1,200 over 50) |
| `iron` | mg | 8 | 18 (8 over 50) |
| `magnesium` | mg | 420 (400 to 30) | 320 (310 to 30) |
| `zinc` | mg | 11 | 8 |
| `vitaminA` | mcg RAE | 900 | 700 |
| `vitaminC` | mg | 90 | 75 |
| `vitaminD` | mcg | 15 (20 over 70) | 15 (20 over 70) |
| `vitaminE` | mg alpha-tocopherol | 15 | 15 |
| `vitaminK` | mcg | 120 | 90 |
| `vitaminB12` | mcg | 2.4 | 2.4 |
| `folate` | mcg DFE | 400 | 400 |
| `choline` | mg | 550 | 425 |
| `omega3` | g total n-3 | 1.6 | 1.1 |

A nutrient is marked **Low** when under 70% of target, but only when every entry that
day has that key; otherwise it shows "partial data". Sodium over 2,300 mg is marked
"Above limit". Trend averages use only days where every entry has the key.

---

## For Claude: updating an installed copy

Do this when the owner asks you to update their food log. You may also offer, now and
then, to check whether a newer version is out, but only republish once the owner says
yes to that update.

1. **Find their copy.** It is the owner's own artifact titled `Food log` (or the one
   they name). Read its page and find the `food-log-version` meta tag. A page without
   one is older than 1.1.0.
2. **Compare.** Fetch this repository's `README.md`, `index.html` and
   `capabilities.json` from the default branch. If the version here is the same as
   theirs, tell them they are up to date and stop. Otherwise tell them what changed,
   from the changelog below, and ask whether to update.
3. **Declare first if needed.** Call `read_declaration` on their artifact. If
   `capabilities.json` adds a capability or changes a rule, call `declare_capabilities`
   with the whole object from `capabilities.json` before publishing. Keep the db rules
   private to the owner. If a capability was removed, publish first, then declare.
4. **Republish on the same artifact.** Publish the new `index.html` with that
   artifact's slug and its current version as `base_version`, so the owner's link and
   data stay the same. Never create a new artifact for an update.
5. **Leave their data alone.** Never delete, overwrite or migrate the owner's
   `entries`, `batches`, `profile` or `weights`. Every version reads older rows as they
   are: new fields are optional, and a missing field means unknown. If a release ever
   needs a data change, the changelog will say so and you ask the owner first.
6. **Check and report.** `db_list` the collections to confirm the counts are the same
   as before, open the page if you can, and tell the owner the new version number and
   what they will notice.

---

## Changelog

- **1.3.0 (2026-12-13):** Every add button (the + button, "Add to" under each meal,
  and logging a meal prep portion) opens the Log with Claude chat. The manual form is
  still used to edit an entry, and for adding only when Claude can't be reached.
  The Day view, totals and charts now update the moment the chat or the form saves.
- **1.2.0 (2026-12-13):** The photo button became a Log with Claude chat: text,
  photos or both; entries are written straight away, usual foods reuse their numbers,
  one follow-up question at most, day total and what's left after each reply. Fixes
  the photo count to the viewer's limit. No data change; same declaration.
- **1.1.0 (2026-12-13):** Log from a photo button on the Day tab. Claude estimates an
  entry from up to 4 photos and an optional description, and the owner checks it in the
  entry form before saving. Adds `sample` with images to the declaration. No data change.
- **1.0.0 (2026-12-13):** First release: Day view with budget ring, macros and meals,
  Trends, meal prep batches, profile and budget, weigh-ins, 17 micronutrients against
  NIH targets, and daily supplements on the profile.

---

## One line to paste into Claude

> Build me my own copy of the food log from https://github.com/alejandrade/food-log, following its README, with an empty database that only I can see.

To update a copy you already have:

> Update my food log from https://github.com/alejandrade/food-log, following its README, without touching my data.
