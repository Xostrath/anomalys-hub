# Jump Showdown — findings and handoff

**One continuous note per game, across all chats and sessions.** Keep this game's findings, successes, failures, experiments and handoffs together in this file. Add dated entries here and update the current handoff; never create a separate session/chat note or reset the history when another chat takes over.

Last reviewed: 2026-12-18. Scope/completeness: remote fingerprint and one live animation catalog inspected; no client scripts read yet.

## Read first

- Universe `6275120808`; observed place `18519254033`. Lobby/match place split: unknown / not yet checked.
- Profile: `JumpShowdown`, selected by universe ID (no remote-path check yet).
- Current objective: map animations, then decide on features with the user. No automation exists.
- Evidence available: one remote fingerprint capture (local, `remote_fingerprint_6275120808.txt`) and one live animation catalog (local, `jumpshowdown_anim_catalog_latest.txt`, 2026-12-16 22:25). Raw captures stay local.

## Feature status

| Feature | Status | Behavior/source | Validation | Open question |
| --- | --- | --- | --- | --- |
| Profile identity | Implemented / untested live | `game.GameId == 6275120808` → `JumpShowdown`; sidebar `JUMP SHOWDOWN`, header `JUMP SHOWDOWN // ACTIVE`; gets a Recorders tab | Compile | Does the universe cover every match place? |
| Animation Catalog (JS-001) | Verified live success (2026-12-16) | Recorders → **Jump Showdown Animation Catalog** → Scan Animations | Compile; mock 12/12; one live scan, see JS-003 | Which move each generic name belongs to (needs client code or a live play log) |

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

### JS-003 — live animation catalog

- Date / context: 2026-12-16 22:25, place `18519254033`, profile `JumpShowdown`, Animation Catalog v1.
- Evidence: Observed in the local catalog (`jumpshowdown_anim_catalog_latest.txt`): `unique_ids=2269 appearances=2582 objects_visited=276900 nil_animations=29`.
- Observation: almost everything lives in `ReplicatedStorage.Animations`, organized by purpose, then character.

| Folder | Entries | Contents |
| --- | --- | --- |
| `Animations.Attacks` | 1,648 | One subfolder per character (about 40, e.g. Gojo, Reigen, Edward, Chara, Edgerunner, Kratos, Mori, Guts, Accelerator, Hornet, Leon) plus `Global` (562: shared `M1`, `Block`, `Dash`, `Ultimate` sets per character), `Universal` (stand-style moves: Killer Queen, King Crimson, Echoes, Go Beyond, The Hand, Web Swing), `Items`, `Mobs`, `Powers` |
| `Animations.Emotes` | 417 | Emotes, incl. `Default Dance` |
| `Animations.Movement` | 141 | Base movement set plus per-character overrides (Edward, David, Gebura Red Mist, Guts…) and an older `DefaultOld` set |
| `Modules.Player` | 106 | IDs referenced from the player replication module (`Modules.Player.Replication`) |
| `Animations.Global` | 83 | Shared reactions: `HitReactions` (Front/Back/Left/Right), `Stagger`, `GetUp`, `Parried`, `Push`, `Bounce`, `Skid`, `GrabVictims.*` (victim poses for grabs) |
| `Animations.ClientActions` / `Items` / `CharacterSpawnAnimations` / `WorldEvents` / `MVPs` / `Parries` | 48 / 17 / 16 / 14 / 11 / 2 | Misc; `Parries` has Accelerator and Reigen only |
| nil-parented | 29 | Animations the game holds outside the tree |

**Default character kit** (`Animations.Attacks.Global.<Move>.Default`):

| Move | ID |
| --- | --- |
| M1 1 / 2 / 3 / 4 | `127314304761047` / `77891317857963` / `84446039611604` / `114159183912233` |
| M1 Up (uppercut) | `104908359526635` |
| M1 Down (downslam) | `116797529059434` |
| Block windup / hold | `18999660978` / `18999664212` |
| Block reactions 1 / 2 / 3 | `18999723839` / `18999743478` / `18999754365` |
| Parried | `18987941421` |
| Dash loop / hit | `16900584124` / `16897565629` |

**Base movement** (`Animations.Movement`): Idle `102146887256122`, Walk and WalkBack `134177993234429`, WalkLeft `112576801598120`, WalkRight `119695705076556`, Run `105622160348763`, Jump `135215176045655`, FallStart `92335986214750`, Fall `110184047008627`, Climb `116375535430667`, Sit `84304518140730`. `Movement.DefaultOld` and `ReplicatedStorage.OldRunAnimation` hold older sets.

- Shared IDs: M1 Up `104908359526635` is reused by 11 characters (Default, Accelerator, Esdeath, Garou, Higuruma, John Skill Builder, Kratos, Leon, Meaty Michael, Ryu, WaveGamemodeCharacter); M1 Down `116797529059434` by 8 (Default, Esdeath, Higuruma, Hornet, Jimpee, Old_Default, Ryu, Timmy Scythe). Carrot, Luffer and Reigen share one M1 1–4 set; Kratos, Leon and WaveGamemodeCharacter share one dash. Seeing one of these IDs does not identify the attacker's character.
- Interpretation: attack animations are client-visible `Animation` objects with descriptive folder names, so the JS-001 open question is answered. Confidence high for what is listed; IDs only inside module code are not covered.
- Next check: map generic names to moves from client code or a live play log, if a feature needs it.

## Experiments: successes, failures, and inconclusive results

| Date / ID | Context / version | Action and expected behavior | Observed result | Verdict / evidence | Follow-up |
| --- | --- | --- | --- | --- | --- |
| 2026-12-16 / JS-T001 | Animation Catalog v1 | Press Scan Animations in a match; expect a grouped ID list with paths | 2,269 unique IDs, grouped by folder and character; no errors | Verified live success; JS-003 | Map generic names to moves when needed |

## References from other games

- Recorder card layout, file saving and `controller.UploadLog` reuse the Sparkling recorders (`docs/games/sparkling.md`, SP-137). Sparkling's parry diagnostics log `ANIM_START` / `CATALOG_SCAN` from its own known IDs; none of its IDs or timings apply here.

## Handoff

1. 2026-12-16: added the `JumpShowdown` profile and Animation Catalog v1 (compile, mock 12/12), then one live scan (JS-003): 2,269 IDs, default kit and movement set identified.
2. Unknown: which move each generic name (`1`, `Up`, `Windup`…) maps to per character; lobby/match place split; client script contents.
3. Next: decide features with the user. Options discussed: a live animation log (option 2) or a read-only client script capture (decompile combat-related LocalScripts/ModuleScripts).
4. No active recording ownership.

## Change history

- 2026-12-16 — profile identity + Animation Catalog v1 (JS-001), compile + mock only.
- 2026-12-16 — first live catalog scan reviewed (JS-003); JS-001 open question resolved.
