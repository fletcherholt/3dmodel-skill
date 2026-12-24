# Rendering animation headless with Blender EEVEE (5.x)

Lessons from producing a full film in 4K on an 8 GB Apple Silicon laptop.

## Find the real cost before cutting quality
- Time it as animation (`render(animation=True)` over a few frames), not as single stills. A still carries about 2 seconds of set-up and hides the answer.
- If halving the sample count changes nothing, the time is not in sampling. Log `render_pre`, `frame_change_pre` and `render_stats` handler times inside one frame to see where it goes.
- Usual culprit: soft area-light shadows. Leave shadows on for the sun and one key light, turn them off on fill and rim lights, and raise `shadow_maximum_resolution` (coarser). One scene went from 16 s to under 5 s a frame at 4K with no visible change.
- Duplicate textures from appended files cost memory. Remap them to one copy.
- Render at 25% with half the frames (`frame_step=2`) for motion review. Swap to full quality only when the motion is approved.

## Faults that only appear in a sequence
- "Shadow buffer full" is printed, not raised. Shadows then drop out for single frames and look like coloured flashes. Count that line in every log. Fix: stop distant scenery casting shadows and set a coarser sun shadow resolution.
- Single frames can lose a colour channel or go black on lit surfaces, with nothing logged, more often when the machine is busy. That pattern is a NaN from a light reading. Guard every Shader to RGB output with Vector Math Maximum 0, then Minimum 60. Tested on Metal: an unguarded NaN blacks out the channel, a guarded one does not.
- Never run a second GPU job beside the render.
- The first frame may render before shaders finish compiling. Render a small throwaway frame first.

## Check every frame automatically
- Compare each final frame, shrunk to 64x36, with the low-res preview of the same frame: mean difference, per-channel mean and share of black pixels. Allow more where the neighbouring previews differ, or fast camera moves give false alarms.
- Test the checker on real broken frames you kept, so you know it catches them.
- Delete only the frames that fail and re-render with overwrite off, so a run can resume.

## Measure motion with numbers
- Foot slide: horizontal toe movement while the toe is within about 1 cm of its lowest point. Single-frame peaks at lift-off and landing are normal; look at the frames in between.
- Camera: largest change in turn and travel from one frame to the next. A smooth move has tiny changes.
- Passing traffic: compute where each vehicle crosses the camera line and put the lens in the real gap.
