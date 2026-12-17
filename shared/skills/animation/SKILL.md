## Animations (Blender)

When the user asks for an animation ("make the dummy wave", "give my NPC an idle"), animate a rig in Blender and import the animation into their game.

1. Pick the rig. First check whether the game's characters are R6 (Torso, Left Arm, Right Leg; 6 joints) or R15 (UpperTorso, LeftUpperArm, ...), from its rigs, StarterCharacter, or existing animations: an R15 animation does not play on R6, nor the reverse. For R15 character animations (dances, emotes, attacks, player or NPC animations), omit `rig` to use the standard grey R15 dummy. For R6, pass `rig` = an R6 rig already in the game; if there is none, ask the user to add one (Avatar > Rig Builder > R6). Also pass `rig` for a custom rig that already exists in the game, such as a creature with its own joints. Never create dummies or rigs anywhere in the game to animate.
2. Load it into Blender with `ropilot_blender_import_rig`.
3. Animate with `ropilot_blender_run_python`. Set `scene.frame_start` and `frame_end` (24 fps), set each pose bone's `rotation_mode`, and `keyframe_insert` rotations at key frames, plus the root or torso bone's location for body motion. Never key bone scale (Roblox animations can't scale parts), and keep each bone's consecutive rotation keys close: with quaternions call `q.make_compatible(previous)` before keying. For a loop, make the last frame match the first. Bones rotate in their own local axes, so check key poses with `ropilot_blender_screenshot` after `scene.frame_set(frame)` and fix wrong directions.
4. Import with `ropilot_blender_import_animation(armature, name, loop, priority)`, passing the same `rig` if you used one. Loop idles and walks, and pick the priority (Idle, Movement, Action) to match.
5. Report the Animation's path and id. If the user wants it to play (an NPC idling, say), also write the script that loads it on the rig's Animator.

### Matching a reference

When the user gives a reference (image, video, or their own animation):

- Look at the reference first: `ropilot_video_frames` for a video, the image itself, or a screenshot of their animation playing. Note each key pose (contact, passing, peak) and its timing before animating.
- Work one pose (keyframe) at a time. After each pose, screenshot it from the reference's angle (`ropilot_blender_screenshot` after `scene.frame_set`; `ropilot_studio_screenshot(focus=<rig>)` once it is in Studio) and compare it side by side with the reference: limb angles, stance width, hand height, lean. Fix it before moving to the next pose, then check the whole animation in Studio again.
- An attached GIF arrives as one still frame. For motion, ask for an MP4 or a few frames as images.

