# YSFlight RvB Edition - v0.9.3 (pre-alpha)

YSFlight's flight simulation (YSFlight Community Edition) running inside the Godot 4 engine, built for
the RvB (Red vs Blue) community events. **This is a pre-alpha test build**: expect bugs and missing
features. You can set up offline RvB events on the Luavi map, or use Free Flight.

**Install and run on Windows:**

1. [Download the v0.9.3 game ZIP](https://github.com/Cipher212/YS-RVB/releases/download/v0.9.3-pre-alpha/YS-RVB-0.9.3-pre-alpha.zip).
2. Right-click the downloaded ZIP, choose **Extract All**, and open the extracted folder containing `Play.bat`.
3. Double-click **Play.bat** (Windows may show it as **Play**). Nothing else to install: the game is ready to run.
   Keep the whole extracted folder together.
4. Choose **TRAINING** for lessons, **FREE FLIGHT** to explore, or **LOCAL** to set up an offline event.

See the [full installation guide and troubleshooting](#how-to-play-step-by-step-guide-no-computer-skills-needed) below.
Download updates into a new folder; your saved control settings are kept separately.

**Known limitations:** Combat AI remains experimental and still has known combat-test failures;
AI-driven matches may not behave correctly. Online play is unavailable. Red's native refueling contact
and basket marker use the left drogue, but its approach-director deflection still needs a HUD adjustment.
This release does not establish a locked-60-FPS guarantee.

**New in v0.9.3 — 12 December 2026 (changes since v0.8.0, the last public release).**
Versions v0.9.0, v0.9.1 and v0.9.2 were built and tested locally but never published; their changes are listed
further down and are all part of this release.

**Ready-to-run download (new)**
- The game now ships as `YS-RVB.exe` with everything packed in: unzip and double-click `Play.bat`.
  No Godot download or first-start setup any more.

**Event scoring (new)**
- Every pilot and team now earns points during an event: air kills, ground targets by category (SAMs, AAA, hangars,
  ships, runways and more), kamikaze, UCAV and swarm-drone kills. Losses cost points: being shot down, crashing, a belly
  landing or a dead stick.
- Specials for big sorties: TOPGUN, ACE (5 kills in one sortie), METAL RAIN, DEMOLITION, SURVIVAL, CARPET RUN and
  DECOMMISSIONED.
- Points pop up where the target was on your screen. If it was off screen, the popup appears toward that side.
  The scoreboard has points columns and a rules list showing how every point is earned.
- Exit rules: stop in a rearm area to leave the match for free. A jet that can still fly cannot be left anywhere else;
  a stranded jet can be left for a small cost (dead-stick recovery on your own runway, or a belly landing).
- If a pilot disconnects, the AI flies their jet until they reconnect (same name and address within the match).
  The AI's kills and specials go to the team; the pilot keeps their SURVIVAL clock.
- `Watch_Scoring.bat` shows every points popup and some sample scoreboards.

**Commander and the Command Room (new)**
- A team commander plans the match from the Command Room: AI flights with posture, formation and preferred height,
  waypoint, Area Attack, Attack-Move and Strike Area orders, Strike Packages, RTB, escorts and the drone swarm call.
- Matches open with 4:00 of Staging to set up flights, then everyone launches together (START NOW skips the wait).
- Orders and messages to human pilots, a human lead's wingman commands (including Disperse), a 2.5D battlespace view
  [V], current/satellite map layers and its own sound set.
- Pilot callsigns, a Waiting Line, and a live Luavi hangar map where you pick your aircraft from your team's hangars.

**Combat AI rebuilt (steps 0-11)**
- AI sees like a pilot (eye cone, one known-contacts list per aircraft), uses missiles by the player's rules, has
  per-aircraft skill levels and posture, plays as a team, flies strikes against ground targets and SAMs, and an
  electronic-warfare specialist jams enemy locks.
- Attackers rank short-range anti-air first, sidestep threats, toss bombs, strafe with longer bursts and use flares
  on time. AI spots vehicles at 7 km and ships at even ranges.
- Combat AI is still experimental.

**Weapons and targeting**
- Ace Combat style targeting: tap E for the next target, hold E for a padlock; "/" toggles the padlock.
- New LRAAM long-range missile; AIM-120 range 22 km; every air-to-air missile self-destructs after a miss.
- One-button countermeasures.

**Carriers and navy**
- Carrier catapult launches (since v0.9.1), taxiing onto the catapult, 3-wire arresting landings with grades and
  bolters, a meatball landing aid, AI carrier launches and recoveries.
- Rough seas (Sea State 3-4) with heaving ships, warships heel in turns; Red's destroyers are now an animated Type 055.
- Submarine fighter drones deployed by the commander.

**Heavy aircraft**
- AI heavies (B-1, Tu-22 and others) spawn in their hangars at Cole and Sakhet, wait for the fighters, take off,
  land, use the heavy pad and re-launch. Ground thrust reverser for the B-1 and Tu-22 (hold ".").

**Looks and effects**
- Shot-down aircraft break into their own pieces and fall heavily; airbase buildings can be destroyed and leave
  burnt-out wrecks.
- Afterburner nozzles open and close with thrust on all 43 afterburning jets; shock-cone flash, high-G wing vapour,
  falling chaff glitter, smoke and fire from critical damage.
- Soft ground shadows close to the ground; far aircraft keep their true size and colour on Low detail.
- F-16 wide-angle HUD and several new bespoke cockpits.
- Steep landings can collapse the gear into a belly slide (also in replays).
- Free Flight Luavi: rebuilt coastlines, roads draped on the terrain, baked cities, farms, ruins and volcano steam.

**Online play groundwork (not playable online yet)**
- A match can now run on its own with no graphics, sound or menus, the way a server will run it. The match owns its
  start countdown and weather, so one player's menu can never pause it.
- The rules for what a server sends to players are defined and tested.
- If a map fails to load, the game returns to Home with a short message.

**Known limitations:** online play is not available yet; combat AI is experimental; no locked-60-FPS claim.

**From v0.9.2 — 15 November 2026 (not published separately):**

**Faster departures at every airfield**
- Jets in a taxi line no longer crawl behind a leader that is still taxiing: the whole 16 v 16 opening (7 + 7 + 2 jets per side at the four main fields plus the Highway and Dirt strips) now has every jet airborne in about 65 seconds
  (was about 77). Last jet off: Cole 64 s, Baluut 63 s, Sakhet 65 s, Mantaruun 61 s, Highway 26 s, Dirt 30 s. Blue and red finish within 2 seconds of each other.
  In the final test, all 32 jets took off with no collisions and nobody left the pavement.
- Bends on the Dirt strip are taken at a sensible speed, and jets turn onto the runway slightly faster (20 kt).

**You on the ground, the AI gives way**
- If you taxi in a jet and are on a certain collision course with an AI jet, the AI brakes and stops about 10 m short of you (taxiing only, never on the runway roll-out).
  If you block its route for 15 seconds it looks for another way round. It does not react to jets that are merely nearby, parked beside the route, behind it or in the air.
  One case is still not avoidable: a jet crossing in front of you at about 40 kt from close range.

**Two test launchers for owners**
- `Catapult_Tests.bat`: fly the carrier catapult launch yourself, or run `Catapult_Tests.bat verify` (about 15 minutes) / `Catapult_Tests.bat verify quick` (seconds) for an automatic PASS or FAIL.
- `Watch_AI_Scramble_16v16_All_Airfields.bat`: watch the 16 v 16 opening at all six airfields at once (keys 1-6 pick the field, C camera, +/- speed), or run it with `verify` (about 1 minute) for an automatic PASS or FAIL.
- The `verify` modes need Python 3 on your PC. Playing does not.

**From v0.9.1 — 15 November 2026 (not published separately):**

**Carrier catapult launch**
- On the sailing Luavi carriers you can now start on a catapult (bow or waist) and be launched like an arcade carrier take-off:
  a 3-second hold with a 3-2-1 cue, then about 2 seconds of steam-powered stroke up to 190 kt relative to the deck, with steam and sound.
- Throttle, gear, flaps, brakes and weapons are locked until the nose wheel leaves the deck. There is no automatic pitch-up:
  you hold back stick yourself, or a hands-off jet sinks. If you are shot down or the carrier is sunk during the launch, the jet is lost.
- Allowed jets: multirole, stealth, attacker, CAS and gunner types. Heavy and support aircraft cannot use the catapult.
- Both carriers are now Nimitz-class (Red's carrier is a stand-in until a ramp-launch carrier is modelled). The old deck start spots were replaced
  by the four catapult starts in the Luavi, Luavi Airstrike and Luavi Free Flight maps.

**Smaller changes**
- The dust puff on touchdown is smaller and gone after about a second and a half.

**Not yet done:** taxiing to a catapult, the landing-aid "meatball" near the carrier, and re-arming on the deck are the next package.

**From v0.9.0 — 14 November 2026 (not published separately):**

**Airfield and ground operations (biggest change)**
- AI jets now taxi, line up, take off and land like a small airport. They taxi at about 36 kt on straights (15-20 kt in turns),
  take off in a rolling, staggered line (the next jet starts rolling when the one ahead is clear), and use the runway end
  that faces the fight instead of backtracking.
- Landings use harder braking and take the first taxiway exit. Arrivals wait for queued departures, so jets no longer
  meet head-on on the runway.
- A full 16v16 event (7 + 7 + 2 jets per side at four airfields, plus the Highway and Dirt strips) now gets every jet airborne
  within about 80 seconds, with no collisions or pavement excursions in the final test.
- Luavi AI start positions moved onto the taxiways near the departure end, parked jets face their first taxi leg, and
  runway-end connectors were added at Baluut, Sakhet and Mantaruun.
- New **Highway** and **Dirt** strips (a road runway and a dirt strip) with their own taxi/takeoff plans.
- Takeoff runs and landing brakes are tuned per aircraft class (landing roll about 650 m).

**Gear and ground feel**
- Aircraft gear now has real suspension: nose dip when braking, squat and rebound. Drawn gear legs follow the suspension,
  and the chase camera is smoothed over bumps.
- Wheel rumble, brake hiss and a squeal near stop for your own aircraft.

**HUD, radar and cockpit**
- Radar scope restyle: thin smoothed lines, compass rim, a lock line under the scope, range/filter labels in the corners.
- Friendly aircraft get Ace Combat-style blue target boxes (type, callsign, distance, closure rate); hostile boxes show the pilot callsign too.
- F-16 cockpit interior has static lighting. Lock/no-lock/jam cues are silent in external views.

**Effects and world**
- Sun glare rework and day-cycle tuning; team- and class-coloured tracers, per-barrel gun flashes, gun wisps and aircraft hit effects.
- 81 m Kyano and Rudovia monument flags with a waving-cloth shader.
- Luavi map update: new heavy anti-aircraft guns, rebuilt maintenance hangars, large hangars, refuelling turnarounds,
  supply and container ships, staff cars, a drone base and many more ground objects.
- Loitering-drone models were reshaped.

**Drone swarms**
- Each team can vote to launch loitering-drone swarms from launch sites along salvo routes (up to 160 live drones), with warnings,
  counting, and replay support. Backspace opens the swarm menu.
- Ground SAM/AAA are smarter: they target the nearest engageable aircraft, reload in batches and shoot-look-shoot.

**Combat AI**
- Turn-fight work: AI fights for angles with energy, uses flaps and a merge brake, no longer cuts pull at low speed,
  fires a head-on burst, and tracks a tally (visual contact) rule with 3.5 km all-round eyesight.
- Combat AI is still experimental; it can still be beaten easily from behind and on the deck.

**Flight, tools and benchmarks**
- Straight and Level now holds height at any altitude; wrecks pitch along their ballistic path.
- A scripted showcase benchmark (`Benchmark.bat`), plus an AI test bench for developers (not shipped in this package).

**Known limitations (unchanged):** AI-driven matches may not behave correctly; online play is unavailable; Red's air-refuelling
director HUD still needs adjustment; no locked-60-FPS claim. The F-104 and MiG-25 can still crash on short final.
Sample timings: Medium 16v16 143 avg FPS / 78 1%-low on an idle plugged-in laptop (1080p).

**New in v0.8.0 — 2 November 2026 (changes since v0.7.1):**

**Training, home screen and controls**
- A new home screen adds a Luavi wireframe backdrop, aircraft flybys, and direct access to Training and Replays.
- Training includes 37 first-pass missions, flight timers, finish conditions and landing feedback, plus a dedicated airstrike range.
- New default controls use **W/S** for throttle, **Page Up/Page Down** for maximum/idle throttle, **X** or **4** for flare/chaff,
  and **Alt + mouse** for free look. **Home** also recenters the view. Existing saved custom bindings are retained.
- **Backspace** opens the native autopilot menu for straight-and-level flight, circling, or disengaging.
- Cockpit camera tuning saves directly to aircraft DAT files. Glass HUD alignment and camera-switch prewarming are improved;
  off-boresight HUD styling and vector drawing have also been updated.

**Recorded flights and spectator tools**
- A replay library provides playback controls, timeline seeking, reverse playback, cameras and tactical overlays.
  Retention settings, protected recordings and interrupted-recording recovery help manage saved flights.
- Movie Maker can export video through FFmpeg. Video export requires a separate `ffmpeg.exe`, selected in the export dialog;
  FFmpeg is optional and is not needed to play the game or watch replays.
- Loading transitions, replay reconstruction and recorded ship wakes have received fixes and performance work.

**World, fleets and support aircraft**
- Luavi carrier groups now sail patrol circuits with moving-deck support and visible ship wakes.
- Each team has a submarine that periodically surfaces and launches a small group of UCAV drones, with team spotting and scoring.
- The scenery library has expanded with airfield equipment, buildings, industrial and coastal objects, vegetation and rocks.
  Many new library assets are available for placement rather than automatically added to every map.
- Blue uses an E-767 AWACS and KC-767 tanker; Red uses an A-50 AWACS and IL-78 tanker with their dedicated models.
- Each tanker has one active refueling spot: Blue's centerline boom and Red's left-wing drogue. Native contact and guidance
  use the matching geometry, including neutral Free Flight. Existing transfer rate and contact tolerances are retained.

**Flight, weapons, effects and stability**
- Engine core and afterburner spool are simulated in sequence, with matching exhaust, nozzle glow and sound.
  Stall behavior and cockpit touchdown motion have been revised.
- EW aircraft gain LAGM loadouts; compatible aircraft can carry a passive ECM pod. Red aircraft use the L-266 pod model.
- Cloud rendering, flare appearance, low-flying aircraft surface wash and high-quality water mist have been updated.
- Native fixes address removed-ground-object references, spatial-grid boundary omissions and excessive combined elevator/trim authority.
  Multiplayer seat and sensor groundwork is included; it does not enable online play.

**New in v0.7.1 — 21 October 2026 (changes since v0.7.0):**

**Ground resupply**
- Stop in an allied service area with wheel brakes applied and throttle at idle to open **Resupply**.
  The event map uses the painted Luavi service aprons; Free Flight retains its existing native service
  stops. Allied carriers support servicing while stopped relative to the deck.
- Choose internal fuel and a compatible hardpoint loadout, optionally replenish gun ammunition and
  flares/chaff, then **Apply**. Choices are validated together before changing the aircraft.
- Leaving the service window repairs the aircraft even if no fuel or weapons were selected. Repair
  happens once per service interaction, rather than continuously while the window is open.
- Mouse flight steering becomes a cursor; arrows/Tab navigate the form. Brake release or throttle-up
  dismisses the window and restores flight input. **Done** keeps it dismissed until service conditions
  are broken; a throttle-up/idle cycle can reopen it without moving.
- **Change Aircraft** returns to the normal hangar, including selection of a different spawn point.
- The window follows the RvB theme, with a Revamped heading and Aces body text.

**Radar, targeting and support aircraft**
- Player radar/fire control now uses a shared native sensor picture, including class-specific sensing,
  radar cross-section, visual/IRST contacts and datalink information. Guided shots require the
  appropriate confirmed target; missing locks give clear feedback without consuming a missile.
- Radar power can be toggled with **L**. Radar scope and cockpit MFD share contact, selection, jamming
  and warning symbols; weapon-range rings come from the native weapon data.
- Team AWACS aircraft provide wide-area coverage and can support player AIM-120 shots using their
  datalink picture. AWACS support has explicit range, visibility and jamming rules.
- Flyable **EA-18G / J-16D EW aircraft** gain a **15 km jammer**, toggled with **I**, affecting enemy
  radar/datalink information. EW aircraft remain selectable rather than automatically added to matches.
- Player AIM-120s have radar-supported flight, coasting on the last known track when support is lost,
  and an active terminal seeker. HUD cues distinguish these states.
- Separate native flare/chaff handling replaces the old countermeasure rules. Aircraft carry 60 of
  each; the combined countermeasure control releases batches of three of each. Aircraft radar missiles
  respond to chaff, while heat-seeking missiles respond to flares.
- Search, spike and incoming-missile audio have clear priority; the radar shows spike bearings. Own
  lock audio is quieter and the jammer warning is easier to hear. Selected aircraft types appear on
  the HUD, and radar altitude-label clutter is capped.

**Effects, stability and performance work**
- New pooled sprite effects cover combat impacts, aircraft breakup and debris, touchdown dust,
  missile launches, muzzle wisps, damaged-aircraft fuel mist, scorch marks and bomb surface rings.
  Cosmetic parachutes can appear during eligible aircraft losses.
- Aircraft ground/water crash effects scale with aircraft size and have been enlarged. Effect pools
  and lifetimes are bounded; the cosmetic additions do not add rescue or crew gameplay.
- Fixed a native Dictionary move-assignment leak that caused substantial memory growth during long
  runs, and a replay crash involving recycled weapon slots.
- HUD/radar, menu/session and tanker-query work reduces unnecessary updates. A scripted showcase
  benchmark adds weapon/effect/aircraft coverage alongside the existing benchmark.
- These changes do not establish a locked-60-FPS guarantee, and the known broken AI remains unresolved.

**New in v0.7.0 — 19 October 2026 (changes since v0.6.0-pre-alpha):**

**Weapons and targeting**
- Heavy aircraft can equip SSM strike missiles: 20 km targeting range, Mach 4 maximum speed, 30 direct-hit
  damage, a gravity drop followed by powered clearance, loft and terminal attack. Ships can attempt physical
  SAM interceptions. Both main carriers now have 500 strength.
- A-10 and Su-25 gain GRKT guided rockets, with 16-round loadouts, 4.5 km range and 5 direct-hit damage.
- Eight dedicated Attacker aircraft gain two SOW glide bombs each. Their launch window depends on height,
  speed and angle, reaching up to 20 km in suitable conditions. SOW targets static ground installations;
  the HUD and radar show the launch envelope. Existing bomb shapes are used for these stores.
- AIM-120 range is now 25 km, with 65-degree/second turning. AGM-65 seekers can be diverted by flares.
- HUD, MFD and hangar weapon names use the shared native catalog, including SRAAM, SRAAM+, MRAAM and AGM;
  existing aircraft/loadout file codes remain compatible. SSM launches now appear in native replays.
- Target acquisition and cycling favour contacts ahead of the nose and nearby threats, with a bounded
  candidate list and weapon-appropriate air/ground filtering. Destroyed targets clear immediately.
- Air and ground contacts have different target brackets, distance and closure-speed readouts.
  Manual selection stays selected through manoeuvres; automatic selection can acquire a better nose-on contact.

**Flight controls, cameras and cockpit**
- New default controls: **E** cycles targets, hold **Tab** for padlock, **Shift** toggles afterburner and
  **Numpad 5** centres the view. Existing saved custom bindings are retained.
- Hold **V** (gamepad RB) for bomb/rocket ripple fire: 0.20 seconds between bombs, about 0.133 seconds
  between rockets. Guided rockets also support held-trigger salvos.
- **F8** follows the last released weapon with flight information, when additional cameras are permitted.
  Tracking validates the actual launch so a reused projectile slot cannot select an unrelated weapon.
- F-14 receives physical cockpit HUD glass and working MFD screens. Updated owner-painted F-16/F-5 models
  are included. Pilot geometry is hidden in F1 while canopy parts remain visible, and restored in external views.

**Air-to-air refueling**
- Both teams gain AI support tankers flying stable friendly-side racetracks at 15,000 ft and 350 kt.
  Tankers are marked separately, excluded from friendly weapon cycling and hidden from the player hangar.
- Matching heading and speed inside the refueling contact area transfers 10% of fuel capacity per second.
  The contact area is 28 m wide and 40 m long, behind and below the tanker.
- Green KAF/RLAAF tanker cues, a basket director and fuel readout guide the approach, with continuous
  fast/slow, high/low, left/right and forward/back corrections and clear contact/full messages.

**Match setup and Free Flight**
- Offline events use three pages: event setup, coalition/team selection, then the 3D hangar. Blue and Red
  national flag cards, larger text and corrected window scaling make team choice clearer.
- Event setup includes competitive F1/F2 or all-camera permissions. Team locking, spectator entry,
  loadouts and respawn selection remain integrated with the event.
- Free Flight enters the hangar directly, allows aircraft and starts from either coalition, and uses a
  neutral-ground sandbox without hostile AI/SAM fire. Start names are cleaned up and aircraft are grouped by class.
- Free Flight has its own dawn-to-night time selector.

**Combat AI and stability**
- Fighters hold a fresh close-pursuit opponent instead of repeatedly switching to another gun-threat cue.
  HIGH defensive jinks respond faster while retaining existing flight limits and fair sensor knowledge.
- Improved close-dogfight steering, missile pressure, terrain recovery, defensive target ownership and
  pursuit commitment. A threat behind an aircraft no longer automatically blocks its return to base;
  the nearest suitable base helps decide whether to run or fight.
- Air-target choice and return-to-base decisions have clearer ownership. Weapon release at control
  handovers, fuel checks and service-bound aircraft handling are repaired. AI rocket salvos finish while
  the predicted impact remains useful.
- Corrected the renamed F-14 in the Luavi mission and guarded aircraft commands after failed spawns.
  Failed mission loads stop cleanly, and replacing the player retires the previous live aircraft.

**Replays and performance**
- Events record through the bounded native replay recorder with a background file writer. Native playback
  supports seeking, pilot/camera switching, 0.25x–8x speed, kill feed and the scoreboard at the selected time.
  Older JSON replays retain a separate player; replay listing and scoreboard updates do less repeated work.
- AI worker threads are enabled by default through **AI Threads: Auto**, with Off/2/4/8 choices. The accepted
  threaded scheduler includes same-target allocation yielding and deterministic forward/reverse/thread checks.
- Quieter AI decisions run less often, missile solutions are briefly reused, and terrain corridor work,
  trail storage, distant aircraft articulation and stationary ground-object updates are reduced.
- Event kills are polled incrementally; native weapon/explosion history is retained only when recording needs it.
- HUD/radar drawing is split into smaller components with cached text/status layers, batched radar markers
  and staggered cockpit MFD redraws. Adaptive V-Sync is available. Performance still depends on hardware,
  settings and battle size; this release does not promise a locked 60 FPS.

**Luavi and effects**
- Expanded and restyled central-island terrain uses Luavi's original colours, broad water-depth contours,
  two tapered sand beaches, rural access roads, smallholding detail, a closed lake and two fishing jetties.
  The earlier bridge is removed; airfield access is simplified while service routes and starts are preserved.
- Central airport/helibase lights use a restrained native layout, thinned by about one third in the final pass.
- Civilian towns, streets, roadside buildings and harbour areas gain dusk/night street lamps, ground light
  pools and window glows. Military assets and airfields have exclusion zones; the civilian layer is cosmetic.
- Damaged ships smoke below half strength. Destroyed ships produce a fireball, list and sink over ten seconds,
  disappearing below the waterline before being hidden.
- Shot-down aircraft use pooled fire/smoke sprites and falling scrap, with the aircraft model hidden during
  its fall. Updated trail/debris rendering accompanies the effects.

This is still a Windows pre-alpha. Online play remains a placeholder. Dedicated AI tactics for the new
player strike weapons are unfinished; close-merge collisions and some target hesitation remain known AI limits.

**New in v0.6.0 — 13 October 2026:**
- Luavi: the central island is now a contested battlefield. It has four towns built from Luavi's own street
  layouts, a perimeter road, smooth beaches and a high road bridge to the eastern islet.
- New Red regional airport (2.4 km runway 18/36, rapid-exit taxiways, terminal and maintenance aprons,
  Mi-28 helipads, fuel area) and a Blue south helibase (400 m Harrier strip, hangar apron, four helipads,
  fuel area, security gate). Both have runway/taxiway areas ready for the AI, and an indestructible supply point.
- New helicopter and VTOL start positions at both fields. Helipad and VTOL spots accept only helicopters and
  aircraft with HELI or VTOL in their name; fixed-wing jets are never placed there.
- Protected three-bay fuel/service aprons and safer taxi routes at Luavi's existing airfields; forward
  runway exits and occupied-runway arrival fixes.
- Replay theater, spectator camera, live scoreboard and kill feed; near/far missile warnings with lock tone.
- Upgraded F-16 HUD and MFDs (compass, weapons, pitch ladder, softer symbology).
- Cockpit immersion: deeper high-G breathing, touchdown bump and tyre smoke on the actual touchdown,
  stall-buffet rumble, flap clunks, runway roll and exterior sonic booms.
- Sun-cast shadows for aircraft and buildings, a Time of Day setting (dawn to night presets or a full
  cycle), event time-of-day choice and new Colour Style graphics presets.
- Attacker AI and class flight-model tuning, faster AI terrain scans.

**New in v0.5.0 — 9 October 2026:**
- Pre-flight lobby for offline events and Free Flight: choose your team, view the roster, use local chat,
  enter the hangar or spectate your team. Team choice locks when you enter the hangar or spectate.
- Offline 8v8 / 16v16 setup: you replace one AI pilot on your chosen team. A 30-second countdown begins
  on first entering the hangar or spectating; aircraft can be placed before combat starts.
- Separate 3D hangar using Luavi scenery, parked aircraft and a slowly orbiting camera. The world keeps
  the same size for fighters and heavies; only the camera framing changes.
- Per-hardpoint weapon selection with symmetric loading, adjustable fuel, team-specific starts and saved
  loadout presets. Selecting a station or weapon smoothly brings the camera to that hardpoint.
- Aircraft selection grouped into Gunner, Multirole, Attacker, Stealth, Heavy and CAS. Defunct BVR-tagged
  aircraft and UCAVs are hidden from player selection.
- Throttle now takes 2.4 seconds to move between idle and full power; engine audio follows actual power.
- Updated F-16 cockpit model, physical glass HUD and working MFD placement on the tilted instrument panel.
- Unified combat AI with shared radar detections, threat assessment, revised ground-attack survival and recovery.
- Close-combat turns use available aircraft lift up to a 10.9 G command, manoeuvre flaps and speed management.
  Turning is tighter in scripted checks; overall combat effectiveness remains under playtesting.
- Added HIGH guns, short-range and BVR 1v1 launchers (`Fight_AI_High_*.bat`) for testing against the AI.
- Floating render origin for distant-flight precision, spectator camera updates and display/control improvements.
- GitHub downloads contain the playable runtime and assets; development/build folders and private research are omitted.

**New in v0.4.0:**
- **Home Screen Atmosphere:** Procedural wireframe terrain flyby, authentic 2D vector jet passes, dogfights, afterburner trails, intro merge with sonic boom shockwave, and tactical HUD heading tape inspired by the RvB website.
- **Dynamic Low-Poly Clouds:** Atmospheric cumulus cloud banks drifting across the sky between 3500–5400 ft with wind shear, distance fading, and active camera immersion fog.
- **Restrained Gradient Sky & Day/Night Atmosphere:** Realistic time-of-day sky transitions coordinated with lighting, shadows, and environment colors.
- **PS2-Style Incident Explosions & Water Splashes:** Classified explosion sprites and dynamic low-poly water-splash crowns for crashes and ordnance impacts.
- **Luavi Runway Extensions & AI Arrivals:** Extended six Luavi runways by 200 m with refined holding patterns, approach glide slopes, and landing rollouts for smooth AI operations.
- **Unique Aircraft Catalog:** Fixed duplicate aircraft template listings across menus and roster builder.
- **Free Flight** (main menu): just you on the map, no enemies (the map's SAM sites and ships hold fire). Pick
  any aircraft and start; **Esc** pauses and opens the menu.
- **Every menu in the RvB style:** a new Settings window with tabs, a loading screen, an Online page
  (placeholder), and all menus scale to any window size.
- **Shot-down jets** burn with a fireball over the airframe and leave one continuous plume of fire turning
  into thick black smoke; flat debris shards tumble off at the kill (the old "string of pearls" smoke and
  spark streaks are gone).
- **Ground Detail:** fine flecks on grass and fields give a sense of speed and height when flying low
  (Settings > Graphics > Ground Detail).
- **Water sparkle** now covers the sea around you with no hard edge or streaks at a distance.
- **All Camera Views** option (Settings > Display): F3-F8 cameras in normal play. Off by default, as RvB is
  flown with F1 / F2.
- Speed lines removed.

**v0.3.0 brought:** offline RvB events (event builder, up to 18 vs 18 AI with role-based tactics, spawn menu,
the RvB leave rule, debrief with CSV export), afterburner flames and the new look (sky, sea, colour grade,
cloud shadows, aircraft shadows, glare). v0.2.0 brought more FPS, wingtip lines, missile smoke trails and
the FPS readout.

---

## How to play: step-by-step guide (no computer skills needed)

### What you need
- A **Windows 10 or Windows 11** PC (64-bit; almost every PC from the last 10 years).
- At least **2 GB** of free disk space for extraction, the engine and imported assets; recordings need additional space.
- A Vulkan-capable graphics device. Start with **Low** graphics on integrated GPUs; performance depends on the PC.
  This package is for Windows; Mac and Linux are not supported yet.

### Step 1 - Download the game
1. Open the [v0.9.3 release](https://github.com/Cipher212/YS-RVB/releases/tag/v0.9.3-pre-alpha).
2. Under **Assets**, click **YS-RVB-0.9.3-pre-alpha.zip** ([direct link](https://github.com/Cipher212/YS-RVB/releases/download/v0.9.3-pre-alpha/YS-RVB-0.9.3-pre-alpha.zip)). Ignore the two **Source code**
   links GitHub adds to every release: they hold only this page's text, not the game.
3. Your browser saves `YS-RVB-0.9.3-pre-alpha.zip`, usually in **Downloads**.

### Step 2 - Unzip it (important: do not play from inside the ZIP)
1. Open your **Downloads** folder and find the game ZIP you just downloaded.
2. **Right-click** it and choose **Extract All...**, then click **Extract**.
   (On Windows 11 you may need **Show more options** first.)
3. Open the extracted folder, then open any folder inside it until you can see **Play.bat** and the **game** folder together.
   Move the whole game folder to a writable location such as your Desktop or Documents; do not move `Play.bat` by itself.

> If you double-click the ZIP instead of extracting it, Windows only *shows* the files inside and the
> game cannot start. Always use **Extract All** first.

### Step 3 - Start the game
1. Open the extracted folder. Inside you will see files such as `Play.bat`, `README.md` and folders
   like `game`.
2. Double-click **`Play`** (it may be shown as `Play.bat`, with a gear or window icon).
3. If Windows displays **"Windows protected your PC"**, verify you downloaded this project's release,
   then choose **More info > Run anyway** to continue. No installer or administrator access is normally needed.
4. The game opens on the **main menu**. Click **LOCAL**, choose **8 vs 8** or **16 vs 16**, set up your
   event (or keep the last one), then click **START EVENT**. Choose Blue or Red on the team page.
   Pick an aircraft, weapons, fuel and start position in the hangar, then select **FLY NOW**.
   **FREE FLIGHT** opens the hangar directly, with starts from both sides and no hostile threats.

In the hangar, drag to orbit, use the mouse wheel to zoom, and hold Shift while dragging to change
camera height. Double-click the preview to return to the overview. Select a hardpoint in the list
to inspect its weapon choices. Your team locks when you first enter the hangar or spectate.

To **quit**, close the game window (or press Alt+F4).

### Step 4 - Your first flight
- **Steer with the mouse:** the mouse works like a control stick. The centre of the screen is
  "stick centred"; move the mouse away from the centre to pitch and roll. Press **O** to re-centre.
- **Speed:** **W** / **S** for more / less throttle (**Q** / **A** also work), **Shift** for afterburner.
- **Shoot:** **Left mouse** = gun, **Right mouse** (or **Space**) = missile. **2** switches weapons,
  **X** or **4** releases flare/chaff countermeasures.
- **Target:** **E** cycles suitable targets; hold **Tab** to look at the selected target.
  Hold **V** to release a ripple of unguided bombs or rockets.
- **Views:** **F1** = cockpit (with the HUD), **F2** = outside view. Hold **Alt** and move the mouse for free look,
  or hold **U H K M J N** to look around. **Home** or **Numpad 5** recenters the view.
  RvB is flown with these two; for the other cameras (**F3-F8**, **[ ]** picks the aircraft in F6), turn on
  **Settings > Display > All Camera Views**.
- **Shot down?** Aircraft selection opens after 3 seconds; pick a jet and fly again.
- **Leave your jet:** press **Esc** twice (costs a death unless you have landed and stopped).
- **Settings** (controls, sensitivity, graphics): **SETTINGS** on the main menu or in the lobby/hangar.
  Events never pause.
- **End early:** **END EVENT** in the lobby (click twice to confirm).

Prefer a gamepad or joystick? Just plug it in before starting; it is detected when you move it.
Full key list: see [Controls](#controls-ysflight-defaults) below.

### If the game runs slowly
- The number in the **top-right corner** is your frame rate (FPS). 60 or more is smooth.
- Open **Settings** and in the **Graphics** section set **Graphics Preset** to **Low**. This lowers the
  3D resolution a little and switches the heavier effects off.
- Or keep **Medium** and untick single effects in the same section: **Aircraft Shadows**, **Cloud
  Shadows**, **Water Shine**, **Afterburner Heat Haze**, **Sun & Explosion Glare**.
- On laptops: plug in the charger and set Windows to **Best performance** (battery icon).
- The FPS readout can be hidden in **Settings > HUD > Show FPS / Latency**.

### Other ways to start
- **`Spectate_AI`**: the computer flies your jet while you watch. **F1-F8** switch cameras, drag with
  the mouse to look around, mouse wheel to zoom. **F6** follows other aircraft: **Tab** or **[ ]** picks
  the next one.
  - **F1** after picking an aircraft with **Tab** puts you in *its* cockpit (**Tab** / **[ ]** jump to the
    next aircraft's cockpit, **F2** goes back to your own jet, **F6** back to orbiting it).
  - **F9** is the free **ghost camera**: fly it like a plane with the mouse (or joystick / arrow keys,
    **Q** / **E** to yaw). Hold **Space** to move forward, **Backspace** to move back, **+** / **-** (or
    Page Up / Page Down) for faster / slower. **Settings > Display > Ghost Cam Smoothing** sets how gently
    it speeds up, slows down and turns (0 = instant).
- **`Benchmark`**: a 2-minute automatic performance test (silent, don't touch anything). At the end
  a window shows the results; please send us a screenshot of it.

### Updating to a new version
Download the new ZIP and extract it into a **new** folder (you can delete the old folder). Your control
settings are kept, because they are stored in Windows, not in the game folder.

### Uninstalling
Just delete the game folder. Nothing else was installed. (Your settings file is in
`%APPDATA%\Godot\app_userdata\YSFlight Godot Port`, which you can delete too.)

### Troubleshooting
| Problem | What to do |
|---|---|
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| Antivirus deletes or blocks `Play.bat` or `YS-RVB.exe` | `Play.bat` is a plain text script that starts `game\YS-RVB.exe` (right-click > Edit to read it). Allow them in your antivirus, or add the game folder as an exception. |
| Nothing happens / the game can't find files | Make sure you used **Extract All** (Step 2) and are not running it from inside the ZIP. Very long folder paths can also cause trouble: move the folder to e.g. `C:\Games\`. |
| No sound | Check that Windows sound isn't muted and the right output device is selected, then restart the game. |
| The mouse stick drifts | Press **O** to re-centre, or change the stick device / dead zone in **Settings > Stick Device / Mouse**. |
| Low FPS | See [If the game runs slowly](#if-the-game-runs-slowly). |
| The game crashed | Please report it (below) and include `crashlog\latest_run.txt` from the game folder. |

---

## Controls (YSFlight defaults)

| | |
|---|---|
| Stick | Mouse (default) or arrow keys; gamepad left stick; joystick |
| Throttle | W / S (also Q / A), Page Up = maximum + afterburner, Page Down = idle; mouse wheel |
| Afterburner | Shift |
| Rudder | Z / C |
| Fire weapon / gun | Space or right mouse / Ctrl or left mouse |
| Change weapon / flare + chaff | 2 or middle mouse / X or 4 |
| Next target / hold padlock | E / hold Tab |
| Ripple bombs / rockets | Hold V |
| Centre view | Numpad 5 or Home |
| Direct weapon select | 5 gun, 6 short-range, 7 medium-range, 8 air-to-ground, 0 bombs / rockets |
| HUD colour | 9 |
| Gear / flaps / brake / spoiler | G / F and R / B / D |
| Views | F1 cockpit, F2 outside (F3-F8 with Settings > Display > All Camera Views) |
| Track last weapon | F8 when additional cameras are permitted |
| Look around | Hold Alt + mouse, or U H K M J N |
| Autopilot menu | Backspace |
| Ghost camera | F9 when additional cameras are permitted |
| Radar range | 3 |
| Recentre mouse stick | O |
| Settings (controls, curves, graphics) | Esc |
| Flight setup / respawn | F10 |
| Debug text | F11 |
| Pause | P |

Offline events and Free Flight return to aircraft selection after a loss. The standalone classic
test/spectator modes retain automatic respawn. All keys can be changed in **SETTINGS**.

## Reporting problems

Tell us what you did and what happened, what PC you have (laptop/desktop, graphics), and attach the file
`crashlog\latest_run.txt` (created in the game folder, next to `Play.bat`). It helps us a lot.

## Credits

- **YSFlight** by **Soji Yamakawa (CaptainYS)** - http://www.ysflight.com, https://github.com/captainys
- **YSFlight Community Edition (YSCE)** by the **YSCE Development Committee** - https://github.com/YSCEDC/YSCE
  (simulation engine; BSD licence text included in `THIRD_PARTY_LICENSES.txt`)
- **YS WW3 / Luavi**: map and ground objects by **UltraViolet (Waspe414)**, ground objects by
  **CrazyPilot**, and the **2ch** ground-object pack by the 2ch YSFlight creators. Used with permission;
  their original credit and permission notes are kept next to the files in `godot_project/user/`.
- **Godot Engine** and **godot-cpp** (MIT licence) - https://godotengine.org
- Stock YSFlight sound effects from YSFlight / YSCE.

Full licence texts: `THIRD_PARTY_LICENSES.txt`.

## About this download

The download is the game only: unzip it and double-click `Play.bat`. Nothing else to install.
