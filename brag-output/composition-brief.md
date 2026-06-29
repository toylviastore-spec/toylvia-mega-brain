# Hyperframes Composition Brief: TOYLVIA™

## Objective
Create a short launch-style brag video for TOYLVIA™, a neon glassmorphic Shopify toy store that turns viral internet memes into physical toys.

## Output
- Composition directory: `brag-output/composition/`
- Rendered video: `brag-output/brag.mp4`
- Format: landscape — 1920x1080
- Duration: 20 seconds

## Source Material
- Project root: `C:\Users\zikob\OneDrive\Desktop\Toylvia Mega-Brain`
- Primary files read: `sections/clg-hero.liquid`, `sections/announcement-bar.liquid`, `assets/toylvia.css`, `blog-articles/01-tung-tung-tung-sahur.md`
- Product name: TOYLVIA™
- Tagline / strongest claim: "Toys that broke the internet."
- Key UI to recreate: the neumorphic glass category cards (per-card 315° neon gradients) and the pink rounded "Search for toys…" / All Products bar
- Copy that must appear verbatim:
  - Category names + slogans: Building "Stack. Click. Create." · Collectibles "Rare finds. Bold drops." · Vehicles "Race past every limit." · Blasters "Aim. Fire. Win." · Plush "Soft hugs all day." · Puzzles "Solve the twister."
  - "Search for toys…"
  - "FREE SHIPPING on every order!" / "Use code TOYLVIA10 for 10% off your first order"

## Creative Direction
- Tone preset: default
- Creative direction: viral toy drop hype reel
- Interpretation: playful, candy-bright, postable; snappy entrances, short readable holds; the store's real color + copy carry the personality.
- Angle: The internet's weirdest viral characters now exist as toys you can hold. A joyful drop reel built from the store's actual category grid and pink CTA.
- Hook: "You saw it on your feed." over a candy background with floating toy orbs.
- Outro / punchline: TOYLVIA™ + "Toys that broke the internet." + real promo strip.
- Avoid: generic SaaS language, abstract filler visuals, unrelated redesign.

## Visual Identity
- Background: light neumorphic candy gradient (#f9fafb → #e4e8f0)
- Text: dark #1a1a2e
- Accent: pink #ff42a1, cyan #21d5ed; plus yellow #ffcb3d, purple, green, orange
- Display font: system sans (Segoe UI / system-ui), heavy weight — the store's real stack
- Body font: system-ui sans
- Visual references: glass category cards w/ neon per-card gradients, pink rounded search pill, cyan→pink gradient wordmark, soft floating orbs.

## Storyboard
Use `brag-output/brag-plan.md` as the creative contract.

Scene summary:
1. Hook — 3.0s — "You saw it on your feed."
2. Brand turn — 3.0s — "Now hold it." + TOYLVIA™ gradient wordmark
3. Neon grid — 5.5s — 6 category cards pop in one-by-one with real slogans, full grid holds
4. Search & buy — 4.5s — pink "Search for toys…" types a meme product, product card + pink Add to Cart, "Added ✓"
5. Outro — 4.0s — TOYLVIA™ logo slam + "Toys that broke the internet." + promo strip

## Audio
- Audio role: warm upbeat bed with motion-matched accents
- Audio arc: bright bed throughout → soft drops per card → click+success on buy → impact bell on outro slam → music fades under final hold
- Music: `assets/music/happy-beats-business-moves-vol-1-by-ende-dot-app.mp3` at volume 0.34
- Music treatment: start 0, fade-out under the final logo (last ~1.5s); let the bell ring over the bed
- Music cue guidance: bundled preset `assets/music/cues/happy-beats-business-moves-vol-1-by-ende-dot-app.music-cues.json`. Beat grid ~0.5s from 3.02s; strong cues 16.02/17.02/17.52/18.52/20.02. Reveal 6 cards on beat grid 6.5–9.0s (`// beat-grid`); lock outro logo slam to strong cue 16.02s (`// beat-locked`).
- Audio-reactive treatment: subtle — deterministic timeline glow breathes on the wordmark/logo (NOT per-frame RMS; extraction intentionally skipped to keep the timeline deterministic and the render reliable). No waveform/equalizer visuals.
- Audio-coupled moments:
  - Scene 3 card grid — one soft drop / card-place per card on each beat
  - Scene 4 search — a couple soft key ticks while typing; click on the field; chips-collide success on Add to Cart
  - Scene 5 — impact bell on the logo slam
- SFX selection guidance (already copied into `assets/sfx/`): `interface/drop_001`, `interface/drop_002`, `casino/card-place-1`, `casino/card-place-2` for cards; `interface/click_001` for the search/CTA; `casino/chips-collide-2` for Add-to-Cart success; `impact/impactBell_heavy_000` for the outro slam; `interface/bong_001` available as a soft accent.
- Volume policy: music 0.34; SFX 0.55–0.8; bell 0.8.
- Audio files: all copied into `brag-output/composition/assets/`.

## Hyperframes Instructions
Use the current `hyperframes` skill and CLI workflow. Standalone monolithic `index.html` (no sub-compositions). Single paused GSAP timeline at `window.__timelines["main"]`. Root is a sized 1920x1080 box; full-bleed background goes on an absolute child, not the root. Every visible timed `<div>` gets `class="clip"`; `<audio>` clips are direct children of the root with ascending `data-track-index` (music = 10, SFX 11+). Keep all text readable. Stay 18–22s. Run lint + validate + inspect; fix all errors before render.
