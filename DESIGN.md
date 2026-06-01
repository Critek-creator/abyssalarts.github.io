# DESIGN.md — Abyssal Arts Website

<!-- Emitted by /aegis --design --emit (visual + designlang path) 2026-06-01. -->
<!-- Source: designlang 12.14 extraction of https://abyssal-arts.com/ (Grade A, 94/100) -->
<!-- + Playwright full-page screenshot (1280px). SvelteKit 2 / Svelte 5 / Cloudflare. -->
<!-- Schema: ~/.claude/skills/frontend-craft/references/design-md-template.md -->

## 1. Visual Theme & Atmosphere

The Abyssal Arts site is a **developer-terminal marketing site** — a CRT/shell
aesthetic rendered for the web. The page literally frames itself as a terminal: a
`guest@abyssal-arts:~$` prompt at the top and a `[uptime] [privacy: nominal]
[env: production]` status line beneath the hero. Void-black canvas, amber phosphor
text, monospace everywhere, with a single serif-italic voice for pull-quotes.

- **Personality:** "developer terminal" — privacy-first, no-nonsense, CRT phosphor.
  Sentence-case, tight headings, friendly but spare ("Privacy-first Android apps and
  developer tools. No ads. No subscriptions. No data harvesting.").
- **Density:** sparse / editorial — generous void between sections; content fades up
  on scroll.
- **Temperature:** warm (amber phosphor on void).
- **Signature:** amber-on-void + JetBrains Mono + literal terminal chrome (shell
  prompt, status line, `> ` cues) + a Times New Roman *italic* tagline. Shared identity
  with the Brain Dump app (same void `#080806` + amber phosphor + JetBrains Mono).
- **Voice:** `you`-only pronoun, sentence case, tight. Tagline: *"Built from the deep
  end — for the ones who live there."*

## 2. Color Palette & Roles

8 disciplined tokens (designlang Color Discipline 100/100). Background is the same
void as the app.

| Token (role) | Hex | 60-30-10 band | Notes |
|--------------|-----|---------------|-------|
| bg base | `#080806` | dominant (60%) | void black (matches app `voidBlack`) |
| bg raised | `#0f0f0d` | dominant | slightly lifted surface |
| text muted | `#b09860` | secondary (30%) | most-used token (tan-amber body/labels) |
| text dim | `#8b6914` | secondary | secondary amber (borders, dim text) |
| text faint | `#3d2f0a` | secondary | very low-emphasis / dividers |
| accent | `#d4890a` | accent (10%) | amber accent (matches app `amberVivid`) |
| primary | `#f59e0b` | accent | brightest amber — headings, primary CTA |
| status green | `#7ba05b` | accent | terminal/status success accent (use sparingly) |

- **Gradients:** amber→transparent linear fades (`rgb(139,105,20)→transparent`,
  `rgb(61,47,10)→transparent`) for soft section edges.

> **Craft notes:** void background (`#080806`, never pure `#000` for surfaces —
> though `#000000` appears in the raw scan, prefer the void tokens). Amber ramp
> (`#3d2f0a` → `#8b6914` → `#b09860` → `#d4890a` → `#f59e0b`) is the phosphor scale;
> keep ≤1 non-amber accent (the `#7ba05b` status green). WCAG 100% in the extraction.

## 3. Typography Rules

Two families: **JetBrains Mono** (self-hosted, weights 300/400/500/600/700 — primary,
everything) + **Times New Roman** (serif, italic — voice/pull-quotes only). The serif
is the one deliberate break from the app's mono-only rule, reserved for tagline voice.

| Level | Size | Weight | Line-height | Letter-spacing | Tags |
|-------|------|--------|-------------|----------------|------|
| H1 / hero | 56px | 700 | 64.4px (~1.15) | normal | h1 |
| H2 | 22px | 600 | 37.4px (~1.7) | normal | h2 |
| Title | 20px | 600 | 34px | normal | div |
| Body (base) | 16px | 400 | normal | normal | body/p |
| Body light | 15px | 300 | 25.5px | normal | p, a |
| Small | 14px | 400 | 22.4px | normal | div |
| Meta | 13px | 400 | 22.1px | normal | nav, span, a |
| Label caps | 12px | 600 | 20.4px | **2px** | a, p |
| Micro caps | 11px | 400 | 18.7px | **2px** | nav, footer |

> **Craft notes:** 11 sizes, modular-ish ramp; line-heights ARE explicit (unlike the
> app — good). Small labels/nav use **2px letter-spacing tracked caps** — the terminal
> signature; keep it on eyebrows, nav, and labels. JetBrains Mono carries all UI; Times
> New Roman *italic* is reserved for voice quotes only — do not spread the serif into UI.

## 4. Component Stylings

designlang detected: cards, links, navigation, footer, modals, badges.

```
Button (e.g. "EXPLORE PRODUCTS")
  amber outline (1px), SHARP corners (0 radius), tracked caps label, void fill
Nav (top + footer)
  pipe-separated, centered, dim-amber tracked caps
  (BRAIN DUMP | RIFT | THE VAULT | ABOUT | FEEDBACK | PRIVACY)
Terminal chrome (signature)
  shell prompt header "guest@abyssal-arts:~$"
  status line "[uptime Ns] [privacy: nominal] [env: production]"
  "SCROLL" cue; eyebrow labels in tracked amber caps ("ANDROID STUDIO")
Borders : 1 / 2 / 3px, solid only, no radius
Badges  : present (e.g. price/版 tags) — amber on void
```

> **Interaction states (hover/focus/active): (unspecified — agent should ask).**
> designlang sampled 0 hover deltas; not captured in this pass. Every link/button needs
> a visible hover (amber brighten) + focus-visible ring — verify in code. **Forms /
> empty / loading / error: N/A** for this static marketing landing (0 forms detected).

## 5. Layout Principles

- **Spacing base:** 4px. Observed scale: `4 / 6 / 8 / 10 / 12 / 16 / 20 / 24 / 28 / 32
  / 36 / 40 / 48 / 60 / 80 / 260`. Section gaps are large (48/60/80/260) — deliberately
  sparse, editorial pacing with generous void between blocks.
- **Macro ≫ micro:** big section rhythm vs tight inline spacing — keep it.
- **Alignment:** left-aligned hero content, centered nav/footer.

## 6. Depth & Elevation

**No box-shadows.** Depth/glow comes from **amber text-shadow (phosphor bloom)** +
luminance surface lift — the same void-aesthetic principle as the app.

```
text-shadow (phosphor glow):
  md : rgba(212,137,10,0.15) 0 0 15px
  lg : rgba(212,137,10,0.15) 0 0 20px
  xl : rgba(212,137,10,0.15) 0 0 30px, rgba(212,137,10,0.08) 0 0 60px
surface lift: #080806 (base) → #0f0f0d (raised)
corners: SHARP — 0 radii (terminal aesthetic)
```

> **Craft notes:** never add box-shadows or rounded corners — the glow is in the *text*,
> not the box. Layered text-shadow (15→60px) is the bloom signature.

## 7. Do's and Don'ts

```
DO:
  - void-black background (#080806); amber phosphor text
  - JetBrains Mono for all UI; Times New Roman ITALIC only for voice/pull-quotes
  - lean into terminal chrome: shell prompt, status line, "> " cues, "SCROLL"
  - tracked caps (2px letter-spacing) for eyebrows, nav, labels
  - amber text-shadow glow for emphasis (not box-shadow)
  - sharp corners everywhere (0 radius)
  - generous void between sections; fade-up content on scroll
  - sentence-case, you-only, spare copy

DON'T:
  - rounded corners or box-shadows (glow lives in the text)
  - white / near-white backgrounds; system sans-serif fonts
  - spread Times New Roman into UI (voice quotes only)
  - generic AI-slop: VibeCode purple, glassmorphism, uniform card grids, safe blue-500
  - more than one non-amber accent (only the #7ba05b status green)
```

## 8. Responsive Behavior

- **Breakpoints:** `sm` 600px, plus a 400px max-width tier (designlang-detected).
- **Desktop-first hero** (captured at 1280px); nav collapses on narrow widths.
- **Touch targets:** ensure ≥44px on the pipe-nav links at mobile (verify — narrow
  tracked-caps nav is a common tap-target risk).

## 9. Agent Prompt Guide

```
QUICK COLOR REFERENCE
  bg #080806 / raised #0f0f0d
  text #b09860 (muted) / #8b6914 (dim) / #f59e0b (bright) / #d4890a (accent)
  status-green #7ba05b (sparingly)   glow rgba(212,137,10,0.15)

QUICK TYPE REFERENCE
  JetBrains Mono (300–700) for everything; Times New Roman italic for voice quotes.
  hero 56/700 · h2 22/600 · body 16/400 · tracked caps 11–12 @ 2px letter-spacing.
  4px spacing base; SHARP corners (0 radius); amber text-glow, no box-shadows.

READY-TO-USE PROMPTS
  • "Build a <section> for the Abyssal Arts site per DESIGN.md: void #080806 bg,
    JetBrains Mono, amber phosphor text (#f59e0b headings, #b09860 body), sharp
    corners, amber text-shadow glow (no box-shadows), tracked-caps labels (2px),
    terminal chrome where it fits (prompt/status cues). Times New Roman italic only
    for a voice pull-quote. Keep the developer-terminal personality; avoid the Don'ts."
  • "Review this page against DESIGN.md — flag rounded corners, box-shadows, non-amber
    accents, system fonts, or white backgrounds."
```

---
<!-- Maintenance note (not design): designlang flagged 286 duplicate CSS declarations. -->
