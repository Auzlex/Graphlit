<div align="center">
  <a href="https://github.com/z3y/Graphlit/tree/master/Docs~">
    <img alt="" height="138" src="./Docs~/images/graphlit-attribution.png">
  </a>
  <p>A node shader editor for Toon and PBR shaders<br>
  <strong>Unity 6 / URP Fork</strong> of <a href="https://github.com/z3y/Graphlit">z3y/Graphlit</a></p>
</div>

> **Note:** This is a fork of [z3y/Graphlit](https://github.com/z3y/Graphlit) primarily meant for **Unity 6** (including Unity 6.7+) and **Universal Render Pipeline (URP)** projects. While Built-In Render Pipeline support from upstream remains present, fixes and updates in this fork are focused on Unity 6 URP compatibility.

## Installation (Unity Package Manager)

### Option 1: Add via Git URL in Unity
1. Open your Unity project and go to **Window -> Package Manager**.
2. Click the **`+`** button in the top-left corner and select **Install package from git URL...** (or **Add package from git URL...**).
3. Enter the following URL and click **Install**:
   ```
   https://github.com/Auzlex/Graphlit.git
   ```

### Option 2: Add to `Packages/manifest.json`
Add the following entry to the `dependencies` section of your project's `Packages/manifest.json`:
```json
{
  "dependencies": {
    "com.z3y.graphlit": "https://github.com/Auzlex/Graphlit.git"
  }
}
```

## [Discord](https://discord.gg/bw46tKgRFT)

## Setup

- Install via the Unity Package Manager above (for the original Built-In RP / VRChat version, see [z3y's VRChat Creator Companion listing](https://z3y.github.io/vpm-package-listing/))
- To get started read the [Documentation](Docs~/)
- You can try out the shader in the [VRChat World](https://vrchat.com/home/world/wrld_6fd2e6c4-d4f2-49ea-8cf6-ce7ccb0e7111)
- Setup the project [config file](Docs~/config.md)
- Use one of the included shaders, or create your own `Assets/Create/Graphlit/Lit Graph` (double click to open in the node editor)

## Support

- If you like this project consider supporting on [Patreon](https://www.patreon.com/z3y)
- Alternatively you can use the included `Packages/Graphlit/Runtime/Graphlit Attribution` prefab in your world

## Included Shaders

- Main PBR shader created with the graph included (Recommended): `Graphlit/Lit`
- PBR shader with standard input: `Graphlit/Standard Compatible`

## Highlighted Features

### PBR Features

- Based on CoreRP, Google Filament, OpenPBR
- Custom UnityCG include with various improvements
- [Bakery](https://assetstore.unity.com/packages/tools/level-design/bakery-gpu-lightmapper-122218) Features (MonoSH, Lightmapped Specular, Bicubic Lightmap)
- [LTCGI](https://github.com/PiMaker/ltcgi), [AreaLit](https://booth.pm/ja/items/3661829)
- [Clustered BIRP](https://github.com/z3y/ClusteredBIRP)
- [VRC Light Volumes](https://github.com/REDSIM/VRCLightVolumes)
- PCF shadow filtering for point and spot lights
- Inverse square falloff
- Specular Occlusion
- Contact Hardening
- Horizon Occlusion
- Alpha To Coverage
- Energy Conservation
- Multi Bounce AO
- Micro Shadowing
- F82 metallic edge tint
- Coat
- Thin Film iridescence
- Improved [Box Projection](Docs~/udonrp.md)
- [Ray Tracing](https://github.com/z3y/VRCTrace)


### Shader Editor

- Create PBR or Toon shaders
- Full custom lighting with the Unlit graph with access to the Light Color, Direction, Shadow Attenuation and Distance Attenuation
- Outlines
- Highest quality node previews
- Register/Fetch variable nodes
- Live Preview
- Varyings Packing
- Keyword properties pass flags option
  - Reduces shader variants, code, varings and attributes for the true branch
- [Hotkeys](Docs~/hotkeys.md)

### Universal Render Pipeline

Currently not implemented:

- Dots
- Decals
- Rendering Layers
- SSAO

## Screenshots

### Example Materials

![Image](/Docs~/images/shader-ball.jpg)

### Graph

![Image](/Docs~/images/Unity_iGcR8rpLM9.png)

### Main Shader

![Image](/Docs~/images/Unity_qOcvTvZ5FS.png)

### Softer light shadows

![Image](/Docs~/images/Unity_rQ4Jf1GE8o.png)

### Live Preview

- Convert all constant nodes to properties while creating the shader to preview directly in the scene. This only affects the imported material

https://github.com/user-attachments/assets/eb1c1830-54ef-4cad-aa5b-961fc721ded8

https://github.com/z3y/MyShaderGraph/assets/33181641/ae523917-56ee-420d-90ac-a3f3afdecf82
