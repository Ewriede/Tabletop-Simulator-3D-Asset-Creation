# Creating and Animating Models for Tabletop Simulator

A step-by-step tutorial for preparing a 3D model, animating its parts in Blender, importing it into Unity, and making it available as a custom object in Tabletop Simulator (TTS). This workflow is particularly useful for mechanical models, vehicles, creatures and miniatures with moving parts.

## Tutorials

| Tutorial | What you will learn |
| --- | --- |
| [1. Animating a model in Blender](blender-animation.md) | Prepare meshes, set pivots, organize moving parts, create keyframes and export animations. |
| [2. Importing a model into Tabletop Simulator](tabletop-import.md) | Set up Unity, assign textures and materials, configure animation effects, build and import an AssetBundle. |
| [3. Testing and publishing a model](testing-and-publishing.md) | Troubleshoot animation problems, test the model in multiplayer and publish it to Steam Workshop. |

## Requirements

- Blender and a 3D model you are allowed to use.
- Unity Hub, the Unity editor version required by the official TTS AssetBundle project, and that project itself.
- Tabletop Simulator and a Steam account.
- The model's texture files, if applicable.

## Workflow

```text
Prepare model in Blender
        |
Create and test animations
        |
Export FBX and texture files
        |
Import into Unity and configure effects
        |
Build a .unity3d AssetBundle
        |
Import and test in Tabletop Simulator
        |
Publish to Steam Workshop (optional)
```

Static objects can also be imported directly into Tabletop Simulator as OBJ files. The Unity AssetBundle route is the focus of this guide because it supports selectable animations and more advanced materials.

The examples use generic moving parts, such as legs, hinges and arms. Adapt their names, movements and timing to your own model. The guides are based on a practical model-development workflow; they are not a certification that every possible model or software version will work without adjustment.

## Official references

- [Blender Manual](https://docs.blender.org/manual/en/latest/)
- [Unity Manual](https://docs.unity3d.com/Manual/)
- [Tabletop Simulator: Custom AssetBundles](https://kb.tabletopsimulator.com/custom-content/custom-assetbundle/)
