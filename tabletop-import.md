# Tutorial 2: Importing a Model into Tabletop Simulator

[Back to the tutorial index](README.md) | [Previous: Blender animation](blender-animation.md)

This tutorial takes a prepared 3D model and brings it into Tabletop Simulator (TTS). An animated model uses Unity to build a custom AssetBundle. If your model has no animations or special effects, the direct OBJ method below may be sufficient.

## Option A: Import a static model directly

1. In Blender, select the model and export it as a Wavefront OBJ (`.obj`). Include the required mesh and UVs.
2. Prepare the diffuse/color texture as a supported image file. A direct Custom Model has fewer material options than a Unity AssetBundle.
3. Open TTS, create a game, then choose **Objects > Components > Custom > Model** (the exact menu label can vary by interface version).
4. Choose the OBJ mesh and texture files. Select Cloud instead of Local if the model needs to be shared.
5. Set the object type and import it. Check size, appearance and collision behavior.

For details, see [Custom Model](https://kb.tabletopsimulator.com/custom-content/custom-model/). Use Option B for animated objects.

## Option B: Import an animated model using Unity

### Step 1: Set up the Unity AssetBundle project

1. Visit the [official TTS AssetBundle instructions](https://kb.tabletopsimulator.com/custom-content/custom-assetbundle/).
2. Install Unity Hub and the specific Unity editor version listed on that page. At the time this guide was prepared, it listed `6000.0.62f1`; follow the current official requirement rather than assuming the latest version works.
3. Install the Windows, macOS and Linux build support requested by the guide.
4. Download the official project using the GitHub link on that page. Extract the ZIP file.
5. In Unity Hub, add/open the extracted project folder. Wait for asset importing and compilation to finish.
6. Find the sample prefabs in the project. They are useful references for the supplied TTS components.

Do not start from a random empty Unity project: the official project includes the required AssetBundle build tools and effects scripts.

### Step 2: Import your model and textures

1. In Unity's Project window, create a folder under `Assets`, for example `MyModel`.
2. Drag the exported FBX and original texture images into this folder. Create subfolders if desired.
3. Select the FBX and inspect its Model import settings, including Scale Factor and axis conversion. Apply changes and check its preview.
4. Drag the FBX into the Hierarchy and inspect it in the Scene view.
5. Expand the imported hierarchy. Confirm that moving parts and parent objects are present and named correctly.

Do not reorganize the internal animated hierarchy unnecessarily: animation bindings use object paths. If overall orientation or size needs correction, a separate non-animated parent is usually safer.

### Step 3: Set up the materials

Texture images and Unity materials are different assets. A texture provides image data; a material defines how the surface uses those images and responds to light.

1. In the Project window, right-click and choose **Create > Material**.
2. Choose a supported shader (for example, Standard in a compatible Built-in Render Pipeline project). Avoid unsupported custom shaders.
3. Assign the appropriate textures to its slots.
4. Select the model's Mesh Renderer or Skinned Mesh Renderer and drag the new material into the correct material slot. Repeat for each distinct surface.
5. Inspect the model in the Scene view under lighting. For embedded materials, the FBX Materials tab can help extract or remap them instead of recreating everything.

| Texture file type | Typical Unity Standard shader use |
| --- | --- |
| Base Color / Diffuse / Albedo | Albedo |
| Normal | Normal Map (set the texture import type to Normal Map) |
| Metallic | Metallic map; check its packed channels |
| Roughness | Convert to smoothness where required (smoothness = 1 - roughness) |
| Ambient Occlusion | Occlusion |
| Emissive | Emission, enabled on the material |

Not every model supplies every texture. Use the available maps and the shader's expected channel layout rather than guessing. In the Standard metallic workflow, smoothness may need to be packed into the alpha channel of the metallic map or another configured source. A pink model often indicates a shader problem rather than a missing texture.

### Step 4: Configure the imported animation clips

1. Select the FBX. On the **Rig** tab choose the animation type suited to your playback method. For the official TTS Animation-component route below, use **Legacy** if the effect references a Unity `Animation` component. Generic is suitable for non-humanoid Animator Controller workflows, but is not a drop-in replacement for Legacy clips.
2. On the **Animation** tab enable Import Animation.
3. If you exported a single continuous take, add clips and set their start/end frames to match your Blender ranges. Unity's imported frame numbering can differ, so verify using the preview.
4. Name the clips clearly: `Idle`, `Walk`, `Open`, `Close`, or other descriptive names.
5. Configure repeating clips to loop (Wrap Mode = Loop for Legacy where available; Loop Time for Animator clips). Configure one-shot clips to play once. Apply the settings.
6. Preview each clip. Check that the model stays upright, maintains its size, and moves the intended objects.

### Step 5: Choose the playback method and set up TTS effects

A Unity Animator Controller can be useful for testing transitions. However, a controller alone does not automatically create selectable animations in Tabletop Simulator. Use the supplied effect component and inspect the official sample prefab to verify which playback component your project expects.

The official TTS video tutorial uses a Unity **Animation** component (Legacy) alongside **TTSAssetBundleEffects**. Here is that route:

1. On the model object that owns the animated hierarchy, add an `Animation` component if one is not already present. Do not leave an Animator and Animation component competing to animate the same transforms.
2. Add your imported Legacy clips to the component's Animations list. Set `Idle` (or your desired default) as the default clip and enable Play Automatically if appropriate.
3. Set Culling Type to Always Animate if available, so animations continue reliably.
4. Add `TTSAssetBundleEffects` as shown by the official project examples. Expand the Looping Effects section and add entries for the idle and other repeatable motions.
5. Give each entry a readable label, assign the model's Animation component to its animation reference, and enter the exact clip name recognized by that component.
6. Use Trigger Effects for motions that should run once. Configure clip wrap mode and effect duration appropriately. Test what pose or looping effect resumes after a trigger.

| Effect label | Clip | Effect type |
| --- | --- | --- |
| Idle | Idle | Looping |
| Walk | Walk | Looping |
| Open | Open | Trigger (example) |
| Close | Close | Trigger (example) |

A looping effect continues until another looping effect replaces it. For persistent open/closed states, consider separate idle loops for each pose instead of relying on a one-time trigger to hold the final pose.

If you choose to use an Animator Controller during development, create states for the clips, set Idle as the default, and use explicit conditions for movement transitions. Do not create an automatic exit-time transition from a walk loop if it should continue until stopped. Disable Apply Root Motion for in-place movement. For the final TTS object, use the playback component supported by your official template; custom C# scripts cannot simply be added to run in the game.

### Step 6: Prepare the object and collider

1. Create an empty parent GameObject called `Model_Root` if you need a separate correction or collision layer. Place the imported model beneath it without changing the animated object's internal hierarchy.
2. Keep the wrapper upright and apply any needed overall size/orientation correction to an unanimated object.
3. Add simple colliders (Box, Capsule or appropriate compound colliders) so the object can be selected and placed on the tabletop. Fit them to the model's intended footprint.
4. Compare the setup with a working example prefab supplied with the official project. Avoid unnecessary physics components that conflict with TTS's handling of the object.
5. Enter Play mode and verify the model's appearance and default animation. Use the component/clip previews or test controls to inspect the other motions.

### Step 7: Build the AssetBundle

1. Drag the completed root GameObject from the Hierarchy into the Project window to create a prefab.
2. Select that prefab asset (not the scene instance). At the bottom of the Inspector find the **AssetBundle** dropdown.
3. Create a new unique bundle name, such as `my_animated_model_v1`.
4. Right-click inside the Project window and select **Build AssetBundles** from the official project's tools.
5. Locate the resulting `.unity3d` file in the project's `AssetBundles` output folder.

The FBX is an input for Unity. The `.unity3d` file is the packaged output that TTS imports. For a revised build, use a distinct versioned name or upload a new URL so you can avoid testing a cached older asset.

### Step 8: Import the AssetBundle into Tabletop Simulator

1. Launch TTS and start a clean single-player game.
2. Choose **Objects > Components > Custom > AssetBundle** in the classic interface.
3. Open the file selector in the import dialog and select your `.unity3d` file for the main bundle.
4. Choose **Cloud** when prompted for hosting if you intend to share the model. Local files are for private testing and are not available to other players.
5. Leave secondary AssetBundle empty unless you actually created a separate supported secondary bundle.
6. Select a suitable object type and physics material, then import.
7. Right-click the object to find its looping and trigger effects, and test each one.
8. Save the object using its context menu if you want to spawn it later from Saved Objects. Save the game as well if you intend to publish it to the Workshop.

## Common problems

| Problem | Suggested fix |
| --- | --- |
| Model is sideways | Check FBX axes and preview; use an unanimated wrapper for whole-model corrections. |
| Model suddenly becomes much bigger or smaller | Inspect scale curves and import units; make clip transforms consistent in Blender. |
| Textures imported but not visible | Create/remap Unity materials and assign them to renderer slots. |
| Walking stops after one cycle | Check loop or wrap settings, automatic state transitions and the TTS effect type. |
| No animation menu in TTS | Check the supplied TTS effects component, clip names and references on the built prefab. |
| Other players cannot see the model | Use cloud hosting and check that the saved game references the hosted URL. |

[Next: Testing and publishing a model](testing-and-publishing.md)

References: [TTS Custom AssetBundle guide](https://kb.tabletopsimulator.com/custom-content/custom-assetbundle/), [TTS video tutorials](https://kb.tabletopsimulator.com/getting-started/video-tutorials/) and [TTS Asset Hosting](https://kb.tabletopsimulator.com/custom-content/asset-importing/).
