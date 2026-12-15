# Technical Overview

Vale do Cobre v0.4.8 uses Godot 4.8, the Compatibility renderer, and GDScript. The project enables physics interpolation and uses the default 60 Hz physics rate. Blender was used in the character workflow. The playable character models enter Godot as GLB assets.

## Scene organization

| Area | Scenes and responsibilities |
| --- | --- |
| Entry and session | `inicio_v048.tscn` opens the main menu. The `SessaoIvoV48` autoload stores the selected presentation of Ivo and exposes menu and lab transitions. |
| Adventure | `praca_3d.tscn`, `clareira_do_cobre.tscn`, and `mina_esquecida.tscn` form the route from Praça da Fundição through Clareira do Cobre to Mina Esquecida. Each map owns its interactions, interface bindings, and transitions. Returning from the mine places Ivo outside the mine portal in the clearing. |
| Actors and feedback | `ivo.tscn` groups locomotion, the model and skeleton, weapon attachments, the camera, targeting, and combat components. The three slime scenes share a base actor. The health HUD and defeat screen are reusable scenes. |
| Prototyping and QA | The playable movement and combat lab includes nine test sectors for slopes, obstacles, targeting, and encounters. The visual lab compares model variants. Project tools include telemetry, collision and attack-volume overlays, capture controls, and headless regression scripts. |

## Runtime relationships

```mermaid
flowchart TD
    Menu[Main menu] --> Session[Session autoload]
    Session --> Variant[Ivo presentation adapter]
    Maps[Adventure scene controllers] --> Ivo[Ivo controller]
    Variant --> Rig[Skeleton and animation library]
    Focus[Target lock-on] -->|Aim point| Ivo
    Ivo -->|Framing| Camera[Spring arm camera]
    Slime[Slime actor] -->|Target eligibility and focus point| Focus
    Ivo --> Sword[Sword controller]
    Rig --> Sword
    Sword --> Sweep[Attack sweep]
    Slime --> Sweep
    Sweep --> Hurtbox
    Hurtbox --> Vida[Health component]
    Vida -->|Player health and damage signals| HUD[Player HUD]
```

`ivo.gd` handles gravity and contacts through `CharacterBody3D`. Free movement resolves input against the camera's horizontal basis. Lock-on resolves the same input along the line to the target and its tangent for circling. The controller applies acceleration, braking, and reversal rates in the physics step and selects the movement profile for the current stance. Its states cover exploration, drawing the sword, combat, attacking, recovery, evasion, damage, sheathing, and defeat.

`foco_alvo.gd` checks target eligibility, screen position, range, and sight lines, and clears invalid targets through signals. Ivo's controller reads the world-space aim point and gives it to `braco_camera.gd`. The `SpringArm3D` uses a spherical probe to shorten camera distance on contact and recover distance gradually. Exploration, armed movement, and lock-on each affect framing.

`combate_espada.gd` advances the `AnimationPlayer` manually in the physics step, updates weapon attachments, and samples the blade during the active portion of each attack. `HitboxLamina` sweeps capsules between blade poses, checks scenery obstruction, and deduplicates confirmed damage by target health component within a swing. Hurtboxes route accepted damage to `Vida`, which emits health, damage, and defeat signals. The player HUD listens for health and damage. Slimes listen for damage and defeat to update their own states.

Slimes use a shared state machine for wandering, detecting and pursuing Ivo, telegraphing a lunge, attacking, recovering, reacting to damage, and returning to their territory. Species-specific `SlimeConfig` resources define models, behavior tuning, animation mappings, and sounds. Local steering probes check nearby space during hops. Map controllers supply encounter constraints, including protected approach areas and a limit on concurrent wind-ups and lunges in the clearing.

## Resource integration and collision

Ivo V2 uses a presentation adapter that applies the selected skin to the existing skeleton and retargets animation tracks to the V2 rest pose. The root physics body and damage volume remain separate from the visible mesh. One sword moves between the hand and sheath attachments. Both the sword and its hit detection use the updated blade markers. The labs expose extra model variants for comparison.

The player and slimes use body collisions for movement and separate hurtboxes for damage. Ivo's dodge briefly ignores creature bodies while keeping scenery collision. Environment scripts reuse shared materials, group repeated meshes with `MultiMesh`, and attach simple colliders to blocking geometry. The interface uses Godot `Control` nodes, with map scripts coordinating interaction prompts, the health display, and defeat handling.

## Known limitations

The archived regression at 30 Hz physics missed a marginal sword hit. The default 60 Hz focus regression recorded all checks passing for both Ivo variants. A tight corner can still bring the collision-protected camera very close to Ivo. Current directional evasions share the available roll clip, and physical gamepad handling remains to be evaluated. [Testing and QA](testing-and-qa.md)

The character integration still has visible elbow and cloth deformation in some poses, and equipment can intersect cloth or terrain locally. [Character Integration](../case-studies/character-integration.md)
