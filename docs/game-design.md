# Game design

Vale do Cobre is an independent third-person 3D action-adventure prototype. In v0.4.8 — Um Novo Ivo, the player guides Ivo from a village square to a clearing and an abandoned mine. The prototype pairs close-range sword combat with exploration guided by landmarks, paths and optional interactions.

## Core gameplay loop

Orient yourself at a landmark, follow a path or investigate a nearby interaction, then decide whether to engage or bypass an encounter. Combat asks the player to read an enemy's preparation, manage distance, dodge and choose an opening for a sword strike. Paths and safe areas give the player room to observe, reposition and continue exploring. The route to the mine can be reached without defeating the mixed encounter in the clearing.

## Exploration and level layout

| Area | Role in the prototype | Implemented details |
| --- | --- | --- |
| Praça da Fundição | Safe opening area and introduction to movement, interaction and combat practice | The bridge and shallow stone crossing connect the riverbanks. The green-roofed workshop helps locate Nara and the nearby training field. The bell, pottery stall and raised eastern lookout offer short contextual readings. A sign near the opening route marks the passage to the clearing. |
| Clareira do Cobre | First route with live enemies | The southern refuge provides a place to observe. Copper outcrops, a wooded slope and a wet margin distinguish the three slime habitats. A mixed encounter occupies the open northern area. The western path follows old rails to the mine entrance and bypasses the mixed encounter. |
| Mina Esquecida | Short underground encounter with a return route | A safe corridor leads to a chamber with a Gota de Cobre. The player can examine a mining notebook and a blocked gallery gate. The exit returns Ivo to the clearing near the mine entrance. |

Nara's two reply options change her immediate response. The Praça scene remembers that reply while the scene instance remains loaded. The field beside her workshop provides targets, a switchable telegraphed hazard and a station that restores health.

## Movement, combat and enemies

- Ivo can walk and run relative to the orbit camera, recenter the view, draw or sheathe the sword, and dodge in a chosen direction or backstep without directional input.
- Ivo can chain up to three sword strikes through timed combo windows. The combat system checks the blade's path and respects scenery obstructions. Confirmed hits can trigger impact effects and brief hitstop.
- Lock-on lets Ivo focus a visible creature, strafe around it and switch targets. Target indicators and camera framing make the active target readable. The focus can release when the target becomes unavailable or remains occluded.
- The clearing uses three slime types named Gota de Cobre, Slime de Musgo and Slime de Orvalho. They share a behavior foundation while varying in movement and attack patterns. Their placement uses distinct habitats before combining them in a mixed encounter.
- Health, damage, defeat and a restart at a safe point support repeated attempts. Level traversal and scene-local interactions are the forms of advancement evidenced in this build. A dedicated puzzle system, character upgrades and persistent saves remain unverified in the audited material.

## Art direction

The project uses stylized forms and clear silhouettes. In the square, warm copper, timber and clay contrast with the workshop's green roof. Bridges, roofs and craft objects make paths and gathering spaces legible from the orbit camera. In the clearing, color, terrain and plant forms distinguish the habitats. In the mine, amber lights guide the player along the corridor and green light marks the crystal chamber. Ivo's scarf and coat help preserve the character's silhouette at gameplay distance.

## Current scope and future work

The three connected areas, the training field, the Ivo V1 and V2 adventure options, and dedicated model and gameplay labs define the current scope. The recorded world regression exercised the square's landmarks and lookout ramp, the western route through the clearing, the mine gate and the return path with both playable character variants.

The project plan calls for dedicated strafe, reverse-walk and directional dodge clips, and proposes a prototype for traversing marked ledges. A possible continuation beyond the mine gate remains a design topic. The [roadmap](../ROADMAP.md) tracks these items and the current character experiments. The [QA notes](testing-and-qa.md) describe the recorded checks and their limits.
