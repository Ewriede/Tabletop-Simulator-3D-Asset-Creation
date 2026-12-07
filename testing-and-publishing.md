# Tutorial 3: Testing and Publishing a Model

[Back to the tutorial index](README.md) | [Previous: Tabletop Simulator import](tabletop-import.md)

This tutorial explains how to check a custom object after importing it into Tabletop Simulator and prepare it for a Steam Workshop release. It is a general testing procedure, not a record of tests already completed.

## Step 1: Verify the model in Blender and Unity

Preview the whole animation timeline in Blender. Then import the FBX into Unity and preview every clip separately. Check the first and final poses and at least a few intermediate poses in each clip.

Use this checklist:

- [ ] All intended moving parts are present and move independently or together as expected.
- [ ] Pivot points are correct and the geometry does not clip excessively.
- [ ] The model remains the same size and orientation between compatible animations.
- [ ] Repeating motions play continuously for several cycles.
- [ ] One-time motions play once and end or return to the correct state.
- [ ] The model's materials and textures appear correctly.
- [ ] The root remains stationary for in-place animations.

### Fixing sudden changes in size or orientation

1. Identify the exact clip and object that changes in Unity.
2. Inspect its transform in the normal pose and while the clip is playing.
3. Check the corresponding Blender object's Location, Rotation and Scale curves in the Graph Editor. Remove or correct only unintended keyframes. Keep necessary parent transforms intact.
4. Export again using consistent units and axis settings. If all clips play correctly but the entire model is still rotated or sized incorrectly, use an unanimated Unity parent to correct the whole assembly.
5. Reimport, preview and rebuild the bundle. Avoid repeatedly correcting a keyed object's Inspector transform; the animation may overwrite it again.

### Fixing a loop that plays only once

1. Verify the initial and final poses match for a repeating action.
2. Check the Unity clip's loop/wrap setting.
3. If you use an Animator Controller during testing, check for automatic outgoing transitions that stop the motion even though the clip loops.
4. Verify the final TTS effect is in the Looping Effects list rather than the Trigger Effects list.
5. Test switching from idle to movement, back to idle, and back to movement several times.

## Step 2: Test inside Tabletop Simulator

Import the most recent bundle into a clean game. Make sure the object is actually using the latest asset URL rather than a previous cached build.

- [ ] The object spawns upright and at a useful tabletop scale.
- [ ] It can be selected, picked up, moved and placed on a surface.
- [ ] Colliders do not make it float or interfere with neighboring miniatures.
- [ ] All intended effects appear in the right-click menu.
- [ ] Animations function while the object is locked or unlocked as intended.
- [ ] Saving and reloading the game preserves the asset references.
- [ ] Duplicating the object works without breaking animations.
- [ ] A second player can load the model and see the effects in a multiplayer game.

If the multiplayer test fails, confirm that all required files are hosted on Steam Cloud or another accessible host. Test from a second client that does not already have the asset cached. Save the game after updating URLs.

## Step 3: Prepare the Workshop content

1. Confirm that you have permission to redistribute the mesh, textures, sounds and other included assets. Check the original licenses and keep creator attribution. A downloadable asset is not necessarily licensed for redistribution.
2. Create a clean demonstration game containing the completed model and any useful examples. Avoid unrelated models and dependencies.
3. Save the game under a descriptive name through the Games / Save & Load menu.
4. Capture a thumbnail and screenshots of the actual object, preferably showing the default pose and the available motions.
5. Write a concise description explaining the object, how to access its effects, supported features and asset credits.

Example description (replace the bracketed fields):

```text
[Model name] - Animated Tabletop Object

A custom model for Tabletop Simulator, prepared in Blender and
packaged using Unity AssetBundles.

Features:
- [List only tested features]
- [List available animation effects]

To use the animations, right-click the object and choose an effect
from its animation/effects menu.

Credits: [Model and texture sources, creator names, license details]
```

## Step 4: Publish to Steam Workshop

1. Load your saved demonstration game in Tabletop Simulator.
2. In the classic interface, open **Upload > Workshop Upload**. Look for the equivalent Workshop publishing menu if your interface differs.
3. Enter the title, description, thumbnail, relevant tags and player count if requested.
4. Upload the thumbnail to Steam Cloud when prompted.
5. Create the Workshop item and open its Steam listing.
6. Keep visibility private/hidden until you verify the listing and model. When the tests pass and redistribution permissions are confirmed, change visibility to Public if you wish to share it publicly.
7. Copy the Workshop page URL. If you maintain a GitHub project, add the link to its README so readers can find the published model.

To update an existing item, use the Workshop update option rather than creating another listing. Publish a revised game save with the updated asset references, describe changes and test the item again.

## Final release checklist

- [ ] Blender source project saved and backed up.
- [ ] FBX, textures and Unity prefab organized.
- [ ] Final AssetBundle built and cloud-hosted.
- [ ] Single-player and multiplayer tests completed.
- [ ] Redistribution permission and credits checked.
- [ ] Workshop listing, thumbnail and instructions ready.
- [ ] Published listing verified and link recorded.

Reference: [Steam Workshop publishing guide](https://kb.tabletopsimulator.com/custom-content/steam-workshop/) and [Cloud Manager](https://kb.tabletopsimulator.com/custom-content/cloud-manager/).
