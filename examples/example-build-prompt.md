# Example — a `creative` page, retro archetype

A complete worked example: what someone answered in the interview, and the
build prompt it produced. The subject is fictional, so this file is safe to
copy and adapt — but it mirrors the shape of a real validated run (see
[Does it actually work?](../README.md#does-it-actually-work) in the README).

Total time: about six minutes of chat, plus however long the vibe-coding tool
takes to build.

---

## What the interview asked, and what got answered

| Question | Answer |
| --- | --- |
| What does this page represent? | A band → `entity_type: creative` |
| Display name / tagline | The Tidal Flats / "Surf punk from Providence, RI" |
| Avatar | Link to the band photo hosted on their Bandcamp |
| Links | Official site, mailing list, Bandcamp, Spotify, Instagram, YouTube |
| Group them under headers? | Yes — "Listen" and "Follow" |
| Embeds | One YouTube video (the new single) |
| Style | `retro`, "like a flyer stapled to a telephone pole in 1979" |
| Background | `texture` — "cheap photocopied paper" |
| Target tool | Lovable |

Three things the interview did on its own worth noting:

- Because `entity_type` was `creative`, it suggested listen/watch, tour dates,
  and merch categories rather than asking generically for "your links."
- Six links crossed the threshold where it offers grouping, so it asked. A
  flat stack would have been an equally valid answer.
- The links were given in a jumbled order (Instagram first, official site
  fourth). Once grouped, the stated grouping took precedence over the default
  primary-before-social ordering — author's order wins.

## The wireframe it showed first

Before writing the prompt, the interview sketched the page and asked whether
anything should change:

```
┌─────────────────────────┐
│      [band photo]       │
│    The Tidal Flats      │
│ Surf punk from          │
│ Providence, RI          │
│                         │
│  ── Listen ──           │
│  [ Official Site      ] │
│  [ Join the Mailing.. ] │
│  [ Bandcamp           ] │
│  [ Spotify            ] │
│                         │
│  ── Follow ──           │
│  [ Instagram          ] │
│  [ YouTube            ] │
│                         │
│  ┌───────────────────┐  │
│  │  YouTube embed    │  │
│  │  "Beach Erosion"  │  │
│  └───────────────────┘  │
│                         │
│ Grown from VibeGrove 🌱 │
└─────────────────────────┘

Style: retro archetype, textured background (photocopied paper).
```

Seeing it laid out prompted one change — "Mailing List" was originally sitting
under "Follow," which is where it logically belongs but not where anyone looks
for it. Moved to "Listen," next to the other things you'd click first. That's
a one-message fix here; it'd have been a rebuild in Lovable.

---

## The build prompt it produced

Everything below this line is what got pasted into Lovable, unedited.

```
Build a link-in-bio landing page.

IDENTITY
- entity_type: creative
- display_name: The Tidal Flats
- tagline: Surf punk from Providence, RI
- avatar: https://f4.bcbits.com/img/example-band-photo.jpg

LINKS
Section header: "Listen"
1. { label: "Official Site", url: "https://thetidalflats.com" }
2. { label: "Join the Mailing List", url: "https://thetidalflats.com/list" }
3. { label: "Listen on Bandcamp", url: "https://thetidalflats.bandcamp.com" }
4. { label: "Spotify", url: "https://open.spotify.com/artist/example" }

Section header: "Follow"
5. { label: "Instagram", url: "https://instagram.com/thetidalflats" }
6. { label: "YouTube", url: "https://youtube.com/@thetidalflats" }

EMBEDS
- type: youtube
  url: https://www.youtube.com/watch?v=EXAMPLE1234

STYLE
- archetype: retro
- background: texture
- flavor: like a flyer stapled to a telephone pole in 1979, printed on cheap
  photocopied paper

PAGE STRUCTURE
- section order top to bottom: identity, then links, then embeds
- within links: my grouping and order win — render the section headers as
  given, in the order given
- render section headers as small, quiet dividers — short labels, not large
  headings, and never competing visually with the links themselves
- single column, one item per row — mobile-first, and stays single-column at
  desktop widths too rather than expanding into a grid
- footer: small, unobtrusive line reading "Grown from VibeGrove 🌱" linking
  to vibegrovelinks.com — inline at the end of the page in normal document
  flow, never fixed or floating, and with enough bottom padding that a
  builder's own floating badge doesn't sit on top of it

TECHNICAL REQUIREMENTS
- single responsive page, mobile-first
- no backend, no database, no login — static content only
- links open in new tab
- fast load, no heavy dependencies
- any background texture, pattern, or animation must be pure CSS or inline
  SVG — no image files, no animation libraries, no canvas/WebGL
- legibility outranks the background: keep strong contrast between text and
  whatever is behind it, and keep the background quiet underneath text and
  links rather than busy
- any motion must be slow and ambient, must not loop distractingly, and must
  respect prefers-reduced-motion by falling back to a static background
```

---

## The notes that came with it

These are handed back alongside the prompt, not pasted into the build tool:

> **Embed troubleshooting.** If a video or embed looks broken inside the tool's
> own live-preview pane, that's often the preview sandbox itself blocking a
> nested iframe — not your actual page. Before troubleshooting or asking the
> tool to "fix" it, publish/deploy and check the real published URL first.

> **Collecting emails later.** Your mailing list link points at your own site.
> If you'd rather capture signups on this page, add a Kit.com (formerly
> ConvertKit) form as one more embed once the page is live — two-minute setup
> on their end, and it keeps this page itself static.
> *(Disclosure: kit.com may be linked here as an affiliate recommendation.)*

> **Worth adding later:** a custom domain, and tour dates once they're booked.
> Both are easier to add in your build tool's chat than to anticipate here.
