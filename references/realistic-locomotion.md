# Realistic walk, run and jump, scripted

For a stylised character that has to move like a person. Use this instead of `cartoon-animation.md` when the brief says realistic, grounded or game-quality.

## One performance, many cameras
- Animate the whole action once, unbroken (walk, look, accelerate, jump, land, run on). Then place cameras on it and cut on the action. Separate two-second poses never join up.
- Drive everything from one phase value that counts strides. Right foot lands on whole numbers, left on halves. Speed changes only bend the phase curve, so feet and arms can't drift apart.

## Legs
- Check knee angle against human data, not by eye. Walk: about 9 degrees in mid-stance and 53 in mid-swing, with one clean bend per step. Run: about 20 at contact, 48 in stance, 119 in swing. A knee held at 30 to 40 through a walk reads as creeping.
- Fit the foot path and hip height together with least squares to those angles, and penalise frame-to-frame jerk in the same fit. Fitting angles alone gives a foot that whips at toe-off.
- Plant the foot in world space. Slip should be under 3 mm a frame.
- Ease a swinging foot back towards the hip as the leg nears full length. A leg that locks straight pops.

## Jumps
- Hip height is one continuous curve: crouch, push, free fall, absorb, recover. The push must end at the speed free fall needs, which is `g * airtime / 2`, less any drop spread over the flight. If the hips jump from slow to fast in one frame he looks launched.
- Free fall is a real parabola. Airtime sets the height.
- Absorb over three to four frames, with speed fading out as a square. Longer turns a running landing into a squat.
- Keep the legs changing in the air. Lead leg reaches, trail leg tucks, chest leans over the obstacle, arms oppose. A fixed knee angle in flight looks like sitting.
- Measure the lowest shoe vertex over the obstacle on every frame.

## Life
- Add slow, small, unrelated drift to chest, hips, head and arm swing so no two strides match.
- Let forearm and hand trail the upper arm by one to three frames.

## Finding pops
- Take each joint angle and each limb end relative to the hips, and compute the third difference per frame. Print the median and the worst six frames. Anything over about ten times the median is usually visible.
- Then look at side, three-quarter, front and back strips. Numbers find pops and pictures find bad poses.

## Sliding over or vaulting an obstacle
- Leave it facing the direction of travel, feet first. Turning back towards the obstacle on the way off drags the legs and anything carried through it.
- Cast rays down onto the surface every frame and print the gap for shoes, clothes and hips separately. Lift the legs until they clear the edge, then let them drop.
- Land on one foot and take one or two real steps to lose the speed. A dead stop on both feet looks weightless.
- Lean back at first, then let the chest come forward as the feet leave the edge.

## Gestures to camera
- A finger or fist aimed straight down the lens collapses into a lump. Pick a gesture with a clear outline from that angle, held beside the head against a plain background.
- Spread the legs when the soles face the lens, or they hide the chest.

## Sitting, kneeling and handling props

- Key every contact (door frame, wheel, table, handle) in world space, then convert to body space. A contact keyed relative to the body drifts with it.
- Give both hands a job. One works, the other braces on the nearest surface. An idle arm hangs out stiffly and reads as awkward.
- Check shoulder-to-target distance per frame against arm length. If the target is out of reach, move the target or the body, not the solver.
- Grip a horizontal handle from above with the palm facing back and the elbow out. Wrong palm direction shows as a snapped wrist.
- To slow an action that was keyed too fast, remap time with a monotone curve instead of re-keying. Keep music-locked frames at a fixed offset.
- Helper functions created inside a frame loop must bind that frame's values as default arguments (Python closures bind late).
