<p align="center">
  <img src="docs/logo.png" alt="SkyFall Engine logo" width="320">
</p>

# SkyFall Engine

**A Roblox Studio-style game engine, scripted in Luau, for making your own games for Steam and itch.io.**

SkyFall Engine is an independent, MIT-licensed fork of [Godot Engine](https://godotengine.org) 4.8. It keeps Godot's renderer, physics, importers and exporters, and adds the workflow that millions of Roblox creators already know: an Explorer, a Properties panel, services like `Workspace`, `Players` and `TweenService`, and the Instance API, all scripted in **Luau**.

The goal is simple: if you learned to make games on Roblox, you should be able to take those skills and your Luau code and ship a standalone game you own and can sell.

> **Status:** early development. The source code will be published in this repository soon. This README tracks progress and upcoming releases.

<p align="center">
  <img src="docs/screenshots/editor.png" alt="SkyFall Engine editor with Explorer, Properties and the 3D viewport" width="100%">
</p>

---

## Why SkyFall?

- **Familiar workflow.** Explorer, Properties, a ribbon toolbar, Workspace, StarterPlayer, StarterGui, Lighting, ReplicatedStorage and more.
- **Luau scripting.** A native Luau VM is built into the engine, with an Instance API that mirrors the names Roblox creators already use.
- **Your games, your platform.** Export standalone single-player games for Windows, ready for Steam or itch.io. No platform fees, and no account or internet connection required.
- **Open source.** MIT license, built on Godot. All original licenses and credits are kept.

---

## What works today

### Scripting (Luau)
- Native Luau VM with `Script`, `LocalScript` and `ModuleScript`
- Instance API: `Instance.new`, `FindFirstChild`, `GetChildren`, attributes, events and property changes
- `task` library, signals, BindableEvents and BindableFunctions, Remotes in local loopback
- Services: `TweenService`, `RunService`, `UserInputService`, `ContextActionService`, `DataStoreService` (local saves), `Debris`, `HttpService`, `SoundService` and more
- Native script editor with autocompletion and API help

### World and physics
- Parts, MeshParts, wedges, models, unions and CSG
- Raycasts, shapecasts, overlaps, `Touched`, anchoring, mass and impulses
- Constraints: Hinge, BallSocket, Prismatic, Rope, Rod, Spring, Weld and Motor6D
- Terrain with voxel tools: add, subtract, grow, erode, smooth, flatten, paint and generate

### Characters and animation
- Humanoid with R6 and R15 rigs, an editable Animate script, climbing, swimming and respawning
- Tools, Backpack and SpawnLocations
- A Blender-style animation editor with timeline, curves, easing styles, keyframes, poses and actions
- FBX, GLB and GLTF model import, including rigged models

### Visuals
- Lighting with full control of shadows, time of day, fog, glow, exposure and presets (Realistic, Soft, Cartoon, Anime, Retro, Horror, Night and more)
- Beams, Trails, particles, Fire, Smoke, Sparkles, Highlights and Explosions
- Point, Spot and Surface lights with in-editor direction gizmos
- Post-processing: bloom, color correction, depth of field and sun rays
- Automatic performance features: static batching, occluders and draw distance

### UI
- ScreenGui, Frames, TextLabels, Buttons, ImageLabels, ScrollingFrames and ViewportFrames
- UI modifiers: UICorner, UIStroke, UIGradient, layouts, padding and constraints
- A visual GUI designer

### Editor
- Roblox Studio-like interface: ribbon toolbar, Explorer, Properties and a custom window frame
- Move, rotate and scale tools with snapping, multi-select and grouping
- Customizable shortcuts
- Local Toolbox, scene manager and crash recovery
- **SkyFall Hub**, a start screen with recent games, templates and an archive

### Export
- Custom Windows runtime templates: exported games run without the editor installed
- Export preflight checks and automatic legal notices

---

## Screenshots

### Editor
Explorer, Properties, ribbon toolbar and the 3D viewport with move, rotate and scale tools.

![Editor](docs/screenshots/editor.png)

### Lighting
Full control over time of day, sun, moon, shadows, ambient light, fog and post-processing, with presets.

![Lighting properties](docs/screenshots/lighting.png)

### Luau scripting
A native Luau script editor with syntax highlighting, autocompletion and familiar services like `TweenService`.

![Luau script editor](docs/screenshots/scripting.png)

### Animation editor
A Blender-style animation editor with a dope sheet, curves, keyframes, poses and actions for rigged models.

![Animation editor](docs/screenshots/animation.png)

### SkyFall Hub
The start screen: recent games, templates, archive and one-click game creation.

![SkyFall Hub](docs/screenshots/hub.png)

---

## Roadmap

| Area | Planned |
|---|---|
| Platforms | Steam integration (achievements, cloud saves), itch.io uploads, per-project platform settings |
| Scripting | Luau debugger with breakpoints, Command Bar, plugin API |
| API parity | Remaining constraints, Teleport/Badge/MemoryStore-style services, localization |
| Animation | IK, animation markers, onion skinning |
| Editor | Output with clickable traces, graphics quality menu, in-game profiler |
| Export | Linux and mobile targets |
| Docs | Getting-started guide and a migration guide for Roblox creators |

---

## Upcoming releases

1. **Source code**: the full engine and editor source, with build instructions for Windows.
2. **Showcase**: videos of the editor, the hub and sample games.
3. **First alpha build**: a downloadable Windows build of the editor with sample templates.
4. **Documentation**: API reference and tutorials.

Star or watch this repository to follow along.

---

## License and credits

SkyFall Engine is released under the **MIT License**.

- Based on [Godot Engine](https://github.com/godotengine/godot) (MIT). Original copyright notices and authors are preserved.
- [Luau](https://github.com/luau-lang/luau) (MIT) is used as the scripting language.
- Editor icons by [Lucide](https://lucide.dev) (ISC).

SkyFall Engine is **not affiliated with or endorsed by Roblox Corporation**. It only mirrors API names so Luau code stays familiar.

This project is developed with AI assistance (Claude by Anthropic).
