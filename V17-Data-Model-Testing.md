# V17 Data Model — Manual Testing Instructions

This page covers manual testing for the v17 data model rework (`feature/v17-data-model` branch, commit `464c8fb`).

## What Changed

The entire game data model was rewritten from fabricated MVP stats to real Turnip28 v17 rules:
- Stats: `M/A/I/W/V` (Movement, Attacks, Inaccuracy, Wounds, Vulnerability)
- Units: 8 core types with real stats (Toff, Toady, Fodder, Chaff, Brutes, Whelps, Bastards, Stump Gun)
- Equipment: 4 types (Black Powder, Missile, Close Combat, Pistols & Sabres)
- Army building: Roster-based (Snobs + Followers) instead of random rolling
- Combat: Inaccuracy roll to hit, Vulnerability roll to save, multi-model units

## Prerequisites

- Godot 4.6.2 stable installed
- Branch: `feature/v17-data-model`

## 1. Headless Tests

Run all automated tests first:

```bash
# Core types + ruleset + roster validation
/Applications/Godot.app/Contents/MacOS/Godot --headless --path godot -s tests/test_runner.gd

# Game engine tests (placement, shooting, melee, turns, victory)
/Applications/Godot.app/Contents/MacOS/Godot --headless --path godot -s tests/test_game_engine.gd

# Demo: display all preset rosters with stats
/Applications/Godot.app/Contents/MacOS/Godot --headless --path godot -s tests/demo_army_roll.gd
```

**Expected**: All tests pass, demo displays 4 presets with correct v17 stats.

## 2. Ruleset Loading

Verify the v17 ruleset loads correctly in Godot editor:

1. Open `godot/project.godot` in the Godot editor
2. Check the Output panel for any load errors on startup
3. Open `godot/game/rulesets/v17.json` — verify it contains:
   - 8 entries in `unit_types`
   - 4 entries in `equipment_types`
   - 12 entries in `special_rules`
   - 4 entries in `presets`

## 3. Test Roll Scene (Preset Browser)

1. Run the client: open `godot/project.godot` → Run
2. From the main menu, click **"Test Roll"** (or whatever navigates to `test_roll.tscn`)
3. Verify:
   - A preset roster is displayed with unit names, stats, and equipment
   - Stats show in `M_ A_ I_+ W_ V_+` format (not old `S_ C_ R_ Sv_+`)
   - Click "Re-roll" cycles through the 4 presets
   - Each preset shows the correct number of units (7 total for 3-Snob game)

## 4. Lobby — Roster Selection

1. Start server: `dev-run.sh` or manually with `--server` flag
2. Start client, connect to server, create a room
3. In the lobby:
   - Click **"Roll Army"** (now selects a random preset roster)
   - Verify roster display shows Snobs and their Followers with proper v17 stats
   - Indented Followers appear under their commanding Snob
   - Stats show: `M6 A1 I6+ W1 V6+ | black_powder | 12 models` (for Fodder)
4. Click **"Submit Army"** — should succeed
5. Status should show "Roster selected: [preset name]"

## 5. Networked Game — Two Clients

Use `dev-run-2clients.sh` or run manually:

```bash
# Terminal 1: Server
/Applications/Godot.app/Contents/MacOS/Godot --headless --path godot -- --server 2>&1 | tee /tmp/server.log

# Terminal 2: Client 1
/Applications/Godot.app/Contents/MacOS/Godot --path godot 2>&1 | tee /tmp/client1.log

# Terminal 3: Client 2
/Applications/Godot.app/Contents/MacOS/Godot --path godot 2>&1 | tee /tmp/client2.log
```

### Test flow:

1. **Client 1**: Connect, create room, note room code
2. **Client 2**: Connect, join room with code
3. **Both clients**: Select roster → Submit
4. Game should transition to Battle scene
5. Verify in **server log**:
   - `Peer X submitting roster` (not "submitting army")
   - No validation errors
   - `Starting game for room XXXX`
   - Units expanded from roster with correct model counts

### Battle verification:

6. **Placement phase**: Place units in deployment zones
7. **Orders phase**: 
   - Select a unit, move it (check movement range = M stat)
   - Attack an enemy unit:
     - **Shooting**: 1 attack die per model, rolls against I+, saves against V+
     - **Melee**: A attack dice per model (must be adjacent)
   - Check server log for combat resolution details
8. **Powder smoke**: After shooting with black_powder, unit should NOT be able to shoot again until next round
9. **End turn**: Both players end turn → round advances → powder smoke clears
10. **Panic tokens**: Verify hit units receive panic tokens (check server log)

## 6. Victory Conditions

- **Elimination**: Kill all enemy units → winner declared
- **Headless Chicken**: Kill all enemy Snobs (Toff + Toadies) → instant loss for that player
- **Max rounds**: Game ends after round 4 (check `phase: "finished"` in state)

## 7. Key Stats to Verify

Cross-reference these against the PDF rules (`rules_export/Turnip28 V17 Core Rules For Print-2.pdf`):

| Unit | M | A | I | W | V | Range | Models |
|------|---|---|---|---|---|-------|--------|
| Toff | 6 | 2 | 5+ | 2 | 5+ | 6" | 1 |
| Toady | 6 | 1 | 5+ | 1 | 5+ | 6" | 1 |
| Fodder | 6 | 1 | 6+ | 1 | 6+ | 18" | 12 |
| Chaff | 6 | 1 | 5+ | 1 | 6+ | 18" | 4 |
| Brutes | 6 | 2 | 5+ | 1 | 5+ | 18" | 6 |
| Whelps | 12 | 2 | 5+ | 2 | 6+ | 18" | 4 |
| Bastards | 12 | 4 | 5+ | 2 | 5+ | 18" | 3 |
| Stump Gun | 0 | 3 | 6+ | 3 | 5+ | 48" | 1 |

## 8. Known Limitations

- **No cult mechanics yet** — all rosters use `cult: "none"` (Phase 7)
- **No roster builder UI** — currently picks random presets (Phase 5b)
- **Special rules not enforced in engine** — Fearless, Skirmish, Dash etc. are tracked but not implemented in game_engine.gd yet
- **Single-cell units** — multi-model units occupy one grid cell (board representation is simplified)
- **No panic test mechanic** — panic tokens are tracked but don't trigger retreat checks yet
