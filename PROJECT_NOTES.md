# Beyond Verse project notes

## Branding (2026-12-18)

The hub is now called **Beyond Verse** (formerly Anomaly's Hub). The rename covers what players see: the sidebar title and `BV` mark, the window title (`HUB_DISPLAY_NAME`), Unload/Reload buttons, webhook names, console prefixes (`[Beyond Verse]`) and report headers.

These internal names keep the old spelling on purpose, because renaming them would break existing installs:

- File paths under `AnomalyHub/` (saved settings, prefs and captures would be orphaned).
- `env.__Anomaly*` globals (some hooks persist across a reload; a new key would install a second hook beside the old one).
- Instance names such as the `AnomalyUniversal` ScreenGui, ESP billboards and the `AnomalyKillCounted`/`AnomalyChestCounted` attributes (reload cleanup and dedupe look them up by name).
- The repository name, `loader.lua` URLs, `AnomalysHub.lua` and the private `AnomalyPrivate.lua` (existing loaders fetch or read these exact names).

Renaming any of these needs a migration step first (copy the old folder, keep reading the old key once).

**Documentation structure (corrected 2026-11-20): one continuous note per game, shared across all sessions and chats.** Use the game notes linked below for all game-specific findings and handoffs. Do not create session-specific notes. This file holds shared conventions and earlier project history.

Read the [per-game handoff index](docs/games/README.md) and the target game’s note first. [Sparkling](docs/games/sparkling.md) now holds its current findings, experiment history, diagnostics format, failures, unknowns, and next steps. [Beyond Nen](docs/games/beyond-nen.md) and [Hunter X Enter](docs/games/hunter-x-enter.md) have initial reference inventories. The sections below retain shared conventions and earlier development evidence; use the per-game note for the latest game status.

## Interface conventions

All adapters use the shared UniversalHub controller and UI helpers. Hunter X Enter is the visual reference: dark panels, purple accents, compact sidebar, consistent type and spacing, and responsive two-column panels on Auto, Settings, and Recorders.

| Section | Purpose |
| --- | --- |
| Dashboard | Profile identity and session summary |
| General | Shared utilities such as spectate and noclip |
| Auto | Implemented game-specific automation |
| Player & NPC ESP | Available overlay controls |
| Servers | Server navigation |
| Chat Logs | Every profile (2026-11-19, ported from GohanHub): chat messages this client receives, newest 100, channel tag (Team/Whisper), capture on/off, show/hide Roblox chat, clear; built in `src/UniversalHub.lua`. Sends nothing |
| Recorders | Activity recordings and their Start / Stop + Save / Copy controls |
| Settings | Fingerprint discovery, preferences, reload and unload |

Do not add empty feature tabs or imply that one game's features exist in another. Sparkling's combat recorder belongs in Recorders, even though its initial version was placed in General.

### UI mounting

Create the hub in the executor's isolated `gethui()` root when available, with CoreGui as the next option. PlayerGui is a warned fallback. Sparkling displayed pixel fonts and decorative borders when the hub was in PlayerGui; the user confirmed that isolating it restored the intended appearance. Retain this fix in future builds.

## Existing discovery workflow

Use **Settings → Game Adapter Discovery → Capture Fingerprint** first. The controller exposes `CaptureRemoteFingerprint()` for the same operation. It records place ID, universe ID, profile, and client-visible RemoteEvent, RemoteFunction, and UnreliableRemoteEvent paths/classes. It does not invoke remotes or extract module source.

The output is `AnomalyHub/universal/remote_fingerprint_<universeId>.txt` inside the executor workspace. It is also copied to the clipboard when available. Inspect existing captures before asking for another or creating a standalone scanner. These captures are local evidence and must not be committed here.

## Game profiles

| Profile | Universe | Observed places | Status |
| --- | --- | --- | --- |
| HunterXEnter | `9857379797` | `76571518635501` | Existing game adapter; identity also checks known remote paths |
| BeyondNen | `2174306620` | `78073853031462` | Existing adapter using its remote fingerprint |
| Sparkling | `10771972206` | Tutorial: `101713836627444`; user-supplied entry link: `120525873606470` | Explicit universe-based identity; passive combat recorder |
| JumpShowdown | `6275120808` | `18519254033` | Universe-based identity (2026-12-16); Recorders → Animation Catalog only. See [Jump Showdown](docs/games/jump-showdown.md) |
| Universal | Unrecognized games | Any | Shared utilities and discovery fallback |

The build also includes the legacy Gohan profile. Inspect its existing routing before changing detection precedence.

### Sparkling evidence and scope

Tutorial capture: 95 entries in place `101713836627444`. Main-world capture: 126 entries in place `110405289082842`, with profile Sparkling. Both contain Roblox infrastructure and duplicated client objects; counts are not unique mechanics. The main-world capture retains the watched combat paths and adds training/dance-related paths. Universe identity covers places within the same experience; it does not imply matching remote coverage in each place.

Observed combat-related paths under `ReplicatedStorage.Requests` include `Action`, `AIWallSlam`, `WallSlam`, `Dashed`, `StopDash`, `Cooldown`, `CooldownNT`, `Effects`, `Flight`, `Beserk`, and `Oozaru`. These are the combat recorder's watched paths. Names alone do not establish arguments, behavior, permissions, or vulnerabilities.

**Recorders → Sparkling Combat Recorder** captures normal inputs (excluding text entry), outgoing calls/returns where executor hooks work, incoming events, relevant attributes and values, motion, health, animations, and up to six nearby actors within 100 studs. It sends no gameplay inputs or remote requests itself.

- Latest: `AnomalyHub/universal/sparkling_combat_capture.txt`
- History: `AnomalyHub/universal/sparkling_combat_<timestamp>_<nonce>.txt`
- Limits: 120 seconds, 16,000 lines / 4 MB; saves every five seconds.
- Stops on death, character changes, teleport, unload, or manual Stop + Save.
- Reports outgoing hook coverage. Direct/namecall paths may duplicate an observation; do not sum them as distinct requests without examining their timing and nesting.
- Compiled successfully; two live tutorial captures have been reviewed (see findings below). Further combat semantics remain unconfirmed.

## Source and publishing

This GitHub repository is the **public artifact repository**, not the complete editable source tree. `AnomalysHub.lua` is generated; `loader.lua` loads the public build.

The established local source tree is the `gohanhub-current` directory in the Codex workspace. The older `D:\gohanhub-rewrite` referenced by its legacy README predates the Hunter X Enter modules; do not assume it is current. Compare source, installed private build, publishing checkout, and latest remote before editing.

Relevant source files:

- `src/UniversalHub.lua`: shared UI, settings, capture fingerprint, controller, cleanup.
- `src/HunterXEnterFingerprint.lua`: Hunter identity checks.
- `src/SparklingCombatRecorder.lua`: Sparkling's recorder.
- `tools/build_public.ps1`: profile routing, module assembly, public/private separation.

Build with `tools/build_public.ps1 -Url https://raw.githubusercontent.com/Xostrath/anomalys-hub/main/AnomalysHub.lua -SkipPublishCopy`. Inspect the script before running: omitting `-SkipPublishCopy` can update the publishing checkout; `-SyncPrivate` installs the private output into Volt.

Public output: `dist/AnomalysHub.lua`. Private output: `dist/private/AnomalyPrivate.lua`. **Never upload the private output**, `secrets.local.lua`, raw diagnostic evidence, or the entire working directory.

Use an isolated publishing checkout when another checkout contains unrelated edits. Transplant only the intended change onto current `main`; never replace it with a stale full build or force-push. Update source/build integration so future rebuilds retain the change. Verify the pushed commit and report compilation separately from live testing.

## Sparkling tutorial recordings reviewed (2026-11-17)

Two local captures were reviewed: a 120-second session ending at the time limit, and a 78.55-second session stopped manually. They contain 46 and 23 outgoing Action observations respectively, all through the namecall path, each with its matching return. No direct-hook duplicate OUT observations appeared in these two captures. FireServer returns are not server acknowledgments.

Observed input-to-Action mappings:

| Input/context | Observed Action arguments |
| --- | --- |
| Left click | MouseButton1; some calls also contain a boolean and vector-like third argument |
| Right click | MouseButton2; observed variants include a missing second argument or Up, plus a vector-like third argument |
| G | Grab |
| A during grab sequence | Grab, Throw |
| D during grab sequence | Grab, Slam |
| F down / release | Defend, true / false |
| M | Meditate |
| Left Shift | Descend |

Do not assign an exact meaning to the attack boolean or vector from serialization alone. In the second capture, MouseButton1 calls changed shape after the One-key input; that is correlation, not proof of the cause.

Incoming CooldownNT payloads advertised Heavy=2 seconds and Grab=5 seconds. Defense-related payloads included Counter durations of 5, 4, and 0.5 seconds, Block=5, and ZVanish=3. These are observed client notifications, not independently verified server enforcement timings.

The first capture included incoming Effects messages labelled Perfect Counter! (about 50.714 seconds) and Counter Parry! (about 65.849 seconds). PBlock, KiSlap, and CounterCooldown changes provide additional defense signals. These observations do not yet establish a reliable timing window for automatic defense.

The recorder also observed health changes, animation starts/stops, Ki, Fatigue, PowerLevel, CombatTimer, and grab-related state. GUI discovery reached its 600-object bound in both sessions; actor discovery reached 1,000 objects, and one session reached the character-stat scan bound. No callback/capture errors or report-size limit were reported. Prioritize Workspace.Live and relevant HUD branches before treating missing actor or UI observations as absence. Raw captures and player identifiers remain local.

## Sparkling player ESP sources

`src/SparklingESP.lua` resolves each player independently from their current Character. The Power Level label reads only a finite, nonnegative direct Character.PowerLevel NumberValue/IntValue, observed in tutorial captures. It is not yet verified as base, effective, or suppressed battle power. Race accepts only explicit Race string attributes or direct Race StringValues on the Player/current Character; missing, numeric, or conflicting values show Unavailable. It does not infer race from appearance, search preview rigs/save slots, or substitute the local player's data for others.

Race and Power Level have separate persisted ESP toggles. Recorders → Sparkling ESP Data → Capture ESP Data saves bounded field/source observations for current players to `AnomalyHub/universal/sparkling_esp_data_latest.txt`. No requests are sent. Source/build variants compile; live race availability and power semantics still require this capture.

## Sparkling Ki, outline, and experimental defense

Player ESP now has a Ki level toggle reading only direct Character.Ki numeric values (observed in both tutorial and main-world captures). It shows the raw replicated value, not an invented percentage or maximum. The user clarified that Self outline means the same ESP as other players. The toggle is now labelled Self ESP (saved key SelfOutline retained). It includes the local player in the shared ESP renderer: identical body box, enabled identity/Ki/power labels, and health/resource displays where data exists. It is independent of the other-player ESP master toggle, honors the same field toggles, refreshes after respawn, and cleans up on disable/death/unload. The separate Highlight implementation was removed. PowerLevel remains a replicated value whose base/effective/suppression meaning is unverified; the dedicated ESP data capture is still needed.

A third combat capture from main-world place 110405289082842 reached the 16,000-line limit at about 118.45 seconds. Self-targeted Counter Parry messages appeared near 28.747, 31.680, and 72.046 seconds. The first and third followed opponent animation 84394230178792 (combo 2) by about .20/.23 seconds; the second followed 95937874840716 (combo 3) by about .10 seconds. Other counter messages in this crowded capture refer to other actors and must not be counted as the local player's results. These are client timing correlations, not measured server parry windows.

Auto → Auto Parry is an off-by-default experiment scoped to these two animation IDs. It sends a brief F input, never remote calls, only when an attacker is within 8 studs, both characters face the encounter, and line of sight is clear. It honors observed incoming Counter cooldown durations, avoids overlapping manual F input, releases its held key, and stops on character loss/death, teleport, loss of window focus, unload, or starting a manual combat recording. It does not cover all fighting styles, heavy attacks, or projectiles. Its log is `AnomalyHub/universal/sparkling_auto_parry_latest.txt`; post-attempt self counter messages are counted as correlations, not guaranteed causation. Initial source and public/private builds compiled. The first v1 live log has since been reviewed; see the Sparkling game note for the inconclusive result and diagnostics v2 follow-up.

### Ki bar correction

The user wants Ki as a bar beside health, not an identity-text line. Sparkling now uses the shared blue energy bar adjacent to the red health bar, controlled by Ki bar and also shown for Self ESP. The numeric KI identity line was removed. Fill requires finite Character.Ki and a positive explicit Character.MaxKi (numeric value or attribute); conflicting maxima are unavailable. If Ki is known but its maximum is not, show an unfilled track marked ? rather than a fabricated percentage. No maximum Ki source is present in the reviewed combat captures; Capture ESP Data is still required to establish the live source/semantics.

Power Level labels use rounded whole numbers with comma thousands separators (for example, 12,345), with no decimal suffix. The underlying value is unchanged.


## Sparkling diagnostics v2 and per-game handoff

Auto Parry now starts a bounded diagnostic session automatically; Recorders → Sparkling Parry Diagnostics provides Save Log and Copy Log. The report explains cue decisions, geometry, timing, F down/up, shared outgoing Action observations when hooks are available, cooldowns, health/state and ambiguous self-counter attribution. Latest and unique history files save every five seconds and on stop. At 12,000 event lines / 3 MB, event detail freezes while totals/final status continue. Manual combat recording and automatic observation use exclusive ownership of the existing hooks. Mapped attack timings are unchanged. Source/public/private compilation and 47 mocked Luau assertions passed; the new version remains untested live. See the [Sparkling note](docs/games/sparkling.md) for report fields and the next test.

Every game note must retain discoveries, successes, failures, evidence limits and a next-chat handoff. Consult other games’ notes and referenced code before implementing a similar feature. The Beyond Nen note is still an initial inventory that marks missing history instead of inventing it. The Hunter X Enter note is a full ledger as of 2026-11-17.

## Sparkling Combat tab (2026-11-17)

Sparkling now has a **Combat** tab and no Auto tab. Auto Parry moved there (the earlier "Auto → Auto Parry" text above is superseded) in Hunter X Enter section style:

- an "Auto Parry" section with an Enable row, a 4–50 stud range slider (default 8) and a PVE row, each with a keybind;
- a "Don't Parry If" section with Knocked / Off Screen / Typing.

Attacks from other players are never auto-parried; that is the project's standing scope line (see the Hunter X Enter note). Options persist in `AnomalyHub/universal/sparkling_combat_settings.json`; the feature itself still starts off. Details and the live-test plan are in SP-T008 of the [Sparkling note](docs/games/sparkling.md).

## Public/private split (2026-11-17)

Hunter X Enter Auto Eat is now public. These remain private-only:

- Beyond Nen parry recorder and auto parry
- Hunter Hunger Run Test
- Nen Code Capture

The Hunter X Enter anti-macro answerer (`HunterXEnterAutoCheck.lua`) is in both builds but is stripped from every public commit; see the commit workflow in the Hunter X Enter note.


### Sparkling record-only mode (2026-11-17)

The user temporarily requested recording instead of automatic parrying. Combat → Auto Parry // RECORD ONLY → Record Attacks now observes attacks and hypothetical WOULD_PARRY decisions without generating input. Diagnostics v3 explicitly separates proposals from observed manual/game actions and never credits counters to the recorder. Existing Recorders Save/Copy and output paths remain. See [Sparkling SP-T012](docs/games/sparkling.md) for validation and current handoff; do not restore active input without a new user request.


### Sparkling active timing test (2026-11-17)

The user explicitly superseded record-only mode and requested active auto parry with continuous diagnostics and opponent-parry handling. Combat page v6 / diagnostics v4 starts OFF on reload, uses the shared five-combo trial catalog, timing-offset/hold controls, bounded cooldown rechecks, and a narrow Z-vanish-dummy LOS exclusion. Opponent counter attribution remains heuristic and requires recent local attack, geometry and a paired short local cooldown. See [SP-T017 in the Sparkling handoff](docs/games/sparkling.md) for trial values, validation and next steps. Preserve concurrent chats’ updates when publishing or installing.


### Sparkling correlation and LOS diagnostics (2026-11-17)

Combat page v7 / diagnostics v5 retains recent F pulses for asynchronous request correlation, flags early releases/intervening inputs, and logs bounded LOS object properties. LOS reraycasts past the exact current local head-effect BasePart under Workspace.Visuals. Timings are unchanged; v5 is compile/mock validated and awaits live testing. See [Sparkling SP-T021](docs/games/sparkling.md) for fields, evidence limits and the next check.


### Sparkling Visuals tab (2026-11-17)

Sparkling has a **Visuals** tab (`src/SparklingVisuals.lua`; page created in `src/UniversalHub.lua`, after Combat in the sidebar). A player dropdown at the top defaults to you. Profile rows cover CEXP, battle power, stats, personality, race and race variant, form mastery, limit break progress, karma, latent power, emotion and relationships.

Only fields with a confirmed source are read (battle power, race). The rest show "Not found yet" until **Recorders → Sparkling Profile Scan** locates them. ESP/Visuals experiment IDs use the separate **SP-V###** series; see the [Sparkling note](docs/games/sparkling.md).

### Sparkling later-hit trial (2026-11-17)

At the user's request, Combat page v8 / diagnostics v5 disables first-hit parry and keeps hits 2-5 active with unchanged seeds. First-hit animation remains recorded with first_hit_disabled skips. Reload to use the HITS 2-5 TEST section. See [SP-T023](docs/games/sparkling.md) for validation, latest recording and next-test interpretation.


### Sparkling isolated-hit selector (2026-11-17)

Combat page v9 / diagnostics v5 selects hit 3 or hit 4 only. Switching stops/saves the prior session and releases F; it never starts the next run automatically. Selection persists, active state does not. Other hits remain recorded with explicit skip reasons, and all timing seeds remain unchanged. See [SP-T025](docs/games/sparkling.md) for validation and the separate-run workflow.


### Sparkling Auto tab (2026-11-17)

Sparkling has an **Auto** tab again, holding an Auto Training section with Auto Meditation (`src/SparklingAutoMeditation.lua`, which plays the Mind Training key prompts). Auto Parry stays on Combat. Visuals exposes `controller.SparklingProfile` / `SparklingRefreshProfile` for other modules. Autos use the **SP-A###** experiment series in the [Sparkling note](docs/games/sparkling.md).


### Sparkling hit-selector visibility (2026-11-17)

Combat page v10 places separate Hit 3 / Hit 4 buttons above Enable Auto Parry, visibly marking the selected choice. This replaces the lower toggle the user could not find. Timing settings and stop/save-on-change behavior remain. See [SP-T028](docs/games/sparkling.md).


### Sparkling all-hit restoration (2026-11-17)

At the user's request, Combat page v11 restores all five known combo hits, including hit 1, and removes the temporary single-hit selector. Legacy TestHit settings no longer restrict coverage. Diagnostics remain automatic while enabled; timing seeds and preferences are unchanged. See [SP-T030](docs/games/sparkling.md).


### Sparkling event-state diagnostics v6 (2026-11-17)

Combat page v13 restores baseline hit-3 timing after the +30 ms comparison showed no improvement. Automatic diagnostics now add STATE_CONTEXT/STATE_POINT snapshots after input and on damage, capped at 64 relevant client-visible fields per snapshot. Existing half-second deltas, report bounds and Recorders controls remain. Missing state is unknown; snapshots do not establish server acceptance. See [SP-T034](docs/games/sparkling.md).


### Hunter active block trial and recorder ownership (2026-11-17)

Private Hunter Combat now includes Auto Perfect Block v1 for two recorded attack cues. It logs focused input/state/outcome events automatically; Save/Copy controls remain in Recorders. Manual recording and active blocking stop each other; the recorder exposes IsHunterRecording. Build assembly includes HunterXEnterAutoBlock.lua privately and strips it and the Hunter Combat page publicly. See [HXE-013](docs/games/hunter-x-enter.md).


### Sparkling PvP range-entry diagnostics v7 (2026-11-19)

Combat page v14 adds a bounded approach recheck for fresh mapped player swings just outside the configured radius. Actual input still requires that radius and every normal gate; NPC behavior and timing seeds remain. RANGE_WAIT/CHECK/ENTERED records admission, subsequent client geometry and entry, separately from input and outcomes. 231 mocked assertions pass; live PvP benefit is unverified. See [SP-T036](docs/games/sparkling.md).


### Sparkling shared NPC/player parry policy (2026-11-19)

The user explicitly requested applying Claude’s NPC auto-parry behavior to players. This supersedes historical NPC-only scope statements for Sparkling. Combat v16 uses hits 1/2/5 for both target types, skips hits 3/4, and sets hit 5 to seed 0 with the user offset retained. PvP remains controlled by its toggle; NPC behavior, the Shadow farm and automatic logging remain intact. Config/START/accepted cues identify the shared policy. See [SP-034](docs/games/sparkling.md); NPC results do not establish PvP success.


### Sparkling other-player Visuals and Profile Scan v2 (2026-11-19)

Visuals v5 shows selected-character live resources and condition fields when present, keeps temporary stats separate from allocated stats, and collapses unavailable other-player profile rows. The existing Run Profile Scan now includes other-player values/attributes without the old keyword filter, retaining object limits and an explicit 6,000-line truncation marker. Captures stay local; no requests are sent. See [SP-046](docs/games/sparkling.md) for verified sources, missing data and validation.

## Sparkling shared-observer namecall constraint (SP-080)

The shared outgoing observer runs before the original __namecall forwards. Observer callbacks must avoid Roblox Instance method calls (including HttpService:JSONEncode, GetFullName and IsA), because they can replace the active method and break the original remote call. Queue bounded plain-Lua snapshots and perform serialization/Instance inspection outside the hook. NPC trace v1 violated this and disrupted requests; v2 fixes the standalone observer without modifying the hub. Regression checks must model namecall dispatch state, not just callback ownership/cleanup. Raw v1 NPC captures are invalid for reward validation; see SP-080 in the Sparkling note.

## Built-in Sparkling Power Level recorder (2026-11-20)

Sparkling's POWER LEVEL TRACE is built into Recorders via src/SparklingPowerTrace.lua and tools/build_public.ps1, in both variants. It mounts idle near the top of the tab; reload the hub after installing the update. Users no longer need to execute a separate recorder script. Shared UI helpers and a Sparkling profile guard keep presentation and routing consistent. See [Sparkling SP-085](docs/games/sparkling.md) for the packaging correction, validation and capture workflow; keep all game-specific evidence in that continuous game note.

## Sparkling PL tracking panel (2026-11-20)

src/SparklingPowerTracker.lua is assembled into both variants and feeds Dashboard SESSION STATS (its own LIVE SESSION card from SP-090 was removed at the user's request in SP-096), using the Beyond Nen/Gohan session-tile layout. It exposes own profile/live readings, signed session net, rate, time and reading age. This is measurement support; the active Sparkling objective is assessing whether a PL self-grant route exists. See [Sparkling SP-089/SP-090](docs/games/sparkling.md) for metric semantics, the placement correction, evidence limits and validation; game-specific findings remain in that game's continuous note.
src/SparklingSpectateRecorder.lua is assembled into both variants after damage numbers and adds SPARKLING SPECTATE RECORDER to Recorders (SP-100): local capture of the PlayerList tree/tip, player name fields, clicks, camera state and Spectate v6 lines, to fix Spectate and map list rows to players; no requests.
src/SparklingSpectate.lua is assembled into both variants after the spectate recorder (SP-103): left/right click a name in the game's PlayerList (PlayerGui.PlayerList.Panel.List.Row, text = the player's @CharacterName; the "@account" tip breaks ties) to spectate them through Spectate v6; click again or your own name to stop.
src/SparklingOutfitESP.lua follows it (SP-103): an "Outfit ESP" section on ESP labels Workspace.Clothing.<Outfit>.ClickPart stands, grouping a shop's stands into one label when far away; settings in local sparkling_outfit_esp.json; read-only.
src/SparklingSleepRecorder.lua follows it (SP-110): a Sleep Recorder card on Recorders (sleeping with N or resting in a bed: fatigue/injuries/lock state, character attributes, animations, input, remotes, sleep-looking text); read-only. It exposes controller.SparklingSleepRecorder {Start, Mark, Stop, Active}, which Auto Shadow uses to record every rest.
src/SparklingDamageNumbers.lua is assembled into both variants after the session stats and adds a Damage Numbers section to the ESP page (SP-097): floating numbers over targets you hit (your HitOut + target Blunt + health drop within 60 ms), optional damage taken; local BillboardGuis only, no requests.
src/SparklingSession.lua is assembled into both variants after the CEXP tracker and mounts SESSION STATS at the top of Dashboard (SP-094): session time, profile PL and gain, PL/hour, last Varrik CEXP with gain, Zeni earned, event wins gained, server hops and deaths. It persists per account in sparkling_session_<UserId>.json (15 min away or another character starts over) and reads the Power Tracker meter, Visuals' per-account CEXP reading (controller.SparklingCexp) and replicated values; no game requests.
Private GitHub Log Sync (SP-123, currently in public `AnomalysHub.lua` ahead of `src/` sync): mounts at the top of Recorders (`controller.UploadLog`), stores the user's private repo and fine-grained PAT strictly in local `AnomalyHub/universal/github_logs_config.json`, verifies `private == true` via the GitHub API before uploading (refusing public repos), and uploads recorder/auto logs under `logs/<profile>/<latest|history>/`.
