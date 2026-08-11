# VibeGrove

**An open-source link-in-bio builder that ships no software.**

VibeGrove isn't an app you install or a service you sign up for. It's a single
pasteable interview prompt. You paste it into any AI chat, answer a handful of
questions, and it hands you back a finished build prompt. You paste *that* into
a vibe-coding tool — Lovable, Bolt, v0 — and that tool generates your page and
gives you a live URL.

No VibeGrove hosting. No VibeGrove backend. No VibeGrove account. Ever.

👉 **[`exporters/vibegrove-interview.md`](exporters/vibegrove-interview.md)** — this
is the product. Copy it, paste it, you're done.

---

## How it works

```
  you  ──paste──▶  vibegrove-interview.md  ──▶  any AI chat
                                                     │
                                          interviews you (~5 min)
                                                     │
                                                     ▼
                                          a finished build prompt
                                                     │
                                     ──paste──▶  Lovable / Bolt / v0
                                                     │
                                                     ▼
                                              your live page URL
```

Three steps, one conversation, roughly ten minutes end to end.

## Quick start

1. Open [`exporters/vibegrove-interview.md`](exporters/vibegrove-interview.md).
2. Copy everything below the `---` line.
3. Paste it into Claude, ChatGPT, Gemini — whatever you already have open.
4. Answer the questions. It'll ask a few at a time.
5. Copy the build prompt it gives you into Lovable, Bolt, or v0.
6. Publish. You have a link-in-bio page.

Nothing to install, clone, or configure. Cloning this repo is optional — the
file works fine on its own if someone just hands it to you.

## What the interview produces

A structured build prompt with a fixed field contract, so the output is
predictable across AI chats and across vibe-coding tools:

| Section | Contents |
| --- | --- |
| `IDENTITY` | `entity_type` (person / creative / business / community / event), display name, optional tagline, avatar (URL, text description, or none) |
| `LINKS` | Ordered list of `{ label, url }`, optionally grouped under your own section headers |
| `EMBEDS` | Optional — YouTube, Instagram, Bandcamp, Spotify, TikTok only |
| `STYLE` | `archetype` (minimal / bold / dark / retro / editorial), `background` (plain / texture / pattern / animated), + one sentence of your own flavor text |
| `PAGE STRUCTURE` | Fixed and verbatim: identity → links → embeds; primary links before social; single-column at every width; "Grown from VibeGrove 🌱" footer |
| `TECHNICAL REQUIREMENTS` | Fixed and verbatim: static, no backend, no login, mobile-first, links open in a new tab |

`entity_type` doesn't change the schema — it changes which link categories the
interview suggests. A band gets asked about tour dates and merch; a business
gets asked about careers and contact sales.

**You see a wireframe before you leave the chat.** Right before it writes the
build prompt, the interview sketches your page as a plain-text wireframe —
your actual labels, in your actual order — and asks whether anything should
change. Reordering a link there costs one message. Discovering it after you've
pasted into a build tool costs a whole build cycle.

See [`examples/`](examples/) for a complete worked example.

## Explicitly out of scope

This list is the positioning, not a backlog. These are permanently out —
each one requires a backend and an account system, which would defeat the
entire premise:

- ❌ Analytics of any kind
- ❌ CRM, audience management, or lead-capture forms
- ❌ Social publishing, scheduling, or auto-posting
- ❌ Commerce, affiliate marketplaces, shops, or bookings
- ❌ Any account system, login, or database

Link-in-bio pages have no real moat — it's a styled static page with links,
and it's been cloned to death. The differentiator here isn't features, it's
that there's no infrastructure to decide about. Simple and reliable beats
broad and feature-rich.

**On email capture:** rather than building it, the interview's final step
suggests adding a [Kit.com](https://kit.com) (formerly ConvertKit) signup embed
once your page is live. *Disclosure: kit.com may be linked as an affiliate
recommendation.*

## Does it actually work?

Yes — validated end to end, twice, in two different vibe-coding tools.

### Run 1 — Claude → Lovable (`creative` entity)

A real working band, with their actual links and images rather than test
data. The interview output was
pasted into Lovable with **zero hand-editing** and produced a working, styled
single-page site: correct links in the correct order, one YouTube embed, and
retro styling that Lovable translated into a newsprint cream / vintage red /
mustard palette with offset shadows. Well under the ten-minute target.

**What broke, and how it got fixed:** the avatar URL supplied was a Facebook
CDN link (`fbcdn.net`, with `oe=` / `oh=` / `_nc_` auth-style query params).
Those require a logged-in session and don't load for public visitors. Lovable
degraded gracefully — substituted a fallback image, explained why in plain
language, and asked for a public URL instead of silently breaking. Swapping in
a Bandcamp-hosted image fixed it in one follow-up message, no code touched by
hand.

That's now fixed upstream: the interview detects social-media CDN patterns
during the interview itself and asks for a publicly-hosted alternative before
they ever reach the build prompt.

**Unprompted signal:** Lovable natively offered post-build quick-adds ("Add
tour dates section," "Add discography section," "Create press kit PDF"). That
confirms the scope boundary above — VibeGrove's job is a strong first version.
Iteration belongs to the vibe-coding tool's own chat.

### Run 2 — same prompt, run in Bolt (cross-tool check)

The `PAGE STRUCTURE` rules held up in a second tool. Bolt's own build summary
echoed the structural rules back ("official website and email list first, then
Facebook, Instagram, Bluesky, YouTube... layout stays single-column even on
desktop"), and the rendered page matched: correct link order, true
single-column layout, footer attribution present and correctly linked. Good
evidence the fixed rules are being read as instructions rather than
coincidentally matched by one tool.

**One false positive worth knowing about:** the YouTube embed looked broken
inside Bolt's live-preview pane ("refused to connect"). Bolt's AI spent two
rounds trying to fix it — removing `loading="lazy"`, switching to
`youtube-nocookie.com` — with no effect, because the cause was the preview pane
double-nesting iframes. Bolt's sandboxed preview is itself an iframe, and
embedding a YouTube iframe inside it trips `frame-ancestors` restrictions
independent of the generated code. Publishing the page and opening the real
URL confirmed the embed worked fine.

No code or prompt defect — purely a preview-tool artifact. The interview now
appends a standing troubleshooting note whenever your page has an embed:
**if an embed looks broken in a builder's preview pane, check the published
URL before asking the tool to "fix" it.**

## Repo layout

```
vibegrove/
├── exporters/
│   └── vibegrove-interview.md    ← the product. everything else is support.
├── examples/
│   └── example-build-prompt.md   ← a complete worked example
├── screenshots/                  ← rendered pages from the test runs
├── DESIGN_NOTES.md               ← why the scope is what it is. read before PRing.
├── README.md
└── LICENSE
```

Thinking about contributing? [`DESIGN_NOTES.md`](DESIGN_NOTES.md) covers what's
fixed and why, which feature ideas have already been rejected and on what
grounds, and the full validation history for both test runs.

## Roadmap

**v1.5 candidate** — QR code generation. Pure client-side, no backend, no
architectural conflict. Low cost, high value.

**Under consideration, not committed** — a hosted chat-UI wrapper at
vibegrovelinks.com, so you don't have to paste the file yourself.

Everything beyond that is deliberately deferred until there's real usage to
learn from.

## Prior art

The structure here — self-contained primer → interview → field contract →
validated structured output — is adapted from
[world.md](https://github.com/jydesign/world.md), which uses the same pattern
for image-generation world files instead of link-in-bio pages.

## License

MIT — see [LICENSE](LICENSE). Fork it, adapt it, ship your own version.
