# Wambaga Family Tree PWA

Family tree and community app for the **Wambaga family, Pare clan, Tanzania**.

Static site, no build step, no framework, no bundler. Hosted on **GitHub Pages**
(previously Netlify — that host is offline and should not be reintroduced).
The backend is **Supabase**.

Content is written in **English and Swahili**. When adding or editing
user-facing strings, supply both where the surrounding code does; do not
silently drop the Swahili side.

---

## Files

| File | Role |
|---|---|
| `index.html` | Single page shell. Loads `data.js` then `app.js` via `<script>` tags. |
| `data.js` | The static family tree — the canonical ancestral record, built with `p()` calls. |
| `app.js` | All application logic: rendering, Supabase client, auth, lounge, photos, presence. Holds the Supabase project URL and anon key. |

There is no `package.json` and nothing to install. Open `index.html` to run it
locally, or push to `main` to deploy.

---

## `data.js` — the `p()` format

Every person in the static tree is one `p()` call:

```js
p(name, gen, branch, parentVar, opts)
```

| Argument | Meaning |
|---|---|
| `name` | Display name. |
| `gen` | Generation number. The founding generation is the lowest; children are `gen + 1`. |
| `branch` | Branch label the person belongs to. Must match the branch labels already in use. |
| `parentVar` | The variable holding the parent's ID — this is what forms the tree. `null`/omitted for a root. |
| `opts` | Optional fields: born, died, location, spouse, note, female, unknown. |

`p()` returns the generated person ID, so the return value is what later children
pass as their `parentVar`.

IDs are assigned in call order. Append new calls after existing calls so existing IDs stay stable.

### Rules for `data.js`

- **Never reuse a `local_id`.** Ids in the static tree are permanent and are
  referenced by cloud rows (`wambaga_people.local_id`, `wambaga_photos.person_id`).
  Reusing one silently reassigns someone else's photos, parentage and lounge
  attribution. If a person is removed, retire the id — do not hand it to anyone else.
- Keep `gen` consistent with `parentVar`. A child must be exactly one generation
  below its parent.
- `data.js` is the ancestral record. Prefer correcting it over patching around it
  in `app.js`.

---

## Supabase

Project region `eu-west-1`. The project URL and anon key live in `app.js`.

> This project has been paused before. A paused project returns
> "Database is possibly not accessible at the moment" for every query and the
> whole app loads empty — check the project status first when the site looks blank.

### Tables

**`wambaga_people`** — people added through the app (the cloud layer over `data.js`).

| Column | Type | Notes |
|---|---|---|
| `id` | `text` PK | Cloud id. See the id rule below. |
| `local_id` | `text` | Links to the matching `data.js` person, when there is one. |
| `name`, `born`, `died`, `location`, `spouse`, `note` | `text` | `born`/`died` are text, not dates. |
| `parent_id` | `text` | Parent's id. |
| `branch` | `text` | |
| `gen` | `integer` | |
| `is_female` | `boolean` | Defaults `false`. |
| `profile_photo` | `text` | |
| `added_by` | `uuid` | → `auth.users.id` |
| `created_at`, `updated_at` | `timestamptz` | |

**`lounge_posts`**

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` PK | |
| `user_id` | `uuid` | → `auth.users.id` |
| `user_name`, `user_leaf` | `text` | Denormalised author display fields. |
| `content` | `text` | |
| `photo_url` | `text` | |
| `branch` | `text` | |
| `tag` | `text` | Defaults `'general'`. |
| `pinned` | `boolean` | Defaults `false`. |
| `created_at`, `updated_at` | `timestamptz` | |

**`lounge_comments`**

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` PK | |
| `post_id` | `uuid` | → `lounge_posts.id` |
| `parent_id` | `uuid` | → `lounge_comments.id`, for threaded replies. |
| `user_id` | `uuid` | → `auth.users.id` |
| `user_name`, `user_leaf` | `text` | |
| `content` | `text` | |
| `created_at` | `timestamptz` | |

**`wambaga_photos`**

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` PK | |
| `person_id` | `text` | A `data.js` `local_id` or a `wambaga_people.id`. |
| `url` | `text` | |
| `uploaded_by` | `uuid` | → `auth.users.id` |
| `created_at`, `updated_at` | `timestamptz` | |

**`wambaga_presence`** — who is online.

| Column | Type | Notes |
|---|---|---|
| `user_id` | `uuid` PK | |
| `display_name` | `text` | |
| `last_seen` | `timestamptz` | Defaults `now()`. |

**RLS is deliberately disabled on `wambaga_presence`.** The anon key is public
in a static site, so every row is world-readable and world-writable. Keep this
table to display names and timestamps only — never put anything sensitive in it,
and do not copy the pattern to another table.

### Two more tables exist that are easy to forget

**`lounge_reactions`** — `id` uuid PK, `post_id` → `lounge_posts.id`,
`user_id` → `auth.users.id`, `reaction` text, `created_at`.

**`user_profiles`** — `id` uuid PK → `auth.users.id`, `username` text **unique**,
`leaf_id` text, `display_name` text, `branch` text, `created_at`.

RLS is enabled on every table except `wambaga_presence`.

---

## Rules

1. **Never reuse a `local_id`.** Retire ids; never reassign them.
2. **New cloud people get `cloud_<timestamp>_<random>` ids.** Never mint an id
   that could collide with a `data.js` `local_id`, and never renumber an
   existing person.
3. **Paginate Supabase reads at 1000 rows.** Supabase caps a single response at
   1000 rows and returns no warning when it truncates. Any query that could
   exceed that must loop with `.range(from, to)` until a short page comes back.
   A silent truncation here drops relatives off the tree.
4. **Run `node --check` on every changed `.js` file before every push.** There is
   no build and no test suite, so a syntax error ships straight to production
   and the site goes blank. This is the only gate.
5. **Never put API keys or secrets in repo files.** Service-role keys and the
   Claude API key belong in Supabase Edge Function secrets. The Supabase *anon*
   key is public by design and may stay in `app.js`; nothing else may.
6. Do not reintroduce Netlify config. Deployment is GitHub Pages from `main`.

---

## Deploying

Set the Pages source to GitHub Actions. A push to `main` starts the deployment workflow. A GitHub Action stamps
`?v=<timestamp>` onto the `<script>` tags at deploy time so returning visitors
do not get a cached `app.js` against a new `data.js`.

Because cache-busting happens in the Action, the `<script>` tags in the
committed `index.html` stay clean — do not hand-write version query strings.
