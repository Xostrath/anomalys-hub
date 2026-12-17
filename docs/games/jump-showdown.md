# Jump Showdown — findings and handoff

**One continuous note per game, across all chats and sessions.** Keep this game's findings, successes, failures, experiments and handoffs together in this file. Add dated entries here and update the current handoff; never create a separate session/chat note or reset the history when another chat takes over.

Last reviewed: 2026-12-16. Scope/completeness: started; only a remote fingerprint has been inspected.

## Read first

- Universe `6275120808`; observed place `18519254033`. Lobby/match place split: unknown / not yet checked.
- Profile: `JumpShowdown`, selected by universe ID (no remote-path check yet).
- Current objective: map animations, then decide on features with the user. No automation exists.
- Evidence available: one remote fingerprint capture (local, `remote_fingerprint_6275120808.txt`). Raw captures stay local.

## Feature status

| Feature | Status | Behavior/source | Validation | Open question |
| --- | --- | --- | --- | --- |
| Profile identity | Implemented / untested live | `game.GameId == 6275120808` → `JumpShowdown`; sidebar `JUMP SHOWDOWN`, header `JUMP SHOWDOWN // ACTIVE`; gets a Recorders tab | Compile | Does the universe cover every match place? |
| Animation Catalog (JS-001) | Implemented / untested live | Recorders → **Jump Showdown Animation Catalog** → Scan Animations | Compile; mock 12/12 | How many attack animations are client-visible as `Animation` objects? |

## Sources and capture workflow

**Animation Catalog v1 (JS-001)** is one read-only scan. It walks `ReplicatedStorage`, `ReplicatedFirst`, `Workspace`, `Players`, `StarterPlayer`, `StarterPack`, `StarterGui`, `Lighting`, `SoundService` and `Teams`, plus nil-parented instances when the executor provides `getnilinstances`. It records:

- every `Animation` object (`ANIM`, or `NIL_ANIM` for nil-parented), with its full path and the ID parsed from `rbxassetid://N` or `?id=N`;
- `StringValue`s holding an `rbxassetid://` value (`STRINGVALUE`);
- string attributes with "anim" in the key holding an `rbxassetid://` value (`ATTRIBUTE`).

Output is grouped by ID with every place it appears, sorted by path, plus a list of Animation objects without an ID. Files: `AnomalyHub/universal/jumpshowdown_anim_catalog_latest.txt` and a `jumpshowdown_anim_catalog_<unix>.txt` copy; also queued to Private GitHub Log Sync when configured.

Limits: it does not see IDs that exist only inside ModuleScript tables or are built from strings at runtime (it requires nothing), and it does not show which animation belongs to which move when names are generic. Characters in Workspace add other players' default Roblox animations. A live log of animations as they play (option 2) is not built.

## Findings

### JS-002 — remote fingerprint overview

- Date / context: 2026-12-16, place `18519254033`, profile Universal at capture time.
- Evidence: Observed in the local fingerprint capture (2,047 entries; read-only, no remotes fired).
- Observation: each player has a `Players.<name>.Remotes` folder of about 105 remotes (Combat `AttackInput`/`CancelClientDash`/`SkipAttack`/`Velocity`/`SetCurrentCharacter`, Duel party/queue, Items incl. `Death Note` and `Meeseeks Box`, Emote, Cosmetics, Quest `Claim`/`Complete` RemoteFunctions, Title, per-character folders such as `Hornet`, `BeamClash`, `MoriClash`). `ReplicatedStorage.Remotes.Combat` holds about 50 more (`CreateAttack`, `RemoveAttack`, `EvasiveOutput`, `FrontDashOutput`, `WallComboOutput`, `Ragdoll`, `Pushback`, hotbar cooldown UI events, `FakeCamera`/`FakeMouse`). `PlayerRemotes.Combat` mirrors the per-player combat names. Other folders: `Remotes.Replication` (~143), `BuildTools.Remotes` (~140), `Remotes.Ranked`, `Remotes.Queue`, `Remotes.Clans`, `Domains.Remotes`, `Havoc.Remotes`.
- Interpretation: a character-switching arena fighter with duels/ranked queues. Hypothesis only; names do not establish arguments, direction or server checks.
- Next check: Animation Catalog scan (JS-001), then a combat recorder if the user wants combat features.

## Experiments: successes, failures, and inconclusive results

| Date / ID | Context / version | Action and expected behavior | Observed result | Verdict / evidence | Follow-up |
| --- | --- | --- | --- | --- | --- |
| 2026-12-16 / JS-T001 | Animation Catalog v1 | Press Scan Animations in a match; expect a grouped ID list with paths | Not run yet | Implemented / untested live | Review `jumpshowdown_anim_catalog_latest.txt` |

## References from other games

- Recorder card layout, file saving and `controller.UploadLog` reuse the Sparkling recorders (`docs/games/sparkling.md`, SP-137). Sparkling's parry diagnostics log `ANIM_START` / `CATALOG_SCAN` from its own known IDs; none of its IDs or timings apply here.

## Handoff

1. 2026-12-16: added the `JumpShowdown` profile and Animation Catalog v1. Compile-checked both builds; mock 12/12. Not run in game.
2. Unknown: whether attack animations are client-visible objects or only IDs inside modules.
3. Next: user runs Scan Animations in a match; review the catalog. If IDs are missing, consider a live animation log (Animator `AnimationPlayed`) instead.
4. No active recording ownership.

## Change history

- 2026-12-16 — profile identity + Animation Catalog v1 (JS-001), compile + mock only.
