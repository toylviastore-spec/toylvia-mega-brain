# Brag Plan: TOYLVIA™

## What is this app?
Toylvia is a neon, glassmorphic Shopify toy store that turns viral internet memes into physical collectibles — meme keychain plush (Tung Tung Tung Sahur, This Is Fine dog, Sprunki characters), building kits, blasters, vehicles, and puzzles.

## The angle
The internet's weirdest viral characters — the ones you only ever saw on a screen — now exist as toys you can actually hold. Toylvia is a candy-bright, glass-and-glow storefront where every category is its own neon drop. The video is a fast, joyful "viral toy drop" hype reel built entirely from the store's real category cards, taglines, and pink CTA — not generic mockups.

## Hook (first 2-3 seconds)
A line every viewer recognizes the feeling of: **"You saw it on your feed."** — over a bright candy background with soft floating toy orbs. It sets up the turn: the thing you scrolled past is about to become real.

## Key moments (the middle)
- The TOYLVIA™ wordmark resolving in the cyan→pink brand gradient with the turn line **"Now hold it."**
- The six neon glass category cards arriving one-by-one — Building / Collectibles / Vehicles / Blasters / Plush / Puzzles — each with its real store tagline, assembling into the recognizable homepage grid.
- The pink "Search for toys…" bar with a real meme product typing in, then a product card popping with its price and the pink **Add to Cart** button — the actual buy flow.

## Outro / punchline
TOYLVIA™ logo lands center with the line **"Toys that broke the internet."** and the store's real promo strip: **FREE SHIPPING · code TOYLVIA10 = 10% off** · toylvia.com.

## User flow worth showing
Storefront brand reveal → browse the neon category grid → search "toys" → a meme plush product card with price + Add to Cart. The centerpiece scenes (3 and 4) are the real category arc and the real pink search/CTA from `sections/clg-hero.liquid` and `assets/toylvia.css`.

## Tone
- Preset: default
- Creative direction: viral toy drop hype reel
- Interpretation: playful, candy-bright, postable; comfortable 3–5s scenes with snappy entrances and short holds; the store's own color and copy carry the personality — no forced jokes, no corporate language.

## Format: landscape — 1920x1080
## Duration: 20s

## Visual identity (from the project)
- Background: light neumorphic candy gradient (#f9fafb → #e4e8f0)
- Accent: pink `#ff42a1` (hsl 330 100% 63%) and cyan `#21d5ed` (hsl 187 85% 53%); secondary yellow `#ffcb3d`, purple, green, orange
- Text: dark `#1a1a2e`
- Display font: heavy system sans (Segoe UI / system-ui) — the store's actual stack
- Body font: system-ui sans
- Strongest visual element: the neumorphic glass category cards with per-card 315° neon gradients + the pink rounded "All Products / Search for toys…" bar

## Share copy (draft)
We turned the internet's most cursed viral characters into toys you can actually hold. Tung Tung Tung Sahur, the This-Is-Fine dog, every Sprunki — Toylvia ships the meme. 🧸

## Audio direction
- Role: warm upbeat bed with a small number of motion-matched accents
- Music: `happy-beats-business-moves-vol-1-by-ende-dot-app.mp3` (120 BPM, most energetic — fits default/hype)
- Music treatment: start at 0, volume ~0.34, gentle fade-out under the final logo hold; let the bell ring over the bed at the outro
- Music cue guidance: bundled preset `assets/music/cues/...music-cues.json`. Beat grid ~every 0.5s from 3.02s; strong cues at 16.02 / 17.02 / 17.52 / 18.52 / 20.02s. Lock the outro logo slam to a strong cue near 16.0s. Reveal the 6 category cards on the beat grid (every-other-beat) across 6.5–9.0s, then hold the full grid.
- Audio-reactive treatment: subtle — a soft timeline-driven glow breathes on the wordmark/logo at the outro (deterministic glow, not per-frame RMS sampling). No waveform/equalizer visuals.
- SFX posture: moderate; 6–8 cues. Soft drop/card-place per category card, a click on the search/CTA, a chips-collide on Add to Cart, an impact bell on the logo slam.
- Audio-coupled moments: card-by-card grid reveal (drop per card), typed product name in search bar, Add-to-Cart success, final logo slam.
- Restraint rule: no SFX stacked on top of each other; never let sound outrun a readable line; music never above 0.4.

## Storyboard

### Scene 1 — Hook — 3.0s  (0.0–3.0)
Candy-bright background, soft floating pastel toy orbs. Line slams in center: **"You saw it on your feed."** Holds ~2s.
Sequential/interaction: none
Audio intent: bed establishes, light and bright
Audio-coupled idea: none
Music: upbeat, full
Transition mood: clean → Scene 2

### Scene 2 — Brand turn — 3.0s  (3.0–6.0)
Line **"Now hold it."** wipes up; TOYLVIA™ wordmark resolves in cyan→pink gradient.
Sequential/interaction: none
Audio intent: small lift into the reveal
Audio-coupled idea: soft drop as the wordmark lands
Music: upbeat
Transition mood: clean → Scene 3

### Scene 3 — The neon grid — 5.5s  (6.0–11.5)
Six glass category cards arrive one-by-one into the homepage grid: Building "Stack. Click. Create." / Collectibles "Rare finds. Bold drops." / Vehicles "Race past every limit." / Blasters "Aim. Fire. Win." / Plush "Soft hugs all day." / Puzzles "Solve the twister." Full grid holds ~2.5s.
Sequential/interaction: yes — 6 cards pop in on the beat grid (6.5, 7.0, 7.5, 8.0, 8.5, 9.0s), then the full set holds for reading.
Audio intent: each card lands with a soft drop/card sound
Audio-coupled idea: card-by-card reveal, one soft drop per card
Music: upbeat, driving
Transition mood: clean → Scene 4

### Scene 4 — Search & buy — 4.5s  (11.5–16.0)
The pink "Search for toys…" bar; a meme product name types in ("tung tung tung sahur"); a product card pops with price `$14.90` and the pink **Add to Cart** button; the button presses and a tiny "Added ✓" confirms.
Sequential/interaction: yes — simulate typing into the search field, then a button press on Add to Cart.
Audio intent: typing ticks, a click, then a positive success chime
Audio-coupled idea: typed text + simulated tap + success
Music: upbeat
Transition mood: clean → Scene 5

### Scene 5 — Outro — 4.0s  (16.0–20.0)
TOYLVIA™ logo slams center (beat-locked ~16.02s) with **"Toys that broke the internet."** Promo strip underneath: **FREE SHIPPING · TOYLVIA10 = 10% OFF · toylvia.com**. Soft glow breathes on the logo; music fades under the hold.
Sequential/interaction: none
Audio intent: impact bell on the slam, then bed fades out
Audio-coupled idea: final logo slam
Music: upbeat → fade-out
Transition mood: hold to end

**Music mood for this video:** upbeat
**Audio summary:** A bright 120-BPM bed carries the whole reel; soft drops tick off each category card on the beat grid, a click+success chime sells the buy flow, and an impact bell lands the outro logo on a strong cue before the music fades.
