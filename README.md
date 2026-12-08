# Golden Girl Studio v2

Fair-skin adult anime girl with long golden hair and blue eyes. She blinks,
breathes, talks with a small natural mouth + voice, waves, and reacts to touch.

**Open with cache-busting:** https://rio90909.github.io/golden-girl-3d-demo/?v=2
(the page shows a pink **v2 NEW** badge; if you don't see it, your phone is
showing an old cached copy — open the ?v=2 link or hard-refresh)

## Editor (tabs)
- **Outfits** — 15 presets (princess, red/blue dress, black party, white angel,
  school, casual, winter coat, summer, maid cafe, idol stage, royal gold,
  denim, rose garden, swim top + shorts), random outfit, save look, reset
- **Clothes** — every piece separately editable: jacket, sleeves, top/swim top,
  skirt, inner skirt, shoes, hair clips, hair bows — each with on/off, colour
  picker, pattern (plain/stripes/dots/plaid/stars) and opacity.
  Every cloth piece is removable; removing the inner skirt shows modest
  shorts. Final minimum is swim top + shorts — no nudity state.
- **Hair** — colour presets + custom colour, shine, volume, back-hair length,
  wind/sway, front hair on/off, back hair on/off, streaks on/off + colour.
  A golden scalp cap + back panel fills the empty hair area so there is no
  bald-looking gap from front, side or back.
- **Face** — expressions, poses, blink on/off, eye colour, skin tone
- **Camera** — front/left/right/back/close/full body, zoom in/out buttons +
  slider, move girl up/down buttons, auto-rotate, backgrounds.
  Drag sideways to turn, drag up/down to move her, pinch to zoom.
- Saved look persists in localStorage.

## Tech
- three.js 0.187.0 (MIT) + @pixiv/three-vrm 3.6.1 (MIT), vendored in `vendor/`
- Model: AvatarSample_B (VRoid Studio sample, © pixiv Inc.; embedded VRM meta:
  allowedUser=Everyone, commercial use Allow — free to use, alter and
  redistribute under pixiv AvatarSample terms, not CC0). The 15 MB model file
  is loaded from a public mirror at runtime, so it is not stored in this repo.
