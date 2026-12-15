# Development roadmap

This roadmap reflects the v0.4.8 snapshot and its accompanying design notes. It describes the scope under review for the prototype.

## Completed

- Connect Praça da Fundição, Clareira do Cobre and Mina Esquecida through contextual interactions and return routes.
- Establish walking, running, orbit camera, sword combos, target focus, dodge, damage and defeat recovery for the existing areas.
- Set up the training field, three slime types and habitat-based encounters, plus playable and visual labs for controlled comparison.
- Make the original Ivo and the refined V2 candidate selectable in the adventure and record regression results for both at the default physics rate.

## In Progress

- Review V2 deformation at the elbow, fingers and clothing in strong poses, including equipment contact and movement on slopes.
- Evaluate the separate single-braid geometry and the Blender secondary-motion studies for the scarf and medallion. Their runtime integration and visual acceptance remain open.

## Planned

- Create and validate dedicated strafe, reverse-walk and directional dodge clips. Check foot contact, sword trajectory and timing before replacing the inherited clips.
- Review camera and controls with physical gamepads after synthetic input checks, and revisit terrain and route cues in the mine.
- Review facial edge loops before validating eyelid and mouth deformation for facial expressions.

## Under Consideration

- Prototype contextual traversal on marked ledges. The design notes call for checking clearance, landing space and recovery when interrupted.
- Assess a possible route beyond the mine's blocked gallery after reviewing navigation and danger cues in the existing segment.

The [game design notes](docs/game-design.md) describe the playable route. The [changelog](CHANGELOG.md) records milestones already present in the archived work.
