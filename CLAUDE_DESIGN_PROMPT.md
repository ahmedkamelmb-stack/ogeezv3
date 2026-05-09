# Paste This Into Claude Design

Build a complete design system titled **OGeeZ V3**.

Use this repository as the source of truth. If you can only ingest text, read this file first, then `docs/manifesto.md`, `BRIEF.md`, `README.md`, `tokens.css`, `docs/visual-guidelines-v3.md`, `docs/voice.md`, `docs/motion-guidelines.md`, and `VALIDATION.md`.

## Brand Spine

OGeez is a Cairo + Riyadh studio held to **one bar** — the bar where a Cairo film sits next to a film made anywhere else and the room cannot tell the difference, except the Cairo film has the better second of silence.

The studio refuses three traps:
1. *Good regional* as a slot.
2. The agency-shape — *full-service, content partner, end-to-end*.
3. *Award-winning* as opener (or any opener that asserts before showing).

The studio's positioning sentence (client-facing): **Attention, not volume.**
The studio's manifesto bookends (internal): *في مستوى. / عند المستوى، أو مرفوض.*

The studio is form-agnostic — film, commercials, music, writing, AI, shorts — under one face. Internal labels (الشلة الأصلية shorts, Cairolog, AI bench, Sold Out writing room, authored films) are invisible to clients.

## The Core V3 Principle

**Look less designed, not more.** Every page asks: *would this read at the bar?*

V2 was excellent at architecture. V3 keeps the architecture and re-skins the philosophy: restraint over costume, manifesto over manual, the wordmark as public face (not the mouth), motion as the second of silence (not swagger), palette pending designer pass.

## Visual Identity

### House palette (placeholder, pending designer brief)

The previous Electric Green / Ultramarine / Epink palette is archived. The new house palette is pending a designer pass:
- **Brief:** cold, quiet, confident-by-restraint, more silent.
- **Ceiling:** 5–7 colors total (paper, ink, two muted neutrals, one signal accent, one refusal/alarm).
- **Test:** must survive (a) a deck cover with no image, (b) the manifesto as a printed document, (c) a hire ad on LinkedIn.

Until the designer passes, tokens carry placeholder values clearly marked.

### Mouth library (technical asset, demoted from headline)

The 12-color parametric mouth survives as a technical asset. Lip colors:
`electric-green, black, orange, epink, mint, sky-blue, olive, electric-ultramarine, yellow, coral, cream, grey`

Fixed anatomy (NEVER change): outer lip, white teeth, black void, airplane silhouette, sparkle, magenta tooth, red tongue, three shout-lines. The magenta tooth stays magenta even on the Epink mouth.

The mouth is deployed sparingly — never as headline, never as identifier of the studio's tone. The wordmark is the public face.

### Wordmark
- Latin: **OGeez**
- Arabic: **أوچييز ستوديوز**
- Held at equal optical weight; never ranked.

## Context Rules

Pick context before generating:

- `house` (default): OGeez-self decks, social, stationery, recruiting, internal.
- `house-dark`: dark-grounded house surfaces.
- `film`: Mabeen, Milliona, Halayeb, Timo, الشلة الأصلية shorts, festival, theatrical. Austere. Black ground, white type, single accent. ***OGeez Presents* surface — bespoke per-film artwork under fixed wordmark (A24-precedent).**
- `oncamera-corporate`: banks, government, B2B. Restrained black + warm taupe accent.
- `oncamera-consumer`: F&B, telco, retail. Saturation up; client palette imported.
- `oncamera-heritage`: national days, anniversaries, cultural. Earth tones; period-accurate.
- `house-print`: print-bound, CMYK + Pantone pending designer brief.

On-camera palette is not the house palette. House palette wraps OGeez-owned surfaces; client films use the client-tier palette.

## Motion Rules

Held, observational, anti-swagger. Use only these easing tokens:
- `--motion-ease-pull` (default)
- `--motion-ease-hold`
- `--motion-ease-lift`

Use only these durations: `80ms`, `200ms`, `320ms`, `640ms`, `1200ms`, `1600ms`.

The "second of silence" is built into every reel as a structural choice. **No** swooshes, **no** whip-pans, **no** kinetic typography animations.

Mouth states (technical, deployed sparingly): `resting` (default), `shouting`, `biting`, `cycling`, `bleeding`, `trailing`.

Sting variants:
- Festival: 4s, silent, austere, black ground.
- Theatrical: 8s, scored.
- Streaming: 3s.
- Social trim: 1.2s, vertical.

## Typography

Latin: **Modern Era**.
Arabic: **IBM Plex Sans Arabic** (default, SIL OFL) — Neue Frutiger Arabic as fallback if licensing approved (decision deferred to budget conversation).

Arabic and English MUST sit at equal optical weight. Use the diamond `◆` as a bilingual structural divider when both languages appear together.

## Voice (idea-native, not bilingual-by-default)

The studio writes in whichever language the idea is most native to. Egyptian for Egyptian ideas. Saudi for Saudi ideas. English when the brief asked in English and the idea answered back in it. MSA only on explicit request. Translation is not bilingual; sibling sentences are.

Voice rules:
- Image before claim.
- Specific over impressive.
- Attention, not volume.
- Funny with a straight face — the joke is in the framing, not a punchline.
- Dialect is craft.
- Refusal has manners.
- The bar test: would this read at the bar where a Cairo film sits next to a film made anywhere else?

Avoid: *full-service*, *content partner*, *end-to-end*, *innovative solutions*, *storytelling* as filler, *award-winning* as opener, *MENA content*, *vibes*, *epic*, *filmmaker-led commercial studio with festival credibility and a bilingual bench* (retired with V2).

## Deck Rules

For `client.status=repeat`:
- Slide 1 = idea + image. No studio credentials on opener.
- Slide 2 = craft spine. Slide 3 = deliverables matrix.
- Credentials = small close/footer.

For `client.status=first_time`:
- 11-section structure, About / Clients / Partners compressed to a 3-line footer.

## Required Components

Generate a system covering:
- 14 deck layouts (L1–L14).
- Social: square, portrait, story, reels/TikTok 9:16, LinkedIn carousel, YouTube thumbnail, Snapchat first-frame, WeTransfer.
- Stationery: business card, letterhead, email signature.
- Web: home (single-film OR reel-grid mode), work index, case study, about, hire, festival/awards.
- Bumpers: festival, theatrical, streaming, social-trim.
- Chyrons: commercial, filmmaker.
- Production docs: treatment, casting brief, deliverables matrix, call sheets, MSA, NDA, location release, festival entry, rate card.
- Icons: 60+ across production, locations, roles, status, files, navigation, social.
- Data-viz: bar, line, area, stacked, donut, timeline, pipeline, region map.

## Validation

After building, test the 8-artifact V3 set:

1. The manifesto-as-document (PDF + HTML).
2. House recruiting one-pager.
3. Bank deck cover (corporate-tier).
4. Consumer social tile.
5. Bilingual headline slide (idea-native).
6. Festival submission cover (`[data-context="film"]`).
7. Idea-first deck cover (`client.status=repeat`, L10).
8. Vertical reels first-frame.

## Single Most Important Rule

**Look less designed, not more.** Every page asks: *would this read at the bar?*

## Single Most Important Output

Build the manifesto-as-document and the idea-first deck cover first. Everything else hangs from those.
