# Testing and Quality Assurance

## Evidence and execution context

This portfolio audit inspected Godot scenes, scripts, the regression report, saved process output, and the per-case results. The results below come from recorded project runs in Godot 4.8 stable with V1 and the selected playable V2. The audit itself was static.

The project uses GDScript scene tests and a PowerShell regression runner. Several inherited cases use a wrapper to enter Praça directly because the v0.4.8 main scene is a menu. A separate v0.4.8 integration script begins at the real menu and exercises its buttons, player selection, labs, and transitions. Recorded headless results cover the scripted conditions described here.

## Recorded regression coverage

| Area | Recorded result | Evidence |
| --- | --- | --- |
| Player resources, floor contact, animation, and camera | V1 and V2 passed | `validar_ivo.gd` and per-variant output |
| Sword, armed movement, combo, obstruction, and hitstop | V1 and V2 passed. V2 passed targeted reruns after the sheath adjustment. | `validar_espada.gd`, `validar_campo.gd`, and post-adjustment logs |
| Health, damage, defeat, respawn, and equipment | V1 and V2 passed | `validar_sobrevivencia.gd` and post-adjustment output |
| Clearing combat, slime variants, labs, movement, and traversal | Recorded suites passed for both variants. The ecosystem script recorded 115 checks with zero assertion failures for each. | Clearing and ecosystem logs, plus per-variant suite summaries |
| Start menu, model choice, labs, and map transitions | 43 assertions run with zero assertion failures. The route was tested with V2. | `validar_aventura_ivo_v048.gd` and the archived integration log |
| Lock-on and orbit movement at 60 Hz physics | 46 of 46 checks passed for each variant | Per-variant 60 Hz focus logs |
| Lock-on at 30 Hz physics | 45 of 46 checks passed for each variant. The same miss appears in the v0.4.7 comparison. | Per-variant and v0.4.7 30 Hz focus logs |

The project also records the developer's hands-on review of the menu, comparison lab, playable lab, control response, and appearance of the selected V2. A renderer benchmark used a short, controlled lab sequence with three slimes. Longer sessions and denser areas still need profiling.

## Bugs and limitations

- The V2 pilot altered the hand path during active strikes. Arm correction restored the tested combo hits in the field and clearing. A separate adjustment raised the V2 sheath and was followed by targeted regression reruns. The [character integration case study](../case-studies/character-integration.md) describes the changes.
- A marginal locked-on hit misses at 30 Hz physics on both characters. At that rate, successive blade poses can leave gaps along the curved tip path. The prototype uses 60 Hz physics, where the recorded focus suite passed for both characters.
- A compact corner can bring the spring-arm camera close to Ivo. Some elbow, clothing, and weapon contacts still merit inspection in extreme poses or on slopes.
- Some recorded runs include certificate, shader-cache, or object and resource cleanup messages. Assertion outcomes refer to the checks in each suite. Gamepad checks reported in the project used synthetic events.

## Remaining validation

- Repeat the archived regressions from a clean, isolated project copy after gameplay changes.
- Run physical gamepad sessions and check multiple devices, long-session comfort, and camera control.
- Retest oblique sword contacts and occlusion in tight spaces at different physics rates. Review the weakest cases independently of rendering frame rate.
- Check sloped-terrain equipment contact, strong elbow and clothing poses, and long-session performance across the three areas.

[Technical overview](technical-overview.md) · [Development roadmap](../ROADMAP.md)
