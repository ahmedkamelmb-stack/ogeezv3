# BRIEF — OGeez V3 for Claude Design

A 1-page distillation. The full canon is in `docs/manifesto.md`, `docs/voice.md`, and `docs/visual-guidelines-v3.md`.

## Identity in one breath

OGeez is a Cairo + Riyadh studio held to **one bar** — the bar where a Cairo film sits next to a film made anywhere else and the room cannot tell the difference, except the Cairo film has the better second of silence. Same hand on the film and the campaign. Same craft both ways. Bilingual: idea-native, neither language a translation of the other.

**Client-facing positioning:** *Attention, not volume.*
**Manifesto bookends:** *في مستوى. / عند المستوى، أو مرفوض.*

## What you must know before generating anything

**1. Pick a context.** Six contexts in V3 (carried from V2):
- `house` (default) — OGeez-self decks, social, stationery, recruiting
- `house-dark` — dark-grounded house surfaces
- `film` — *OGeez Presents* (Mabeen, Milliona, الشلة الأصلية, festival, theatrical). A24-precedent: bespoke per-film artwork under a fixed wordmark.
- `oncamera-corporate` — banks, government, B2B, institutional
- `oncamera-consumer` — F&B, telco, retail, consumer pop
- `oncamera-heritage` — national days, anniversaries, cultural
- `house-print` — print-bound

Default is `house`. Mixing contexts is the most common failure mode.

**2. Pick a posture for any deck.** `client.status=first_time` → 11-section template (front-matter compressed to 3-line footer). `client.status=repeat` → idea-first (Slide 1 = idea + image, no studio chrome).

**3. The mouth is a technical parametric SVG, not a deployment headline.** Set `--mouth-lip` for color, `data-state` for motion, `data-treatment` for visual mode. The wordmark is the public face; the mouth is a discipline mark used sparingly. Magenta tooth and red tongue NEVER change.

**4. Motion is held, observational, never swaggery.** Every transition uses a token (`--motion-duration-*`, `--motion-ease-*`). Three named easings cover the system: `pull` (default), `hold`, `lift`. Logo stings come in 4 durations (festival 4s / theatrical 8s / streaming 3s / social-trim 1.2s). The "second of silence" is built in.

**5. Bilingual is idea-native.** The studio writes in whichever language the idea is most native to. Egyptian for Egyptian ideas. Saudi for Saudi ideas. English when the brief asked in English and the idea answered back in it. MSA only on explicit request. Translation is not bilingual; sibling sentences are.

**6. Grain/texture is opt-in only.** Never default in any context. Use only when it's evidence the work was made, never as polish.

**7. The palette is pending.** Tokens carry placeholders. Fresh designer pass is the next step (brief: 5–7 colors, restraint-aligned, surviving deck cover / manifesto print / hire ad three-scenario test). The previous Electric Green / Ultramarine / Epink palette is archived — legal reference only, never deployed.

## The deck system at a glance

14 canonical layouts in `components/`:

| # | Layout | When |
|---|---|---|
| L1 | Cover | First-time client title slide |
| L2 | Headline + body | Standard content |
| L3 | Separator (full-bleed photo) | Section break with image |
| L4 | Separator (mouth bleed-off-edge) | Section break (sparingly) |
| L5 | Data slide (pastel) | Soft-ground charts |
| L6 | Separator (mouth + duotone shadow) | Bold section break (sparingly) |
| L7 | Separator (photo-in-mouth-mask) | Hero key visual (sparingly) |
| L8 | Data slide (saturated) | Chart on color flood |
| L9 | Image-right | Photo + text split |
| **L10** | **Idea-first opener** | **Repeat-client deck slide 1** |
| **L11** | **Bilingual sibling headline** | **Arabic + ◆ + English at equal optical weight** |
| **L12** | **Quote / talent attribution** | **Cast/crew shoutout, awards, press pulls** |
| **L13** | **Timeline / pipeline** | **Production phase grid** |
| **L14** | **Deliverables matrix** | **n×m grid** |

## Single most important rule (V3)

**Look less designed, not more.** Every page asks: *would this read at the bar?* If a design choice is doing decorative work, cut it.

## Single most important output (V3)

The manifesto-as-document. PDF + a quiet HTML page on ogeez.com. The test piece.

---

*Read `docs/manifesto.md` for the spine. Read `docs/voice.md` for operational rules. Read `docs/visual-guidelines-v3.md` for the visual canon. Paste `CLAUDE_DESIGN_PROMPT.md` into Claude Design first.*
