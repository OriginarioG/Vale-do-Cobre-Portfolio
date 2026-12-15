# Development Process

## Milestone snapshots

The workspace preserves standalone project snapshots. The early Praça prototype explored camera placement and an NPC interaction. Subsequent snapshots introduced sword combat, training and survival, slime encounters, and a route from the Praça to the clearing and mine. v0.4.8 concentrated on adding a selectable Ivo V2 to that existing route. The [changelog](../CHANGELOG.md) summarizes those milestones.

The v0.4.8 refinement work started from a preserved checkpoint. The retained V1 and both labs give the project a baseline for comparing changes. The playable lab isolates movement, combat, and camera conditions. The visual lab keeps lighting, viewpoint, and pose controlled for model comparison.

## Prototyping and review

The project records issues in system audits, integration notes, and known-issue lists. The Ivo V2 pilot exposed a concrete integration problem. Retargeted strikes could change reach even though the hit windows stayed the same. The project recorded the old and new hand trajectories, adjusted the V2 arm motion near active frames, and checked the changes with field and clearing regressions. A later sheath adjustment was followed by targeted reruns.

Development work progressed from checking the rig and equipment to checking the menu and the existing map transitions. Separate studies hold the alternative braid geometry and secondary animation experiments. Keeping those studies separate allowed validation to focus on the selected adventure model.

## Human direction and AI assistance

Klebereson Silva Aragão directs the project and makes its scope and acceptance decisions. The project notes specifically record the developer's choice of the playable V2 variant and review of the menu, model comparison, playable lab, control response, and candidate appearance.

Codex and AI tools support implementation, problem solving, documentation, and tests under human direction and validation. The records establish project-level AI assistance. Individual authorship and the origin of specific changes require review before an excerpt or individual contribution is attributed. Tool and asset provenance is covered in the [credits](../CREDITS.md).

## Technical lessons

- A replacement character can keep the same controller and still change a gameplay-critical attachment path. Compare rig, animation, equipment, and impact timing together.
- Test the real menu and scene transitions as well as isolated scenes. Earlier validation scripts assumed the Praça was the entry point. The v0.4.8 suite adapts those scripts and adds a menu-driven integration scenario.
- Track physics cadence separately from rendering cadence. The recorded 30 Hz physics miss narrowed a combat concern to a specific sampling condition and remains an open regression target.

[Testing and QA](testing-and-qa.md) · [Current development priorities](../ROADMAP.md)
