# Changelog

These milestones come from archived development snapshots and project documentation. The labels identify internal versions of the prototype.

## v0.4.8 — Um Novo Ivo

- Added a menu that starts the adventure with Ivo V1 or the refined Ivo V2 candidate. The chosen model follows the player between Praça da Fundição, Clareira do Cobre and Mina Esquecida for that session.
- Refined local skin weights and reused V1 animation clips through retargeting. Adjusted the V2 sword arm to bring the blade trajectory back in line with combat timing and raised the sheath mount for the new hip position.
- Kept a playable movement and combat lab and a visual comparison lab for reviewing model variants. Braid geometry, secondary motion and facial work remained in separate studies or evaluation.
- Recorded passing core regressions at the default 60 Hz physics rate for both character variants. The exploratory 30 Hz test reproduced a known marginal sword miss for both. See the [QA notes](docs/testing-and-qa.md) for coverage.

## v0.4.7 — Além da Fundição

- Refined movement acceleration, direction reversal and visual turning. Added target focus with target switching, strafing and camera reframing, and extended sword obstruction checks across playable areas.
- Expanded the square with landmarks, extended the clearing's habitat routes and added a connection to Mina Esquecida. Added synthesized audio cues for slime behaviors.
- Added a ninth lab sector for line of sight, target switching and camera clearance, plus an in-lab movement profile comparison.

## v0.4.6 laboratory snapshot

- The named laboratory snapshot contains eight repeatable sectors for movement, terrain, camera clearance, enemy encounters and sword impact. Its project metadata still identifies the v0.4.5 baseline.
- Added sector resets, movement telemetry and collision overlays for comparing expected and observed behavior in controlled scenes.

## v0.4.5 — Ecossistema de Slimes

- Placed Gota de Cobre, Slime de Musgo and Slime de Orvalho in distinct habitats and a mixed encounter in the clearing. Added laboratory controls for inspecting species, clips and expressions.

## v0.4.4 — Primeiras Criaturas

- Opened the route between Praça da Fundição and Clareira do Cobre. Introduced the Gota de Cobre encounter and creature debugging controls.

## v0.4.3b — Polimento e Validação do Combate

- Added an animation laboratory with real action playback and isolated clip inspection. Documented HUD modes, sword attachment diagnostics and collision overlays.

## v0.4.3a — Fluidez e Responsividade

- Refined movement blending, combat mobility and camera framing. Made action timing and sword attachment state visible in the debug panel.

## v0.4.3 — Postura de Combate e Sobrevivência

- Added sword draw and sheath, directional dodge, health and defeat recovery. Expanded training with a telegraphed offensive target and a health-restoration station.

## v0.4.2 — Campo de Treinamento

- Added the training field with target variants, confirmed-hit feedback and training metrics for strikes and damage.

## v0.4.1a — Refinamento do Combate

- Developed the three-strike sword sequence with timed chaining and separate tuning for armed movement.

## v0.4.1 — Primeira Espada

- Introduced Ivo's wooden sword and first attack during exploration.

## v0.3.1 — Controles e Jogabilidade

- Refined the playable controls and documented configurable movement, camera behavior and window handling.

## Praça da Fundição v0.3 — Protagonista Animado

- Integrated the animated Ivo model and supported running in the square prototype.

## Praça da Fundição v0.2

- Expanded the square's stylized art direction with scripted architecture, terrain dressing and reusable materials.

## Praça da Fundição v0.1

- Established third-person movement, an orbit camera, two river crossings and Nara's dialogue choices in the original square study.
