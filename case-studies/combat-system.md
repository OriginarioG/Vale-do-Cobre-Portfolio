# Case Study 02 — Combat System

## 1. Context

Ivo can draw and sheath a sword, chain three attacks, and dodge in the v0.4.8 adventure. The training field provides repeatable targets. The clearing adds moving slimes, low targets, and obstacles that affect positioning and visibility.

![Ivo faces a slime marked by the diamond-shaped lock-on indicator](../media/screenshots/05-combat-lock-on.png)

*v0.4.8 gameplay capture showing the active lock-on marker and health HUD during a close-range encounter in Copper Glade.*

## 2. Problem

Damage had to follow the visible blade as Ivo moved, changed stance, and fought enemies with different heights. The V2 integration introduced a reach mismatch because the retargeted wrist took a different path during the active attack window. An earlier contact bug also showed that collision resolution could turn an idle Ivo enough to change the outcome of a strike.

## 3. Design Goals

- Make preparation, impact, and recovery readable during a fight.
- Preserve attack timing and damage across the playable Ivo variants.
- Let players circle a marked target and use the terrain to disengage.
- Make hit timing and obstruction repeatable in the training field.

## 4. Technical Approach

- Ivo's controller scales movement during drawing, sheathing, attacks, and recovery. Lock-on uses a radial and tangential movement basis around a living target. A dodge briefly removes creature bodies from Ivo's collision mask while still colliding with the world.
- A sword controller manages preparation, active frames, and recovery. Timed input buffering permits a three-strike combo. The `AnimationPlayer` advances during the physics step, and the weapon uses updated hand and sheath attachments.
- During the active window, capsule queries sample the blade across successive physics poses. An obstruction ray rejects hits through scenery, and a health-component identifier prevents duplicate damage within a swing. Slimes can react with a hurt state or defeat.
- Confirmed hits trigger hitstop, particles, and sound. The sword trail follows active blade samples, and received damage updates the health HUD. The combat lab exposes the collision volumes and attack phases.
- The contact correction preserves Ivo's facing when physics separates overlapping bodies while the player gives no movement input. For V2, the presentation adapter uses the V1 wrist trajectory as a reference and blends an arm correction around the active window. The same blade markers drive the visible weapon and hit queries.

## 5. Developer Contributions

Klebereson Silva Aragão directs the project. The integration records identify his choice of the playable V2 model, and the checkpoint records describe his review of the playable lab and control response. The available records support those decisions and review activities at the project level.

## 6. AI-Assisted Contributions

Codex supported implementation, troubleshooting, documentation, and testing under the developer's direction. Project records establish that workflow at the project level. Attribution of individual combat changes requires the developer's review.

## 7. Testing and Validation

The archived Godot 4.8 regressions exercise sword posture, combo timing, exposed and obstructed targets, hitstop, damage, survival, and clearing encounters. The final V2 sword, field, and clearing runs after the sheath adjustment recorded zero assertion failures. The focus suite exercised target switching, direction changes, dodges, and sword hits. [Testing and QA](../docs/testing-and-qa.md)

## 8. Results

The documented field and clearing runs confirmed all three combo strikes after the V2 reach adjustment. Archived focus runs recorded 46 successful checks out of 46 at the default 60 Hz physics rate for both protagonists. The 30 Hz physics run missed one marginal strike for both variants. The same edge case appears in the archived v0.4.7 reproduction.

## 9. Lessons Learned

Manual animation advancement gives the attack logic a consistent pose and a known timing interval to sample. Sweeping between two poses helps cover travel between ticks, while the recorded 30 Hz edge case shows that the blade can still follow a curved trajectory between those samples. A stable idle facing also keeps physics correction from turning a deliberate attack.

## 10. Future Improvements

The development notes call for dedicated directional movement and dodge clips. Further validation can check low-target reach with physical controllers and on slopes. If lower physics rates become a target, a focused test could compare finer animation sampling against the documented missed strike.
