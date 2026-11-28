# Welcome to the OxyBrush Wiki

**OxyBrush** is a fast, lightweight, and modern open-source 3D digital sculpting application written in pure Rust with `wgpu`. Designed for artists, character sculptors, 3D printing enthusiasts, and technical directors, OxyBrush provides a focused sculpting experience with multiresolution subdivision surfaces, voxel remeshing, dynamic topology, brush stabilizers, an extensible Python plugin ecosystem, and local AI agent integration via the Model Context Protocol (MCP).

---

## Release guide

OxyBrush 4.1.3 adds branch posing and connected quad junctions to OxySpheres,
Contour strips to Retopology, and editable sculpt and paint layers across
subdivision levels. [4.1.3 release notes](https://github.com/crisprintsstuff/OxyBrush/blob/27fee7feef7dc52791635da140e23554b64ef290/docs/releases/v4.1.3.md)

## Quick Navigation

| Section | Description |
|---|---|
| **[Getting Started](Getting-Started)** | Installation guide (Windows, macOS, Linux), welcome screen tour, and your first sculpt. |
| **[Navigation & Keymaps](Navigation-&-Keymaps)** | Viewport navigation controls, Blender/Maya MMB orbit mode, pen tablet setup, and customizable keymaps. |
| **[Camera & Viewport Settings](Camera-&-Viewport-Settings)** | Perspective vs orthographic projection, matcaps, ambient occlusion, cavity shading, and wireframe views. |
| **[Sculpting & Brushes](Sculpting-&-Brushes)** | Sculpting brushes, falloffs, alphas, stroke stabilizers, and symmetry. |
| **[Subdivision Levels](Subdivision-Levels)** | Multiresolution sculpting workflow, stepping up and down levels, and fine detail propagation. |
| **[Topology & Remeshing](Topology-&-Remeshing)** | OxyRemesh, OxySpheres, Contour retopology, voxel remeshing, and decimation. |
| **[Masking & Face Groups](Masking-&-Face-Groups)** | Brush masking, box/lasso masking, cavity masks, face group generation, and group isolation. |
| **[Posing & Transform Gizmo](Posing-&-Transform-Gizmo)** | The 3D transform gizmo, auto-orienting pivots, and soft mask deformation for posing characters and props. |
| **[Vertex Color & Materials](Vertex-Color-&-Materials)** | Direct vertex painting, cavity/peak tinting, PBR shading, and custom matcap loading. |
| **[Glass Materials](Glass-Materials)** | Clear and frosted glass, tint, absorption, and exit refraction (4.2.0 preview). |
| **[In-App Plugins (WebAssembly)](In-App-Plugins)** | Sandboxed plugins that run inside OxyBrush: using them, writing one in Rust or WebAssembly text, and sharing it as an `.oxyaddon`. |
| **[Plugin API Reference](Plugin-API-Reference)** | Every host function an in-app plugin can call, with layouts, error codes and limits; plus the [manifest reference](Plugin-Manifest-Reference). |
| **[Python Plugin Development](Python-Plugin-Development)** | Create custom scripts, generators, and workflows using the pure Python `oxybrush` SDK. |
| **[Local AI Agent (MCP)](Local-AI-Agent-(MCP))** | Connect Claude Desktop, Antigravity, or local LLMs directly to OxyBrush for tandem interactive sculpting. |
| **[Import, Export & 3D Printing](Import,-Export-&-3D-Printing)** | Exporting glTF, OBJ, STL, and PLY formats, generating LODs, and preparing watertight meshes for 3D printing. |

---

## Key Highlights

- **Pure Rust Architecture:** High memory safety and performance with zero `unsafe` in core sculpting engines.
- **Modern GPU Rendering (`wgpu`):** Runs natively on Vulkan, Metal, and DirectX 12 without legacy OpenGL bloat.
- **Multiresolution Subdivision Surfaces:** Step smoothly between low-resolution blockouts and multi-million-triangle micro-detail.
- **Zero-Latency Stroke Pipeline:** Parallel BVH spatial lookups and Rayon-accelerated vertex deformation maintain responsive 60+ FPS interaction even during heavy brush passes.
- **Python Scripting & Plugin System:** Write standalone scripts or interactive plugins that run via an in-app menu with one-click reload.
- **AI-Assisted Sculpting:** Built-in Model Context Protocol (MCP) server allows AI assistants to inspect meshes, execute strokes, generate primitives, and assist in creative workflows.
- **Production Pipeline Ready:** Robust glTF/GLB, OBJ, STL, and PLY import/export, plus an automated headless CLI (`oxybrush-cli`) for batch decimation and LOD generation.

---

## Community & Contributing

- **GitHub Repository:** [crisprintsstuff/OxyBrush](https://github.com/crisprintsstuff/OxyBrush)
- **Releases & Binary Downloads:** [GitHub Releases](https://github.com/crisprintsstuff/OxyBrush/releases)
- **Issue Tracker:** [Bug Reports & Feature Requests](https://github.com/crisprintsstuff/OxyBrush/issues)
- **Roadmap:** See current features and plans in the [project roadmap](https://github.com/crisprintsstuff/OxyBrush/blob/main/docs/ROADMAP.md).
