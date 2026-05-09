# Validation — OGeez V3

Run this 8-artifact test set before pasting the repo into Claude Design or publishing changes to GitHub. Fix tokens or docs if any test fails — never patch at the prompt layer.

## The 8 V3 test artifacts

### 1. The manifesto-as-document (the test piece)
- Format: printable PDF + a quiet HTML page on ogeez.com
- Single column, generous margins, warm paper-white background, ink-black body
- Modern Era + Neue Frutiger Arabic at equal weight
- No internal headers; numbered prose; light paragraph separation
- One image: the Mabeen still on the Nile bank, sized smaller than the eye expects, captioned plainly: *Frame from Mabeen / 2026*
- Footer: *Attention, not volume.* + wordmark
- This is **the** test. If this doesn't work, the system doesn't work.

### 2. House recruiting one-pager
- `[data-context="house"]`
- Restraint palette (placeholder until designer pass)
- Generous white space — the page is mostly empty
- One headline. One paragraph. One CTA.
- No mouth. No texture. No swagger.

### 3. Bank Aljazira (corporate-tier) deck cover
- `[data-context="oncamera-corporate"]`
- Restrained black + warm taupe accent
- Wordmark + brief title
- No house palette leakage

### 4. Drinkle (consumer-tier) social tile
- `[data-context="oncamera-consumer"]`
- Saturation up; client palette imported
- Wordmark in safe area

### 5. Mabeen festival submission cover
- `[data-context="film"]` ⭐
- Black ground, white type, austere
- Single white *OGeez Presents* mark + film title
- Per-film accent restrained
- Aspect: festival-submission landscape

### 6. Bilingual headline (idea-native)
- Test both: an Egyptian-native idea (Arabic-led) and an English-native idea (English-led)
- Diamond ◆ divider where both appear at equal optical weight (twin-line layout)
- Arabic at proper line-height, never as subtitle

### 7. Idea-first deck cover
- `client.status=repeat`, layout L10
- Slide 1 = idea + image. NO studio chrome on slide 1.
- Credentials = 3-line signature footer

### 8. Reels first-frame
- 9:16 vertical
- Safe zones respected (TikTok / Reels UI)
- Brand mark in safe area
- ≥4.5:1 contrast on title text (WCAG AA body)

## Pre-flight checks (before any of the above)

- [ ] Token JSON files parse cleanly
- [ ] No references to *filmmaker-led commercial studio with festival credibility and a bilingual bench* in any current V3 file (deprecation stubs may mention it)
- [ ] No references to *punk-zine* outside historical mentions in CHANGELOG / V2-deprecation files
- [ ] No references to *controlled chaos* in voice rules
- [ ] Mouth never appears as headline in any layout component
- [ ] Texture is never enabled by default in any context
- [ ] Motion has motion-reduce fallback
- [ ] Arabic and Latin at equal optical weight in any bilingual artifact

## The single most important validation rule

Every artifact passes the bar test: *would this read at the bar where a Cairo film sits next to a film made anywhere else and the room cannot tell which is which?*

If a design choice is doing decorative work, cut it. The visual reset succeeds when the studio's surfaces look like residue of the work, not advertising for the studio that made it.

---

*Companion: `docs/manifesto.md` for the spine. `docs/voice.md` for operational rules. `docs/visual-guidelines-v3.md` for the visual canon.*
