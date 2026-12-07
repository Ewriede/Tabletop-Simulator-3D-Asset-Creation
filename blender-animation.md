# Tutorial 1: Animating a Model in Blender

[Back to the tutorial index](README.md) | [Next: Importing into Tabletop Simulator](tabletop-import.md)

This tutorial starts with an existing 3D model and shows how to create animations for its moving parts. It uses object-based animation, which works especially well for rigid mechanical parts. A deforming character will usually need an armature and skin weights instead.

## Step 1: Import and inspect the model

1. Open Blender and create a new project.
2. Choose **File > Import** and select the format of your model (for example, FBX or OBJ).
3. Select the model and press `N` to inspect its transform values. Check the size and orientation.
4. Switch to Material Preview to check textures. If files are missing, use **File > External Data > Find Missing Files** and point Blender to the texture folder.
5. Save a working copy as a `.blend` file before making changes.

For a new, unanimated model, apply rotation and scale where appropriate using `Ctrl+A > Rotation & Scale`. Avoid doing this blindly on an existing animated or rigged hierarchy; it can change animation behavior.

## Step 2: Separate the parts that need to move

A model that imports as one mesh cannot have individual rigid pieces animated as separate objects until those pieces are separated.

1. Select the mesh and press `Tab` to enter Edit Mode.
2. Hover over a disconnected piece and press `L` to select its linked geometry, or manually select the required faces.
3. Press `P` and choose **Selection** to separate that geometry into a new object.
4. Return to Object Mode with `Tab`.
5. Rename the new object in the Outliner. Repeat for the other moving pieces.

Examples include a left arm, right arm, a rotating head, a door or a set of legs. Do not separate parts that should always move together unless you need a parent-child relationship between them.

## Step 3: Position the origin (pivot) of each moving part

An object's origin determines where it rotates in Object Mode. If an arm rotates around its center rather than its joint, the origin is probably in the wrong place.

1. Select the moving object and enter Edit Mode.
2. Select geometry at the desired hinge or joint position.
3. Press `Shift+S` and choose **Cursor to Selected** to move the 3D Cursor to that position. If needed, adjust the cursor manually to the exact pivot.
4. Return to Object Mode.
5. Select **Object > Set Origin > Origin to 3D Cursor**.
6. Test with `R` and an axis such as `X`, `Y` or `Z`. Undo the test rotation.

A visible hinge mesh is not required for animation. A moving object can rotate directly around its own origin; alternatively, parent it to an Empty positioned at the joint.

## Step 4: Organize the hierarchy

Parenting lets multiple objects move together without merging their meshes.

1. Place the 3D Cursor at the intended model base or center.
2. Add an Empty using `Shift+A > Empty > Plain Axes`. Name it `Model_Root`.
3. Select the child object(s), then `Shift`-select the intended parent last.
4. Press `Ctrl+P` and choose **Object (Keep Transform)**.
5. Verify the resulting hierarchy in the Outliner.

Example:

```text
Model_Root
  Body
    Left_Arm
      Left_Hand
    Right_Arm
    Front_Leg
    Rear_Leg
```

Rotating the body now moves its children; rotating an arm independently does not move the body. Parent parts according to the movements required, not simply because they are nearby. Use unique names and keep the hierarchy stable after animation begins.

## Step 5: Create your first animation with keyframes

1. Open the **Animation** workspace. Set the frame rate in Output Properties to 30 FPS (or another consistent value).
2. Set the timeline to frame 1 and pose the moving part in its starting position.
3. Hover over the 3D Viewport and press `I` to insert a keyframe using the available keying set. Alternatively, hover over the specific Location or Rotation property in the `N` panel and press `I` to key that property directly.
4. Move to frame 15. Rotate (`R`) or move (`G`) the object to a new pose and key the changed properties.
5. Move to frame 30 and create the next pose. For a door, this may be the fully open position; for a repeating motion it may be the original pose.
6. Press `Space` to preview. Set the scene playback range to cover the animation.

Keyframes record values at specific frames. Blender fills the time between them through interpolation. Avoid keying scale if the part is not meant to resize. Keep Auto Keying off unless you deliberately want it to record edits.

## Step 6: Animate several moving parts together

For an assembly with several legs or arms, build all of the movements on the same timeline so they can be synchronized. Each separately animated object can have its own Action, but their keyframes must align in time.

Example: a two-second walking cycle at 30 FPS.

| Frame | Part A | Part B |
| --- | --- | --- |
| 1 | Starts behind body | Starts ahead of body |
| 16 | Lifts and swings forward | Pushes backward |
| 31 | Plants ahead of body | Reaches rear position |
| 46 | Pushes backward | Lifts and swings forward |
| 61 | Returns to starting pose | Returns to starting pose |

Adjust the positions and rotations to suit the actual joints and avoid clipping. For a four-legged model, use offset timing between leg groups appropriate to the intended gait. For a tabletop miniature, keep the overall root stationary so the walking motion occurs in place.

Open **Dope Sheet** to move keyframes earlier or later. Select keyframes and use `G` to shift their timing. Use the Graph Editor to inspect curves; Linear interpolation works for constant movement, while Bezier can provide acceleration and deceleration. Inspect intermediate frames, not only the keyed poses.

## Step 7: Create a smooth loop

1. Make the ending pose match the starting pose for all participating parts. Copy the first frame's keyframes and paste them at the final frame if appropriate.
2. Preview multiple repetitions. Check for sudden changes in position, rotation or speed at the seam.
3. In the Graph Editor, adjust curve handles if the movement pauses or snaps at the boundary. A Cycles modifier can help preview repetition in Blender, but it is not a substitute for setting the clip to loop in Unity.
4. For a preview of the example cycle above, play frames 1–60 to avoid holding the identical endpoint twice; keep frame 61 in the exported clip as the matching endpoint.

For a one-time motion, such as opening a compartment, the last pose may be different from the first. To close it, create a separate reversed or independently keyed motion. Test the handoff between clips.

## Step 8: Organize animation clips for export

Use one timeline with non-overlapping ranges if the model contains many independent animated objects. This makes it easier to export synchronized movement instead of accidentally assigning one object's Action to another.

Example layout at 30 FPS:

| Animation | Frame range |
| --- | --- |
| Idle | 1–30 |
| Walk | 31–91 |
| Open | 101–130 |
| Close | 131–160 |

The numbers are examples. Pose and key all relevant moving parts at each clip's boundaries so transforms do not inherit unwanted values from a previous clip. For an idle pose, repeat the pose at both endpoints. Export the full range and split the imported take into clips in Unity. Do not export gaps as part of a final clip.

If you instead use separate Actions and NLA tracks, name them clearly, verify their object assignments and export only the intended tracks. A single Action for a mesh is not automatically a complete animation for the whole assembly.

## Step 9: Export the model and animations

1. Save the Blender project and set the scene frame range to cover the intended export.
2. Select the model, its animated pieces, and every required parent or armature.
3. Choose **File > Export > FBX (.fbx)**.
4. Enable **Selected Objects** if you have selected everything required. Include Mesh and Empty objects (and Armature if used).
5. Start with the FBX axis settings Forward `-Z Forward`, Up `Y Up`, and a consistent export scale. These are common Unity starting settings, not a universal fix; test the imported orientation and size before changing other options.
6. In the animation section enable **Bake Animation**. For the single-timeline approach disable **NLA Strips** and **All Actions** so the exporter samples the evaluated timeline instead of exporting unrelated actions as separate takes. Ensure the intended animations are active and not overridden by unrelated NLA tracks.
7. Use a sampling rate of 1 frame and, if precise mechanical motion matters, a Simplify value of 0 to avoid dropping keyframes.
8. Export the FBX. Keep original texture images alongside it so they can be imported separately into Unity.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Part rotates around the wrong location | Object origin, parent pivot and local axes. |
| One part moves when another is animated | Parenting, selected objects and assigned Actions. |
| Different parts play unrelated animations | Export settings, active Actions and NLA tracks. Try the single-timeline method. |
| Model changes size during animation | Unwanted Scale keyframes; compare rest and animated values. |
| Model clips through itself | Intermediate poses, origins, timing and rotation limits. |
| Animation jumps when repeating | Start/end transforms and interpolation at the loop boundary. |

Before continuing, check that every intended animation plays correctly in Blender, the root does not drift unintentionally, and the FBX and texture files are ready.

[Next: Importing a model into Tabletop Simulator](tabletop-import.md)

Reference: [Blender animation documentation](https://docs.blender.org/manual/en/latest/animation/index.html) and [FBX export documentation](https://docs.blender.org/manual/en/latest/addons/import_export/scene_fbx.html).
