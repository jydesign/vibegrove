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
| Embeds | One YouTube video (the new single) |
| Style | `retro`, "like a flyer stapled to a telephone pole in 1979" |
| Target tool | Lovable |

Two things the interview did on its own worth noting:

- Because `entity_type` was `creative`, it suggested listen/watch, tour dates,
  and merch categories rather than asking generically for "your links."
- The links were given in a jumbled order (Instagram first, official site
  fourth). The interview reordered them primary-before-social without being
  asked, per the `PAGE STRUCTURE` contract.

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
1. { label: "Official Site", url: "https://thetidalflats.com" }
2. { label: "Join the Mailing List", url: "https://thetidalflats.com/list" }
3. { label: "Listen on Bandcamp", url: "https://thetidalflats.bandcamp.com" }
4. { label: "Spotify", url: "https://open.spotify.com/artist/example" }
5. { label: "Instagram", url: "https://instagram.com/thetidalflats" }
6. { label: "YouTube", url: "https://youtube.com/@thetidalflats" }

EMBEDS
- type: youtube
  url: https://www.youtube.com/watch?v=EXAMPLE1234

STYLE
- archetype: retro
- flavor: like a flyer stapled to a telephone pole in 1979

PAGE STRUCTURE
- section order top to bottom: identity, then links, then embeds
- within links: primary links (official website, email/mailing list signup)
  come before social platform links
- single column, one item per row — mobile-first, and stays single-column at
  desktop widths too rather than expanding into a grid
- footer: small, unobtrusive line reading "Made with VibeGrove" linking to
  vibegrovelinks.com

TECHNICAL REQUIREMENTS
- single responsive page, mobile-first
- no backend, no database, no login — static content only
- links open in new tab
- fast load, no heavy dependencies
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
