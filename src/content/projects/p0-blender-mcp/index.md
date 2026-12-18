---
title: "blender-mcp - An MCP server inside Blender"
description: "An open-source MCP server that runs inside Blender, so AI agents can model, render, bake, validate and export game-ready assets."
date: "December 18 2026"
repoURL: "https://github.com/ravindukd/blender-mcp"
---
# blender-mcp

An open-source Model Context Protocol server that lives inside Blender as an add-on. Any MCP client can connect to it and work on a scene the way a 3D artist would: build, look, fix, repeat.

## Why I built it

Agents are good at writing code and bad at judging 3D shapes they can't see. This server closes that loop. The agent can run Blender Python, render the result from several angles, look at it, and correct itself, then check the asset is ready for a game engine before it exports.

## What it can do

- **Run Python in Blender** with `bpy`, `bmesh` and `mathutils` available.
- **Inspect the scene**: transforms, dimensions, triangle counts, materials and modifiers.
- **Render previews** from several angles, as a single labelled grid. Three styles: a fast clay view for form, a material view for surfaces, and a slow Cycles lookdev render for the final check.
- **Bake texture maps** (normal, AO, curvature, roughness, base colour and a packed mask) from a high-poly source onto a low-poly target, including headless.
- **Validate game-readiness**: scale, non-manifold edges, normals, loose geometry, UVs, materials and triangle budget.
- **Import and export**: glb, gltf, fbx, obj, stl and ply in, binary glTF out.

## How it works

Blender's `bpy` is only safe on the main thread. The server receives HTTP requests on a background thread, queues them, and a main-thread pump runs the jobs. It is pure Python standard library, with no Node, `uvx` or socket bridge to install, and it also runs headless with no UI.

## Technologies Used

- **Python** (standard library only)
- **Blender / bpy**
- **Model Context Protocol** (Streamable HTTP)
- **glTF**

## Repository

You can find the source code and install steps on [GitHub](https://github.com/ravindukd/blender-mcp). It is MIT licensed.
