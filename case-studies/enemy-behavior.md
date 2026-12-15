# Case Study 03 — Enemy Behavior

## 1. Context

The playable prototype uses three slime variants in Clareira do Cobre. Gota de Cobre also appears in the mine. The clearing places species in distinct habitats and offers a mixed encounter, with a route around the arena to the mine.

![Copper, moss, and dew slimes surround Ivo in Copper Glade](../media/screenshots/06-slime-ecosystem.png)

*v0.4.8 gameplay capture showing all three slime variants together in Copper Glade.* A copper slime appears underground in the [Forgotten Mine capture](../media/screenshots/07-forgotten-mine.png).

## 2. Problem

Each slime needed a readable warning before dealing damage, predictable recovery afterward, and room to move on uneven terrain. A mixed group also needed to leave space between commitments so the player could read an attack and reposition.

## 3. Design Goals

- Give each species a recognizable appearance and attack rhythm through a shared actor scene.
- Keep enemy detection and attacks grounded in visible range, terrain, and encounter boundaries.
- Give players a clear opportunity to respond to a wind-up and use the recovery window.
- Keep visual reactions consistent with combat state and collision.

## 4. Technical Approach

`SlimeBase` uses a finite state machine for idle, wander, alert, chase, attack wind-up, attack, recovery, hurt, return, and death. A slime uses distance, territory, and ray-based line of sight to detect Ivo. It hops toward the last known position and uses local obstacle checks to steer. The clearing's safe approach areas filter Ivo out of acquisition, and the group cap defaults to two simultaneous preparations or lunges against him.

An attack starts with a preparation ring, a pose change, and sound. Before launching, a slime checks line of sight again. The lunge samples an attack volume during its active window and repeats the sight check there. `Vida` signals drive damage reactions and defeat. Defeat closes the attack, disables damage and body collision, and invalidates lock-on. The clearing controller provides encounter reset and respawn options for testing.

| Variant | Behavior tuning |
| --- | --- |
| Gota de Cobre | Baseline parameters for health, attack timing, and pursuit. |
| Slime de Musgo | Heavier strike, more knockback resistance, and a longer attack interval. |
| Slime de Orvalho | Longer attack approach range and shorter attack interval, with lower damage. |

Each `SlimeConfig` can provide its own model, animation mappings, expression textures, and sounds. Changes to visual poses and expressions leave the collision volumes stable.

## 5. Developer Contributions

Klebereson Silva Aragão directs the project and reviewed the playable lab. The level design records describe the placement of species habitats, the safe approach, and the mixed encounter. Attribution for individual enemy assets, tuning changes, and code requires further review.

## 6. AI-Assisted Contributions

Codex supported the project through implementation, troubleshooting, documentation, and testing under human direction. The visual resource records also identify TRELLIS ancestry for some slime materials. File-level attribution for behavior, art edits, and test assertions remains pending. [Credits](../CREDITS.md)

## 7. Testing and Validation

The archived clearing suite exercised safe entry, the Gota de Cobre lunge, one-hit damage, evasion, recovery, obstacle blocking, defeat, and encounter reset. The ecosystem suite exercised all three species, including animation and expression changes without moving combat volumes. The focus suite covered mixed-encounter attack limits and lock-on cleanup after defeat or a scene change. [Testing and QA](../docs/testing-and-qa.md)

## 8. Results

Archived v0.4.8 ecosystem logs recorded 115 checks with zero assertion failures for each playable Ivo variant. The clearing run after the V2 sheath adjustment also recorded zero assertion failures. The default-rate focus logs confirm the two-attacker cap in the mixed encounter. These results describe the recorded scenarios and settings.

## 9. Lessons Learned

Using a shared actor scene and per-species resources keeps collision and damage rules consistent while allowing distinct rhythms and visual reactions. Limiting concurrent preparations as well as active lunges helps preserve the warning window in a group. Checking sight again at launch and during the active hit window connects the telegraph to what the player can see and use as cover.

## 10. Future Improvements

The hop steering and sight checks are local. More validation around tight obstacles, uneven ground, and overlapping walkable heights would help when designing denser encounters. The next iteration can also test how easily players distinguish the species' warnings and recovery windows in the mixed encounter.
