# Example 02: 3D Boss Arena Map

**User prompt:** "Make a medieval stone courtyard boss arena that runs well on mobile."

## Before (Without `esquisse`)
The AI assumes pillars, torches, arches, and floor slabs already exist, places noisy rough wall bricks on the floor (hiding dark characters), and dumps lighting + collisions + props in one turn.

## After (With `esquisse` - 1 Screen)

**1. What We Have**
- **Have:** Target is mobile, fixed elevated camera, 1v1 boss arena.
- **Missing:** Verified modular pillar/arch/torch prefabs and seamless floor texture.
- **Placeholder:** Untextured greybox floor, outer rim blocks, and marker cylinders for Stage 1.

**2. Rough Sketch (Visual / 3D - `1U` = player height)**
- Playable floor: Flat `18U` square (`Y = 0`), zero center obstacles; boss is `2.5U` with `3U` edge clearance.
- **70 / 20 / 10:** 70% quiet low-contrast stone floor, 20% outer wall/pillar rim, 10% warm torches and attack telegraphs.
- Sightline rule: Keep the camera-facing side open or low so nothing blocks the fighter.

**3. Top Traps and Stage 1 Check**
- Trap 1: Busy dark brick textures on the floor swallow dark characters and VFX.
- Trap 2: Black crushed shadows erase silhouettes near outer walls.
- **Stage 1 scope:** Greybox layout and camera framing only. **Pass Gate:** Zero clipping, `3U` clearance verified, and player/boss silhouettes readable in grayscale. *(Stage 2/3 deferred until pass.)*

**4. Go or Tweak?**
Reply **GO** to start Stage 1 (greybox layout check), or name the one ratio/direction to tweak.
