# Design notes

Why VibeGrove is shaped the way it is. If you're thinking about opening a PR,
read this first — most of the obvious feature ideas have already been
considered and deliberately rejected, and the reasons are here rather than in
a closed issue somewhere.

## The thesis

Link-in-bio tools have no real moat. It's a static page with links and some
styling, and it's been cloned to death — LittleLink, LinkStack, Linky, and a
hundred others. Competing on features is a losing game.

The differentiator isn't features, it's **zero infrastructure**. No hosting
decision, no code, no account — just a conversation that ends in a working
URL. The existing open-source alternatives all ship software you have to
self-host. VibeGrove ships a prompt.

That constraint is the product. Almost every decision below follows from it.

## What `entity_type` is doing

A link-in-bio page can represent five fundamentally different things: a
person, a creative body of work (band, artist, podcast), a business, a
community or nonprofit, or a one-off event. "Links" means something different
for each — a person wants About/Socials/Portfolio, a band wants Listen/Tour
Dates/Merch, a business wants Products/Careers/Contact.

`entity_type` is a controlled value that steers **which link categories the
interview suggests**. It deliberately does not add fields or change the output
schema. It only makes the questions feel relevant instead of generic.

The interview also notes that whoever's answering may not be the subject of
the page — a manager, label, or marketing team could be filling it out on
behalf of a band or company. Worth remembering if you're editing the question
phrasing.

## What's fixed vs. what the user chooses

**The user chooses:** identity, links, embeds (from a list of five), and a
style archetype (from a list of five).

**Fixed, not a per-interview choice:**

- Section order: identity → links → embeds
- Primary links (official site, email/mailing list) before social links by
  default
- Single-column, mobile-first, and it *stays* single column at desktop widths
  rather than expanding into a grid
- A "Made with VibeGrove" footer

These ship as verbatim text in the field contract. That's not laziness — it's
what makes the output predictable across different AI chats and different
build tools. Both test runs confirmed the rules are being read as
instructions rather than coincidentally matched (see below).

Controlled vocabularies over open-ended input, everywhere it's possible.
`archetype: retro` produces a consistent result across tools; "make it look
kind of vintage-y" does not.

## Permanently out of scope

Not a backlog. Each of these requires a backend and an account system, which
would eliminate the only thing that makes this project different:

- Analytics of any kind
- CRM, audience management, lead-capture forms
- Social publishing, scheduling, auto-posting
- Commerce, affiliate marketplaces, shops, bookings
- Any account system, login, or database

**Lead capture is the interesting case.** Users will want it, and building it
would mean running a backend. The compromise: the interview's final step
suggests adding a [Kit.com](https://kit.com) (formerly ConvertKit) signup
embed once the page is live. Someone else runs the infrastructure, the page
stays static, the user gets their email list.

That recommendation carries a plain-language affiliate disclosure at the point
it's made, not buried elsewhere — an FTC requirement, and the right default
regardless. If you edit that step, keep the disclosure adjacent to the
recommendation.

**Where iteration belongs.** During the first test run, Lovable spontaneously
offered post-build quick-adds — "Add tour dates section," "Add discography
section," "Create press kit PDF" — in its own UI. That's a useful signal:
VibeGrove's job is to produce a strong first version. Everything after that
belongs to the build tool's native chat. We don't need to anticipate it.

## Roadmap

**v1.5 candidate:** QR code generation. Pure client-side, no backend, no
conflict with anything above. Cheap and probably worth doing early.

**Under consideration, not committed:** a hosted chat-UI wrapper, so users
don't have to paste the file themselves.

**Everything else** is deliberately deferred until there's real usage to learn
from. No speculative features.

## Validation history

### Run 1 — Claude → Lovable, `creative` entity

A real working band — actual links, actual hosted images, not test data.
Interview output pasted into Lovable with zero hand-editing.

Worked cleanly: `entity_type`-driven questions, ordered links, YouTube embed,
archetype → visual translation (retro became newsprint cream / vintage red /
mustard with offset shadows), and all the technical requirements — no backend,
mobile-first, new-tab links. No manual fixes. Well under the ten-minute
target.

Broke: the avatar URL was a Facebook CDN link (`fbcdn.net`, with `oe=` /
`oh=` / `_nc_` auth-style query params). Those need a logged-in session and
don't load for public visitors.

Two things fixed it, and both are worth keeping in mind:

1. **Upstream** — the interview now detects social-media CDN patterns during
   the interview itself and asks for a publicly-hosted alternative before they
   reach the build prompt. This is shipped, not a lesson learned.
2. **Downstream** — in the live run, Lovable degraded gracefully on its own:
   substituted a fallback image, explained why in plain language, and asked
   for a direct public URL rather than silently breaking. Swapping in a
   Bandcamp-hosted image fixed it in one follow-up message. The "ask, don't
   silently fail" loop works end to end even without the interview-level fix.

### Run 2 — same prompt, Bolt (cross-tool check)

Run after the `PAGE STRUCTURE` contract was added, specifically to check
whether the structural rules survive a different build tool.

They did. Bolt's own build summary echoed them back — "official website and
email list first, then Facebook, Instagram, Bluesky, YouTube... layout stays
single-column even on desktop" — and the rendered page matched: correct link
order, true single-column layout, footer attribution present and correctly
linked.

**One false positive, documented because it cost real time.** The YouTube
embed appeared broken in Bolt's live-preview pane ("refused to connect").
Bolt's AI spent two rounds trying to fix it — removing `loading="lazy"`,
switching to `youtube-nocookie.com` — with no effect. The actual cause was the
preview pane double-nesting iframes: Bolt's sandboxed preview is itself an
iframe, and a YouTube iframe inside it trips `frame-ancestors` restrictions
regardless of the generated code. Publishing and opening the real URL
confirmed the embed worked.

No code or prompt defect. Lovable's run didn't exhibit it, so it's
preview-environment dependent rather than anything to do with embeds
generally.

The interview now appends a standing troubleshooting note to *any* page with
an embed, regardless of target tool: if an embed looks broken in a builder's
preview pane, check the published URL before asking the tool to fix it. A
non-technical user has no way to self-diagnose that, so it's surfaced every
time rather than left as tribal knowledge.

### Still untested

Only `creative` has been validated end to end. A run with `business` or
`event` would confirm the link-category suggestions flex correctly outside the
one proven case. If you run one, a PR adding it to `examples/` would be
genuinely useful.

## Prior art

The structure — self-contained primer → interview → field contract →
validated structured output — is adapted from
[world.md](https://github.com/jydesign/world.md), which applies the same
pattern to image-generation world files. If you're extending the interview,
that repo's `exporters/spec-prompt.md` is the structural model.
