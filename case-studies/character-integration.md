# Case Study 01 — Character Integration

## 1. Context

Vale do Cobre v0.4.8, *Um Novo Ivo*, brings the revised model of its playable protagonist into the existing third-person adventure. The title menu can start a session with Ivo V1 or the selected Ivo V2 variant. A playable test lab and a visual comparison scene support evaluation of additional variants.

![Ivo V2 with his sword drawn beside the Foundry Square training field](../media/screenshots/03-ivo-v2.png)

*v0.4.8 gameplay capture of Ivo V2 beside the Foundry Square training field.* Both playable character options appear in the [main menu capture](../media/screenshots/01-main-menu.png).

## 2. Problem

The revised mesh and rest pose needed to work with the existing locomotion, equipment and combat. Early sword tests recorded a change in the path of Ivo's wrist during active attack windows. Some attacks reached the target later or missed it entirely. Changes around the hip lowered the sheathed sword, and early weight painting stretched the shoulder, coat and boot in some poses.

## 3. Design Goals

Preserve the controller, collision setup and animation timing across model choices. Keep the sword grip, sheath and blade hit detection aligned with the actor's animation. Carry the chosen model from Praça da Fundição through Clareira do Cobre and Mina Esquecida. Preserve a V1 entry point for comparison and keep presentation experiments accessible through the labs.

## 4. Technical Approach

- **Model and rig.** The session autoload stores the chosen variant before the map loads. Ivo's presentation script installs the selected GLB mesh and skin on the existing `Skeleton3D`. Preparation checks the relative skeleton transform, bone names and parent hierarchy, then rebuilds the skin bindings by name. A failed compatibility check leaves the base presentation available.
- **Scale and collision.** The integration keeps the playable actor's transform, movement controller and capsule collision. Its damage-receiving `Area3D` uses the same capsule shape resource independently of the rendered mesh. The visual lab separately normalizes the display models to the same height to compare proportions under matched framing.
- **Animation.** The adapter applies rest-pose differences to local position and rotation keys in copies of the inherited animation clips. Clip duration, key times and sword draw and sheath events retain their original timing. The presentation script also offsets the sheath mount for the change in hip height.
- **Sword reach.** During active swings, the selected V2 uses the V1 wrist trajectory as the target of a two-segment arm correction. A bounded torso adjustment supports extended poses, and the correction blends around the active interval. The visible weapon's base and tip still drive the hit-detection sweep.
- **Deformation.** Local weight changes addressed the shoulders, elbows, wrists, coat and feet. The refinement comparison checked equivalent poses while holding mesh positions, normals, UVs and bind data constant.

## 5. Developer Contributions

The integration record credits Klebereson Silva Aragão with choosing the playable V2 variant. The checkpoint records his confirmation of menu navigation, model comparison, the playable lab, control response and the chosen model's appearance. The continuation records a preserved pre-refinement checkpoint and identifies the V1 start option as the in-build comparison path.

## 6. AI-Assisted Contributions

Klebereson describes Codex as support for implementation, troubleshooting, documentation and tests under his direction and validation. The project records establish that workflow at project level. Authorship of individual integration changes still requires confirmation. The art baseline separately identifies TRELLIS output among the V2 source references, and the animation and rigging workflow retains Mixamo-derived resources. [Credits](../CREDITS.md)

## 7. Testing and Validation

The archived Godot 4.8 regression uses the real menu, both model choices and the existing map transitions. It records 43 checks with zero assertion failures, including the V2 route from the Praça into the Clareira and Mina and back, plus the presence of one animator and one sword on the selected actor. Archived field and clearing checks cover all three combo strikes after the reach and sheath changes. The Blender comparison evaluates deformation across running, armed stance, attack and dodge poses. These are prior results reviewed in the workspace. [Testing and QA](../docs/testing-and-qa.md)

## 8. Results

The selected Ivo V2 variant is available throughout the three-map adventure, with Ivo V1 selectable in a new session. The post-fix field and clearing records confirm the three combo strikes with the existing active window and damage values. The Blender comparison shows reduced stretching across the sampled clips and the disappearance of an unwanted projection behind the boot in the sampled dodge pose. Strong elbow bends and some fabric intersections remain visible. The exploratory 30 Hz physics suite also reproduces the same marginal sword miss with both protagonists.

## 9. Lessons Learned

Replacing the mesh can change gameplay when retargeted bone motion moves a weapon that supplies the hit-detection markers. The V1 comparison exposed that drift under the same attack timings. Separate checks for deformation, capsule contact, animation events and the visible blade path helped identify which fixes belonged in the weights, the attachment or the swing correction.

## 10. Future Improvements

Review elbow and coat deformation in extreme poses and exercise sword and sheath contacts on sloped ground. The one-braid mesh and secondary movement for the scarf and medallion remain in separate experiments. Facial deformation awaits geometry that can support blinking and changes around the mouth. [Development roadmap](../ROADMAP.md)
