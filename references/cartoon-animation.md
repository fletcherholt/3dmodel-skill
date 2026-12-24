# Hand-keyed cartoon animation in Blender, scripted

For films that should feel like a drawn cartoon rather than a rig playing clips. Everything here runs headless and renders on ones (a new drawing every frame at 24 fps).

## Why motion looks ready-made
- Library or captured clips have even timing and no opinion. Slowing or layering them does not fix that. Key the poses by hand for each shot.
- Every part arriving on the same frame reads as a robot. Offset them: hips lead, then chest, shoulder, elbow, hand, with the head on its own clock. One to three frames each is enough.

## One move
1. Wind-up: a small move the other way, 3 to 6 frames.
2. Snap: 3 to 5 frames to reach the pose. Most of the distance goes in the first two.
3. Overshoot by 10 to 20 per cent, then settle over 6 to 10 frames.
4. Hold, but alive: breathing, a slow drift, hair and cloth still catching up. A frozen hold reads as a paused video.

Write a keyframe as `(frame, pose, options)` with duration, wind-up, overshoot and settle as options, and let one function build the curves. Poses then stay readable and can be mirrored.

## Hitting music
- The hand must be visually there on the beat, so the pose has to start before it. With staggered arrival the hand lands about two frames after the keyed frame. Move the whole performance two frames earlier and leave the drawn effects on the beat.
- Check it in a strip of consecutive frames round each hit. In a sheet that samples every fifth frame this fault is invisible.

## Making gestures readable
- Silhouette first. A raised hand in front of the chest or hair disappears; move it clear of the body, and grow it 25 to 60 per cent on the pose.
- Scale hands and shoes up as they come at a wide lens. Go further than seems sensible.
- Attach a drawn effect to the real position of the hand bone on that frame. Typed-in coordinates drift as soon as the pose changes.

## Smears
- Only on frames where the part travels too far to read, roughly a hand's width or more a frame.
- Start at the middle of the palm, not the wrist, and end on the current frame. Starting at the wrist looks like a severed piece.
- Two flat tones taken from the character as seen on screen: a wide shade tone with a lit tone inside it, broken into five or six tapering streaks. No ink outline.
- Emission colours shift through the view transform. Render, sample the smear and the lit skin, then correct the input colour until they match.

## Squash and stretch
- Keep the volume: scale one axis by `s` and the other two by `s ** -0.5`.
- Use it on cars, buildings and background characters too, not only the lead. A car can wind back, stretch on launch and squash on braking.
- Drive it from the action: stretch along the direction of travel, squash on contact for two or three frames, then a damped wobble.

## Drawn effects as geometry
- Impact stars, shock rings and speed lines can be flat emission meshes facing the camera, a new shape on every frame, with shadows off. They sit in depth, so characters can pass in front.
- Impact star: past full size on the first or second frame, then break into flying shards. Six or seven frames in total.
- Full-frame two-colour impact frames: two frames each, and only on the few biggest hits.

## Flat inked look
- Two shading bands, a coloured shadow and one hard rim light. Ink from an inverted hull that keeps its width on screen.
- Tie the key light to the camera for travelling shots, so the lead always has a lit side and a shadow side.
- Banded skies drawn as wavy stripes hold up better than gradients beside flat characters.
- Use one style for the whole film. A soft first half beside an inked second half looks like two projects.

## Give every shot an ending
- If the last half second is something small leaving an empty frame, add a last beat: a brake, a look back, an exit past the lens. It gives the cut something to land on.

## Reviewing
- Strips of consecutive frames for hits, every fourth or fifth frame for staging, and larger single frames for composition. Each finds faults the others hide.
- A one-frame pop detector (difference to both neighbours, compared with the neighbours' difference to each other) finds broken frames in minutes. Impact stars will trip it on purpose.
