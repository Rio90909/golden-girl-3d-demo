# Golden Girl — 3D Avatar Demo

Fair-skin adult anime girl with long golden hair and blue eyes. She blinks, breathes,
talks with lip-sync + voice, waves, and reacts to touch with hearts.

## Controls
- Talk, poses (relax / wave / arms up / cute), hearts
- Expressions: neutral, happy, sad, surprised, angry + blink on/off
- Outfit / dress colours
- Remove / add each piece separately: jacket, sleeves, outer skirt, shoes,
  hair clips, hair streaks, hair bows (off by default). Modest inner top +
  inner skirt always stay on; no nudity/underwear state
- Hair colour, eye colour, skin tone
- Camera: front / left / right / back / close / full body, drag to rotate, pinch or slider to zoom, auto-rotate
- Backgrounds and reset

## Tech
- three.js 0.187.0 (MIT) + @pixiv/three-vrm 3.6.1 (MIT), vendored in `vendor/`
- Model: AvatarSample_B (VRoid Studio sample, © pixiv Inc.; embedded VRM meta:
  allowedUser=Everyone, commercial use Allow — free to use, alter and redistribute
  under pixiv AvatarSample terms, not CC0). The 15 MB model file is loaded from a
  public mirror at runtime, so it is not stored in this repo.
- Customizations in `index.html`: skin lightened to fair, hair recolored golden,
  irises recolored blue, horn accessories hidden, waist band covering midriff,
  jacket geometry split from inner top by bone weights so it can be removed.
