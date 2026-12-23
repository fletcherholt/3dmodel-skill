# Rebuilding a generated character so it can act

A text/image-to-3D character arrives as one fused skin with painted-on eyes, mitten hands and an auto-rig. It poses, but it cannot act. This is the route from that to a proper character, all headless.

## 1. Split the sculpt by meaning

- Work from the highest-poly file the generator will give you, not the game-res one.
- Sample the texture per triangle, label triangles by colour plus position, then majority-vote the labels over the face graph to clean the edges.
- Run connected components on every label. Small stray islands (a scrap of shoe colour up inside a trouser leg) are invisible at rest and show as dark blobs through the cloth the first time a knee bends.
- Rebuild each label as its own watertight mesh with screened Poisson (pymeshlab: `threads=1`, `preclean=False`; more threads crash with "Failed to close loop").

## 2. Retopologise

- QuadriFlow refuses edges under about 0.1 mm. Scale the mesh up 50x, remesh, scale back.
- It also fails quietly on open or floating pieces. Fill holes and root loose shapes (ears, for example) into the body first.
- Fused fingers do not separate cleanly. Replace the hand with procedural capsule fingers along measured axes and blend them into the palm.

## 3. Bake and paint

- Baked images can report alpha 1 everywhere, so bake a position map and mask from that. Erode the mask, then bleed outwards, or every UV seam shows.
- Flat-coloured designs look sharper redrawn (vector shapes rasterised in UV space) than baked from a generated texture.

## 4. Face

- Model eyes as separate objects with shader-driven pupils and catchlights: the look direction becomes two driven numbers and never clips.
- Lids are domes a hair outside the eyeball. Give them a halfway shape key as well as a closed one, because a straight blend cuts through the ball.

## 5. Rig layout that survives

- Three layers: controls (keep the original bone names here so old clips still transfer), `ORG` bones that blend FK and IK, `DEF` bones that deform. Split upper arm and forearm into twist halves.
- Drivers must avoid `lambda`. Blender's safe mode rejects it and the driver silently does nothing. Write the maths inline.
- Prove the rest pose first: with every IK chain on, each deform bone must sit exactly on its rest matrix. If it does not, everything after it is wrong by the same amount.

## 6. Weights

- Heat weights give arms a grip on the chest, which drags pecs and chest art about. Hand the inner share back to the spine and shoulder, then smooth.
- Loose cloth over cloth (a cuff over a trouser leg) should copy its weights from the nearest points of the layer beneath, then fade fully to the foot at its own hem. Without the fade it lifts off the shoe in a squat.
- Pose tests worth running every time: arms overhead, arms down with a torso twist, deep squat with planted feet, heel lift with the other leg raised, and every hand shape.

## 7. Moving old clips across

- Transfer world-space rotation change from old rest to new rest, never raw local rotations.
- Then solve each limb as an exact two-bone triangle to the old wrist and ankle positions, taking the bend direction from the old elbow or knee. Feet stay planted even though proportions changed.
- Key the FK bones and the matching IK controls together so the animator can switch at any frame.
- Check the source rest pose against the new one, joint by joint, before porting anything. An axis flip shows up as limbs overreaching by metres.
- On a nearly straight leg the knee direction is noise and pops. Blend in the thigh's own facing, then lightly smooth the knee target over time. Feet do not move.

## 8. Limits that bite late

- **Never cut weights hard to N bones.** Neighbouring points keep different bones and the skin tears. Subtract the (N+1)th largest weight from all of them, clamp at zero, renormalise. Do it again for GLB, which only holds four.
- **An IK limb has no roll.** Give each IK segment a roll value and have the FK-to-IK snap fill it in, or forearms spin on every switch.
- **Test for "inside" with ray parity**, not nearest-surface normals, on closed meshes. Folded cloth at the hip gives false hits of 60 mm or more.
- **Shader-driven eyes do not export.** Paint the neutral look to a texture for GLB and FBX.
- **Reopen every export in an empty file** and compare joint positions with the source before calling it done.
