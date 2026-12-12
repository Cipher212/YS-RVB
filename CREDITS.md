# Credits

YSFlight 2 is a community project that runs the YSFlight flight simulation inside the Godot engine.
It stands on the work of many people.

## Code
- **YSFlight** by **Soji Yamakawa (CaptainYS)** - http://www.ysflight.com - the original simulator
  (flight model, weapons, AI, file formats).
- **YSFlight Community Edition (YSCE)** by the **YSCE Development Committee** -
  https://github.com/YSCEDC/YSCE (and https://github.com/YSCEDC/ysce_public) - the modernised
  YSFlight source this port is built on. The YSCE code in `ysce/` and `ysce_public/` is used under its
  BSD 3-Clause licence (see `ysce/LICENSE` and `THIRD_PARTY_LICENSES.md`).
- **CaptainYS public libraries** - https://github.com/captainys/public (ysclass, ysport, ysgebl, ...).
- **Godot Engine** and **godot-cpp** - https://godotengine.org, https://github.com/godotengine/godot-cpp
  (MIT licence).
- Port, rendering, audio, controls, HUD and tools: the YSFlight 2 team, with code written by
  Anthropic's Claude and Google's Gemini under the team's direction.

## RvB content (aircraft, map, ground objects)
- **Luavi map and ground objects**: **UltraViolet (Waspe414)**.
- **Ground objects** (beach party, dock house, fishing hut, oil rig; repaints of 2ch fishing boat,
  hummer, pickup AA): **CrazyPilot**.
- **2ch ground-object pack**: the **2ch** YSFlight community creators.
- The original credits and permission notes shipped with each pack are kept next to the files
  (for example `godot_project/user/RvB/ww3/credits_and_permissions.txt`). Please respect them.

## Sounds
- Stock YSFlight sound effects (`godot_project/sound/`), from YSFlight / YSCE.
- `godot_project/sound/catapult_latch.wav` = "clank1.wav" from **Mechanical Sounds** by **BMacZero (Brian MacIntosh)** -
  https://opengameart.org/content/mechanical-sounds - CC0 (public domain).
- `godot_project/sound/catapult_steam.wav` = the catapult stroke's steam release, generated from noise by
  `tools/make_catapult_steam.py` (no recording used, so nothing to credit; CC0 by construction).
