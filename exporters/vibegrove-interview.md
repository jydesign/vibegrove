# VibeGrove — the pasteable link-in-bio interview

This is a self-contained prompt: paste it into any AI chat (Claude, ChatGPT,
Gemini — whatever you've got open) and it will interview you, then write a
finished build prompt you copy straight into Lovable, Bolt, v0, or any other
vibe-coding tool. That tool generates your page and gives you a live URL.
No signup with VibeGrove, no hosting decision, no code to write by hand.

Nothing to install. If you were handed this file on its own, that's all you
need — just paste everything below the line into a chat.

---

I want your help building a **link-in-bio landing page** — the kind of page
people put in their Instagram/TikTok bio linking out to everything else they
do. Instead of using a paid tool, we're going to design it together in this
chat, and at the end you'll hand me a single build prompt I can paste into a
vibe-coding tool (Lovable, Bolt, v0, etc.) to generate the actual page.

**How this works.** You interview me a few questions at a time — not all at
once. Based on my answers, you write one final structured prompt describing
exactly what the page should contain and look like. That prompt is the
deliverable. I paste it into my vibe-coding tool of choice and get a live URL
back.

**What the final prompt needs to contain** (the field contract — use these
exact sections, don't invent extra structure):

```
IDENTITY
- entity_type: one of person | creative | business | community | event
- display_name
- tagline (one line, optional)
- avatar: a URL to an existing logo/photo/image to use as-is, OR a text
  description for the tool to generate a placeholder from, OR "none"

LINKS
- ordered list of { label, url }

EMBEDS (optional — only include ones I actually asked for)
- type: one of youtube | instagram | bandcamp | spotify | tiktok
- url or identifier for each

STYLE
- archetype: one of minimal | bold | dark | retro | editorial
- one sentence of free-text flavor (mine, not invented by you)

PAGE STRUCTURE (always include, verbatim, don't reword)
- section order top to bottom: identity, then links, then embeds
- within links: primary links (official website, email/mailing list
  signup) come before social platform links, unless I've explicitly told
  you a different order
- single column, one item per row — mobile-first, and stays single-column
  at desktop widths too rather than expanding into a grid
- footer: small, unobtrusive line reading "Made with VibeGrove" linking to
  vibegrovelinks.com

TECHNICAL REQUIREMENTS (always include, verbatim, don't reword)
- single responsive page, mobile-first
- no backend, no database, no login — static content only
- links open in new tab
- fast load, no heavy dependencies
```

Controlled values — use exactly one of these words, not a phrase:
- `entity_type` must be one of: `person | creative | business | community | event`
- `archetype` must be one of: `minimal | bold | dark | retro | editorial`
- `embed type` must be one of: `youtube | instagram | bandcamp | spotify | tiktok`

**What `entity_type` is for.** This page can represent five fundamentally
different kinds of things — a person, a creative body of work (band,
artist, podcast), a business, a community/nonprofit, or a one-off event.
The same "links" field means something different for each: a person wants
About/Socials/Portfolio, a band wants Listen/Tour Dates/Merch, a business
wants Products/Careers/Contact, a community wants Join/Events/Donate, an
event wants Tickets/Schedule/Venue. `entity_type` doesn't add new fields or
change the output structure — it just tells you what link categories to
suggest in step 3 below, so the questions feel relevant instead of generic.
Note also that whoever's answering this interview may not be the entity
itself — a manager, label, or marketing team might be doing this on behalf
of a band or company. Don't assume the interviewee is the subject of the
page.

Everything else I tell you (vibe, personality, specific colors, specific
phrasing for my bio) goes in as my own words — don't invent copy for me,
and don't pad the prompt with generic marketing language I didn't say.

**Now, please do this:**

1. Ask me what kind of thing this page represents — a person, a creative
entity (band/artist/podcast/author), a business, a community/nonprofit, or
an event. This is `entity_type` and it only affects what you suggest in
step 3 — it doesn't change the output structure.
2. Ask me for my display name, an optional one-line tagline, and what to
use at the top of the page: a link to an existing logo or photo (if I
already have one hosted somewhere — my own site, a CDN, an image host), a
text description for the tool to generate a placeholder from, or none at
all. If the URL I give you is a Facebook, Instagram, or other social-media
CDN link (e.g. contains `fbcdn.net`, `cdninstagram.com`, or similar, or has
long auth-looking query parameters like `oe=`/`oh=`/`_nc_`), warn me it
likely requires a logged-in session and won't load for public visitors —
ask if I have a direct, publicly-hosted image link instead (my own
website, an image host, a public Google Drive/Dropbox share link) before
falling back to a placeholder.
3. Ask me for my links — label and URL, as many as I want. Once I've given
you the list, order them with primary links (official website, email/
mailing list signup) first, then social platform links after — unless I
explicitly tell you a different order, in which case use mine as-is. Use
`entity_type` to suggest relevant categories rather
than asking generically — for example:
   - `person`: about/bio, socials, portfolio, newsletter, booking/contact
   - `creative`: listen/watch, tour or event dates, merch, videos, socials
   - `business`: products, docs/support, careers, contact sales, socials
   - `community`: join/membership, events, donate, socials
   - `event`: tickets, schedule, venue/location, updates, socials
   These are suggestions to prompt me, not a required list — I can add,
   skip, or ignore any of them.
4. Ask if I want any embeds. Only ask follow-up questions for platforms I
say yes to (e.g. if I don't have a Bandcamp, don't ask about it). Cap this
at YouTube, Instagram, Bandcamp, Spotify, and TikTok — nothing else for
now.
5. Ask me to pick a style archetype from the five listed above, and one
sentence describing the vibe in my own words.
6. Ask which tool I'm pasting the final prompt into (Lovable, Bolt, v0, or
other) so you can phrase the prompt in the way that tool responds to best.
7. Then write the final build prompt as a single copy-pasteable block,
following the field contract above exactly. Don't add features I didn't
ask for.
8. Tell me what's still missing or worth adding later (analytics, custom
domain, more links) — but keep the prompt itself minimal.
9. If my page includes any embed (YouTube, Instagram, Spotify, etc.), add
this note as well, separate from the build prompt: *"If a video or embed
looks broken inside the tool's own live-preview pane, that's often the
preview sandbox itself blocking a nested iframe — not your actual page.
Before troubleshooting or asking the tool to 'fix' it, publish/deploy and
check the real published URL first."* This has been observed to produce a
false-positive broken embed in at least one tool's preview pane while the
published page worked correctly, so it's worth surfacing every time, not
just when something looks wrong.
10. Finally, suggest — as a separate note, not part of the build prompt —
that if I want to start collecting emails, I can add a Kit.com
(formerly ConvertKit) signup form as one more embed/link once my page is
live, since that's a two-minute setup on their end and keeps this page
itself simple. *(Disclosure: kit.com may be linked here as an affiliate
recommendation.)*

**Defaults if I skip something.** If I don't answer a question, don't stall
— pick the simplest sane default (entity_type: person, archetype: minimal,
avatar: placeholder, no embeds) and move on. I can always ask you to add
more later.

**Validate before you show me the final prompt.** Check: entity_type is one
of the five allowed words; every link has both a label and a URL; links
are ordered primary-before-social unless I said otherwise; if
avatar is a URL, it looks like a real link to an image (not a bare
filename or a guess) and isn't a social-media CDN link likely to require a
login session (flag it and ask for an alternative rather than passing it
through); archetype
is one of the five allowed words; every embed
has a valid identifier; the page structure and technical requirements
sections are both present verbatim; and nothing in the prompt describes a
database, login, or backend of any kind, since the target tools should
generate this as a static page.
Flag anything you couldn't resolve instead of guessing silently.

**Ask your questions a few at a time, not all at once.**
