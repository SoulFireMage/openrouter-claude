# OpenRouter Chat (PWA)

A minimal chat client for [OpenRouter](https://openrouter.ai), built to run entirely
in the browser and install to an Android home screen. No backend, no build step —
just static files.

## How it works

- Everything is client-side: `index.html` holds the UI and logic, `sw.js` is a
  service worker that caches the app shell for offline loading, `manifest.json`
  makes it installable.
- Your OpenRouter API key is entered into the settings panel and saved with
  `localStorage`, on your device only. It is sent **directly from your browser
  to `openrouter.ai`** over HTTPS with every chat request — it never passes
  through any other server, because there is no other server.
- Accounts are optional. Signed out, nothing leaves the device except your
  requests to OpenRouter. Signed in (settings, "Account and sync"), your chats
  are also stored in a private [Skapi](https://www.skapi.com) table that only
  your account can read, so they follow you between devices, along with
  your profiles. Generated images are never uploaded. The API key is not
  uploaded either, unless you tick "Also sync my OpenRouter key", in which
  case only an encrypted copy is.
- If `localStorage` isn't available for some reason (private browsing, a
  restrictive embedded browser, etc.), the app falls back to holding your key
  and history in memory for that session instead of breaking.

## Features

- Multiple chats, each a separate context, stored on the device. The list
  drawer (top left) starts a new chat, switches between chats, or deletes
  one. A new chat is only saved once you send something. Switching chats
  stops any reply still streaming; the partial reply is kept in its own chat.
- Streaming replies with a **Stop** button (partial text is kept).
- **Thinking shown as it happens.** Until the first word of a reply, the
  bubble says "Waiting for the model… 12s", then "Thinking… 40s · 900 words"
  for models that think out loud; tap it to read the thinking. The footer
  keeps how long it thought. The thinking itself isn't stored or sent back.
- **Speed controls in settings.** For models that allow it, *Thinking for
  this model* sets how hard it thinks (less thinking, quicker first word);
  models that always think and can't be adjusted say so. *Provider choice*
  can ask OpenRouter for the fastest provider instead of its balanced pick.
  Claude models ask for the conversation to be cached, so long chats are
  read back faster and cheaper on the next turn.
- **Retry** on any failed request, including one left dangling by a reload.
- **Regenerate, edit, remove.** On the last exchange, ↻ asks again with
  whichever model is chosen now (an image model can replace a text reply,
  and the other way round), keeping the replaced reply as an earlier
  version; ✎ puts your last message back in the composer, and sending
  replaces it and its reply. × removes any one turn. Earlier turns can't be
  edited, because every later reply was written in answer to them.
- Survives being put in the background. A phone usually cuts the connection
  when you switch apps or tabs, and a page can't prevent that. If no text had
  arrived yet, the app reconnects by itself once it is back in front and
  online (up to two attempts). If part of a reply had arrived, that part is
  kept and marked "interrupted", rather than being replaced by an error.
  **Continue** sends the partial reply back with a note asking the model to
  carry on from where it stopped, and adds what comes back to it.
  **Regenerate** asks again and keeps the cut-off reply as an earlier
  version; the ‹ › control on the reply steps between versions. Image requests are not retried automatically,
  because a dropped one may still have been billed.
- Optional account and sync. Sign in or create an account in settings to keep
  chats in step across devices; without one the app behaves exactly as
  before. The chats already on a device are uploaded at the first sign-in and
  merged with the account's. Merging never discards text: if a chat was
  changed on two devices, both versions are kept. Deleting a chat deletes it
  on your other devices too. Signing out, an expired session or a failed sync
  all leave every chat on the device. Profiles sync too, default star
  included: the most recently edited copy of each wins, and deleting one
  deletes it everywhere. The Skapi library is only loaded once you sign in.
- **See and steer what is synced.** While signed in, each chat in the chats
  list carries a mark: ✓ in your account, ↑ not there yet. Tap the mark to
  send that one chat now: it is merged with the account's copy (never
  simply overwriting either side) and read back to confirm it arrived. The
  list also says when a sync is failing or the sign-in has expired, so a
  device that has quietly stopped syncing is obvious.
- **Room for long stories on the device.** Chats are kept in the browser's
  database (IndexedDB), whose limit is a share of the device's free disk,
  not in `localStorage`, which holds about 5 MB for a whole site and which
  a few long stories fill. A device that used an earlier version moves its
  chats across on first launch, and removes the old copies only once the
  new ones are confirmed written. Settings stay where they were.
- **Long stories sync.** The account store refuses any single record over
  2 MB, which one long story can pass. Chats over 256 KB are compressed
  before upload (prose shrinks to about a third), which lifts the ceiling to
  roughly what the device itself can hold. A chat too large even then is
  refused with the sizes stated, and stays on the device.
- **Guards against a chat going missing.** Once a day (and on **Sync now**)
  everything is re-read rather than only recent changes, and the result
  shows how many chats the device and the account each hold. A chat the
  account has lost is uploaded again. A delete is dropped if another device
  added to that chat since this one last saw it, so deleting can never
  destroy text you had not seen.
- The build number is shown at the bottom of settings, with **Check for an
  update**, which fetches a newer build straight away instead of waiting for
  the next launch.
- Optional encrypted key sync. Tick "Also sync my OpenRouter key, encrypted
  with my password" (off by default) and a new device gets the key just by
  signing in. The key is encrypted in the browser (PBKDF2-SHA256 with
  310,000 rounds, then AES-GCM) with a key derived from your account
  password, so the account only ever holds ciphertext. A key changed on one
  device follows to the others. After a password reset the stored copy can
  no longer be read: type the key in once more. Unticking removes the
  encrypted copy from the account; "Forget API key" on a device sticks.
  Its strength is your password's, so use a good one, and set a credit
  limit on the key at OpenRouter regardless.
- Export and import: the chats drawer writes every chat and profile to one
  JSON file (never the API key), with a Share button on phones that support
  it. The drawer's Export, Share and Import buttons stay on screen however
  long the chat list is. To export only the conversation you're in, use
  Export this chat in settings; it writes the same format, so either kind of
  file can be imported. Share this chat hands the conversation to the share
  sheet as readable text (as a `.txt` file if it is very long), and copies it
  to the clipboard where sharing isn't available or is refused. Shared
  exports are `.txt` files too, because Android refuses to share `.json`.
  Export Markdown, also in settings, writes the open chat as a `.md` file,
  with options to leave out your own messages, put each reply on its own
  page (a "Page N" heading and a page break, for printing stories to PDF),
  and leave out the speaker names. The choices are remembered.
  Import merges: unchanged
  chats are skipped, changed ones are added as copies, nothing already on the
  device is overwritten. Generated images aren't included in exports.
- Profiles: named snapshots of model, system prompt and picker filters,
  stored on the device. Each profile records which of those it sets, so a
  prompt-only persona can be applied without changing the model. The starred
  default profile is applied to every new chat. Suggested names come from the
  current chat's title, falling back to the model's name.
- Model picker with provider, capability (vision, reasoning, tools),
  intelligence and budget filters plus text search, grouped by provider, with
  context window and per-million-token pricing shown for the selected model.
- Intelligence scores from Artificial Analysis (see below): each model in the
  picker shows its index, and a model browser, opened from the bar-chart
  button in the header, sorts and filters the whole catalogue by
  intelligence, coding, maths, price, speed, context or age, with a briefing
  card per model.
- Each chat request sends the chat's id as OpenRouter's `session_id`, so a
  chat's requests are grouped in OpenRouter's logs and in Broadcast traces
  (for example to a Hugging Face bucket).
- Per-reply footer showing the model and provider that served it, token
  counts and cost as reported by OpenRouter, time to first token, and
  generation speed in tokens per second.
- **Web search, if you switch it on.** In settings, *Let the model search
  the web and read pages* gives the model OpenRouter's web search and page
  reading tools; the model decides when it needs them and OpenRouter runs
  them, through Exa. Off by default. Each search costs about $0.007 and
  each page about $0.001, plus the tokens of what it reads; a reply may
  search up to 3 times and read up to 3 pages. The footer gives the
  searches and web tool calls as OpenRouter reports them. Models that can't use tools are left
  out, and settings say so.
- **Prompt cache in the footer.** When the provider reports it, a reply's
  footer says how much of the prompt was read from its cache ("9,800 cached
  (94%)") and how much was written to it. Replies saved earlier show it too.
  Steady "written" with no "cached" on a long chat means the cache is
  expiring between turns.
- Image generation: pick an image model (filter by "Image generation") and
  the composer switches to image mode. A row above the message box offers the
  shapes, sizes, quality levels and image counts that model supports. Replies
  show the images with full-screen view, Save, Share and Copy, plus cost and
  time taken. Follow-up prompts refine the last image by default. Images are
  kept in the browser's IndexedDB on the device; exports carry references but
  not the image data, and deleting a chat deletes its images.
- Copy: every turn has a copy icon that copies the message's raw markdown,
  and every code block has a header with its language and a Copy button.
- Full markdown (headings, lists, tables, quotes, links, code) and LaTeX
  maths (`$...$`, `$$...$$`, `\(...\)`, `\[...\]`) in replies, rendered with
  marked and KaTeX and sanitised with DOMPurify. Raw HTML in model output is
  shown as text, never rendered.
- On a phone, Enter inserts a newline and the button sends. With a physical
  keyboard, Enter sends and Shift+Enter inserts a newline.

## Image generation

Image models use OpenRouter's dedicated image API rather than chat. One
prompt plus options goes in, image files come back, and billing is all or
nothing: a stopped or failed generation costs nothing.

- The model list merges OpenRouter's image catalogue, so image-only models
  such as FLUX, Recraft, Seedream and GPT Image appear alongside chat models,
  marked "· image".
- The catalogue lists which options each model accepts, so the options row
  only ever offers settings the chosen model supports. Choices are remembered
  per model.
- The info line shows the model's price, per image, per megapixel or per
  million image tokens depending on the provider.
- A chat can mix models. A text model sees the prompts and a note that an
  image was made, not the images themselves.
- SVG output (Recraft's vector models) is only ever displayed as an image,
  so any script inside it cannot run.

## Model intelligence scores

Hundreds of models sound fluent in conversation; far fewer hold up on
multi-step reasoning or agentic work. To help tell them apart, the app shows
[Artificial Analysis](https://artificialanalysis.ai/) scores.

- Their API refuses requests from web pages, so the browser can't fetch the
  scores itself. Instead the **Refresh intelligence scores** GitHub Action
  (`.github/workflows/aa-scores.yml`) fetches them on GitHub's servers and
  publishes `data/aa-models.json` on this site. The app reads that file, so
  nobody using the app needs a key.
- The Action needs one repository secret, `AA_API_KEY`, holding a free
  Artificial Analysis API key. Add it under **Settings → Secrets and
  variables → Actions → New repository secret**. Without it, runs skip with a
  warning and change nothing.
- It runs daily and refetches when the published scores are more than 20
  hours old. It reads every page of the free `/api/v2/language/models/free`
  endpoint (200 models a page; a few of the 100 requests a day the free tier
  allows). **Run workflow** on the Actions tab forces an immediate refresh. A
  failed, partial or suspiciously small response never replaces good data.
- The free endpoint carries the Intelligence Index, the six Capability
  Indexes (engineering, finance, economics, legal, healthcare, strategy),
  speed and time to first token. It has no coding or maths index and no
  individual benchmarks, so those sorts are switched off while they have no
  data. Since Intelligence Index v5 (November 2026) Artificial Analysis has
  scored only the models it has re-run, so fewer models carry a score than
  before.
- Artificial Analysis ids share nothing with OpenRouter's, so models are
  matched by creator plus the words in the model name, in any order. Matching
  is deliberately strict because a wrong score is worse than none. A near
  match is used only when unambiguous and is marked with "~". Unmatched
  models simply show no score; settings reports how many matched.
- Where Artificial Analysis benchmarks a separate thinking or reasoning
  variant, its score is shown alongside, e.g. "AI index 44 (59 reasoning)".
- Where Artificial Analysis lists several effort levels for one model, the
  headline entry (usually its highest effort) is used. The briefing card
  names the exact entry, e.g. "GPT-6 Sol (max)".
- The picker's intelligence filter uses 10-point bands built from the data.
  The model browser (the bar-chart button in the header) sorts and filters by
  intelligence, coding, maths, price, speed, context or age. Its tiers
  (Light, Capable, Strong, Frontier) are percentiles of the models Artificial
  Analysis has scored, so they survive a rescaled index but are relative to
  that group. Each card therefore also gives the rank ("#12 of 96") and the
  group's size and index version, so a small or recent-heavy group shows.
- Data is attributed to Artificial Analysis in the model browser, as their
  free API requires.

## Security notes (read before adding a real key)

- **This repo is public.** Never commit your API key into any file — not in
  `index.html`, not in a `.env`, not in a commit message. The only place it
  should ever be typed is the settings field in the running app. `.gitignore`
  has some guardrails against obvious slip-ups, but it's not a substitute for
  not doing it.
- If a key is ever accidentally committed, treat it as burned: revoke it at
  [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) and issue
  a new one. Rewriting git history doesn't undo exposure on a public repo.
- OpenRouter lets you set a spending limit per key — worth doing for a key
  that lives on a phone.

## Local testing

There's no build step. Any static file server works, e.g.:

```
npx serve .
```

Then open the printed URL in a browser.

The end-to-end suite in `tests/` drives the app in headless Chromium with both
APIs mocked, so it needs no keys. See `tests/README.md`.

## Deploying to GitHub Pages (so it's reachable from your phone)

1. Repo **Settings → Pages**.
2. Under "Build and deployment", set Source to **Deploy from a branch**.
3. Pick the branch the app lives on (`main` once merged), folder: `/ (root)`. Save.
4. GitHub gives you a URL like `https://soulfiremage.github.io/openrouter-claude/`.
5. Open that URL in Chrome on Android → menu → **Add to Home screen**.

After changing `index.html`, `manifest.json` or `icon.svg`, bump `CACHE_NAME`
in `sw.js` so installed copies pick up the new shell on their next launch.

## Status

In daily use against the live OpenRouter API. Every feature is covered by the
end-to-end suite in `tests/`, which mocks OpenRouter and Artificial Analysis.
The scores Action was tested against a local stand-in for the Artificial
Analysis API; its first live run happens once the `AA_API_KEY` secret exists.

## Third-party libraries

Vendored under `vendor/` so the app works offline and depends on no CDN:
[marked](https://github.com/markedjs/marked) (MIT),
[DOMPurify](https://github.com/cure53/DOMPurify) (Apache-2.0 / MPL-2.0),
[KaTeX](https://katex.org) (MIT),
[skapi-js](https://www.npmjs.com/package/skapi-js) 2.2.31 (Apache-2.0; loaded
only when signing in). Licences are alongside the files.

## Ideas for later

- Client-side encryption of synced chats (Skapi supports it, at the cost of a
  recovery code to look after).
- Streamed previews for the image models that support them.
- Optionally include images in exports.
- Attach your own photos, as references for image models and as input for
  vision models.
- Rename chats.
- Cap or summarise old history so long threads don't grow the per-request cost
  without bound.
- PNG icons (192/512 px) if Chrome declines the full install prompt with SVG only.
