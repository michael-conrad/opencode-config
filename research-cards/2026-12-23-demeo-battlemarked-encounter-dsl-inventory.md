# Demeo Battlemarked Campaign-Editor DSL — Vocabulary Inventory

Record: 2026-12-23, read-only inventory of the sample campaign text files plus a
bounded strings-probe of the game binaries. Source: session sub-agent inventory
report (full text preserved below); companion of
`2026-12-22-demeo-dd-battlemarked-agent-editor-feasibility.yaml`.

Paths (this machine):
- Campaigns: `~/.steam/steam/steamapps/compatdata/3124340/pfx/drive_c/users/steamuser/Documents/Battlemarked/Campaigns/`
- Game: `~/.steam/steam/steamapps/common/Battlemarked/` (IL2CPP build — no `Assembly-CSharp.dll`; `battlemarked_Data/il2cpp_data/Metadata/global-metadata.dat` + `GameAssembly.dll`)

## Headline facts

- `campaign.yaml`: 16 top-level keys — schemaVersion(19), guid, revision,
  displayName, description, language, loadingScreen, mapScene,
  launchSettings, flags (scopes observed: Campaign, ScenarioStep), quests
  (`quest_N`, objectiveGroups, Flag-type objectives, completionActions
  chaining), enemyLists (rarity tiers, spawnCards), enemyListsShown, pieces
  (13 defs: kind interactable/creature, view, hp/attack/movementRange,
  interactionFile → `encounters/pieces/piece_N.enc`), scenarios (4) with
  steps (8) → `encountersFile: encounters/scenario_<N>.<StepId>.enc`,
  unlockRequirements (flag checks, All/Any, negate), spawns
  (`spawn.static` heroSpawns + enemies with `[x,y]`, rotation 0–315),
  autoSpawns (enemyList), exitCriterion.
- `.enc` DSL: `encounter <Name> "<Display>" on <Trigger>(args) { ... }`,
  graph-node serialization with `// @x,y` editor-coordinate comments
  (+ `@hidden`), per-encounter `goto _labelN;` labels
  (auto-named `_<firstStatement><nodeIndex>`), editor-only
  `comment(...)`/`group(title: ..., color:, groupId: gXXXXXXXX)` nodes.
- Triggers observed (24 encounters): `startRound(round: N)`,
  `interact()`, `allEnemiesDead(round: N)`, `tileEntered(round: N,
  tiles: [[x,y]])`, `repeatingRound(round: N, every: M)`, `endOfStep(round: N)`.
- Statements censused (counts over the sample): page 146, move 65,
  facePieces 55, wait 50, playPieceAnimation 48, spawn 46, lane 37,
  option 34, comment 32, group 30, tile 28, assignActorId 25,
  despawnPiece 19, playVfx 16, spawnPiece 13, flags 11, spawnInteractable 8,
  faceEachOther 8, popup 7, giveCard 7, removeGold 6, giveGold 6,
  setFreeVision 5, removeStatusEffects 4, openDoor 4, goToNextStep 3,
  applyStatusEffects 3, startQuest 2, spawnTileEffect 2, setPiecePose 2,
  despawnEnemiesOfType 1, campaignComplete 1; `end;` 118; `goto` 30.
- Control flow: one-line `if <cond> goto _label;` / `if <cond> goto end;`,
  block `if`, conditions seen: `flags(flags: [...])`,
  `piecesOnBoard(piece:, comparison:)`, `random([chancePercent: N])`.
- Shop pattern in .enc: options with `requires: gold, gold: 250,
  goldComparison: EqualOrGreaterThan, goldOwner: Hero, showWhenLocked: true`;
  popup vote: `popup(vote: party)`; ability checks
  `check: ability, ability: Charisma, dc: 8`.
- Namespaces: reserved hero ids `HeroMain/HeroSubA/HeroSubB/HeroSubC`
  (+ MainHero/Hero as gold targets); authored actor labels via
  `assignActorId`/`spawn(id:)` (30 in sample); piece ids campaign-local
  (`piece_N`, sparse); engine catalogs hardcoded — creatures (Wolf,
  DireWolf, Mimic*, Zhentarim*, PileOfBones_*, FireSnake, Salamander...),
  interactable presets (Chest, DefaultHealingFountain, 2x2Exit/1x1Exit,
  Barricade, LavaProp/WaterProp/ExplosiveProp/PoisonProp/IceProp),
  timelines `PTL_Act*`/`PTL_AttackMelee` (11), VFX `VFXD_*` (11),
  cards (Fireball, FrostJavelin, PotionOfHealing...), statuses
  (Sleep/Weakened/BestowCurse), tags, aiBehaviour enum, view/portrait asset
  ids, `level: LevelDefinition_*` (terrain lives here — engine asset,
  NOT authorable in the DSL), `markerIcon: MapMarkersIcon_*`.
- Round-trip integrity signals: every interactionFile/encountersFile and id
  reference resolves within the folder; no base64/blobs; NO
  checksum/signature field in campaign.yaml — only schemaVersion/guid/
  revision. Runtime-mutation caveat observed: the game rewrites metadata
  (fresh guid, display-name `(1)` suffix) while structure stays stable —
  tools must parse structurally, never trust guid/displayName stability.
- Binary corroboration (strings on global-metadata.dat, no disassembly):
  statement names found verbatim (`spawnTileEffect`, `despawnEnemiesOfType`,
  `movePieces`, `spawnPiece`...); trigger names found in PascalCase internal
  form (`StartRound`, `TileEntered`) — the camelCase .enc spellings are the
  serialization convention.

## Agent-authoring implications

- Campaign content (scenes, encounters, dialogues, quests, flags, spawns,
  shops, enemy tables) is fully authorable as text; terrain/level geometry is
  NOT (pre-built engine `LevelDefinition_*` assets only).
- No signature gate visible at the file level — consistent with the staged
  RT_Test_1 round-trip experiment (guid/signature left as-is, result pending).
- BepInEx/Mono injection path is moot for Battlemarked: IL2CPP build (only
  relevant if injection is ever revisited — IL2CPP-class tooling, different
  ecosystem).

## Honest gaps

- Vocabulary surface inferred from 24 encounters in one sample; unexercised
  trigger/argument variants certainly exist (no death-of-piece or timer
  trigger observed; `duration: rounds` implies other units; `check:` families
  beyond ability).
- `overrideStats/overrideCards: false` flags hint at stats/card overrides the
  sample never exercises (set-true form unobserved).
- Line numbers of campaign.yaml can drift (game rewrites metadata in place).
