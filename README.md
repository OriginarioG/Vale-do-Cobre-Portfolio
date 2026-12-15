# Vale do Cobre

![Vale do Cobre promotional illustration of Ivo overlooking a copper foundry and a village built around waterfalls](media/concept-art/vale-do-cobre-cover.png)

*AI-assisted promotional concept art illustrating the game's future art direction. The gameplay gallery below shows the playable v0.4.8 build.*

<kbd>Godot 4.8</kbd> <kbd>GDScript</kbd> <kbd>Blender</kbd>

## Project Overview

Vale do Cobre is an independent third-person 3D action-adventure in development by Klebereson Silva Aragão. As Ivo, the player explores the Praça da Fundição (Foundry Square) and the paths beyond it, talks to Nara, practices sword combat, and encounters slimes in the clearing and mine.

## Current Development Status

**v0.4.8 — Um Novo Ivo** lets players start the adventure with either the original Ivo or the revised Ivo V2. The game keeps that choice as Ivo moves between Foundry Square, Copper Glade, and Forgotten Mine. A playable lab supports movement and combat testing, and a visual lab supports model comparison. [Character integration case study](case-studies/character-integration.md)

**Developer decisions and review.** Klebereson Silva Aragão selected the playable Ivo V2 model and reviewed the start menu, model comparison, playable lab, control response, and the selected model's appearance.

## Gameplay Features

- Camera-relative walking and running, free camera control, and creature lock-on with target switching and strafing.
- Sword draw and sheath, a three-strike combo, directional dodges, damage and recovery, and a training field with combat feedback.
- Three slime variants with distinct attack rhythms, visual tells, and encounter behavior.
- A route that players can retrace through Praça da Fundição, Clareira do Cobre, and Mina Esquecida, with local dialogue and examinable landmarks.

[Game design and playable scope](docs/game-design.md)

## Screenshots & Gameplay

All seven screenshots were captured in the **v0.4.8 development build**. Environments, lighting, animations, and the interface are still in development.

![Ivo on the Foundry Square path near the workshop, copper bell, and signposts](media/screenshots/02-foundry-square.png)

**Foundry Square (Praça da Fundição).** Ivo approaches the workshop along the village path, with the copper bell and route signs in view.

| Character & combat | World & encounters |
| --- | --- |
| ![Title menu with playable Ivo V1 and Ivo V2 options and a character illustration](media/screenshots/01-main-menu.png)<br>**Main menu.** The title screen offers both playable versions of Ivo and access to the two development labs. | ![Ivo looks across Copper Glade toward signposted slime habitats](media/screenshots/04-copper-glade.png)<br>**Copper Glade.** From the refuge, paths and signs point toward distinct slime habitats. |
| ![Front view of Ivo V2 with his sword drawn beside the Foundry Square training targets](media/screenshots/03-ivo-v2.png)<br>**Ivo V2.** The revised protagonist stands with his sword drawn beside the training field. | ![Copper, moss, and dew slimes gather around Ivo in the clearing](media/screenshots/06-slime-ecosystem.png)<br>**Slime ecosystem.** Copper, moss, and dew slimes share a mixed encounter in the clearing. |
| ![A diamond-shaped lock-on marker sits above a blue slime near the pond](media/screenshots/05-combat-lock-on.png)<br>**Combat lock-on.** A diamond marker identifies Ivo's current target near the pond, with the health display visible. | ![Ivo and a copper slime stand on mine rails near a boarded passage](media/screenshots/07-forgotten-mine.png)<br>**Forgotten Mine.** Ivo encounters a copper slime in a timber-framed chamber near the blocked gallery. |

[Credits and capture rights](CREDITS.md#portfolio-publication)

## Technologies and Tools

Godot 4.8 with the Compatibility renderer runs the prototype. GDScript implements the scene controllers and gameplay systems. Blender and GLB/glTF are used in the character workflow. GDScript validation scripts and a PowerShell runner support regression checks.

## Technical Highlights

- Reusing Ivo's physics body, skeleton, and animation pipeline made the new model selectable while preserving the existing gameplay controller.
- Tracking the sword between successive poses ties impact checks to the visible blade and its active attack window.
- Shared slime behavior and per-species resources let encounters vary while keeping common detection, attack, and damage rules.

[Architecture and technical decisions](docs/technical-overview.md)

## Development Process

The project preserves milestone snapshots, focused test scenes, issue reports, and model comparisons. Codex assists with implementation, troubleshooting, documentation, and testing under the developer's direction and review. Attribution for individual code changes requires review.

[Development process and AI assistance](docs/development-process.md)

## Testing and Quality Assurance

Archived Godot 4.8 runs cover the start menu, travel, combat, and the two playable Ivo versions. The lock-on regression suite records 46 passing checks at the default 60 Hz physics rate for each version. At 30 Hz, a marginal sword strike missed for both. The portfolio audit reviewed the source and archived logs.

[Test coverage, known issues, and remaining checks](docs/testing-and-qa.md)

## Code Samples & Gameplay Video

A gameplay video and selected code excerpts are planned for a future portfolio update. The [code sample guide](code-samples/README.md) outlines the candidate topics and the review needed before excerpts are published.

## Case Studies

- [Character integration](case-studies/character-integration.md) covers model replacement, animation reuse, and preserving sword reach.
- [Combat system](case-studies/combat-system.md) covers input timing, blade detection, lock-on, and regression findings.
- [Enemy behavior](case-studies/enemy-behavior.md) covers shared slime states, individual variants, and encounter pacing.

## Development Roadmap

The [roadmap](ROADMAP.md) covers completed prototype work, active refinements, and plans under evaluation. The [changelog](CHANGELOG.md) traces the documented milestones.

## Author

**Klebereson Silva Aragão** · GitHub `OriginarioG` · Brazil

Vale do Cobre is a personal development, learning, and portfolio project. The case studies focus on gameplay programming, technical design, game and level design, prototyping, and QA.

## Credits and Intellectual Property

This portfolio presents documentation and media. The full game project is maintained separately. The [credits](CREDITS.md) record tool use, known third-party and AI-assisted provenance, and the approvals that remain open.
