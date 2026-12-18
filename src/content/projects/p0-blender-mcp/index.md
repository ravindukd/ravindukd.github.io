---
title: "blender-mcp - An MCP server inside Blender"
description: "An open-source MCP server that runs inside Blender, so AI agents can model, render, bake, validate and export game-ready assets."
date: "December 18 2026"
repoURL: "https://github.com/ravindukd/blender-mcp"
---
# blender-mcp

An agent can write Blender code, but code alone cannot tell it whether a shape looks right. blender-mcp runs inside Blender as an open-source Model Context Protocol server. It lets an MCP client build a scene, render it, inspect the result and make corrections.

## Why I built it

Making a game asset takes more than producing geometry. The shape needs to look right, and the finished asset needs to work in an engine. With this server, an agent can run Blender Python, render several views, look at them and revise its work. It can then check the asset before export.

## What it can do

- **Run Python in Blender** with `bpy`, `bmesh` and `mathutils` available.
- **Inspect the scene**, including transforms, dimensions, triangle counts, materials and modifiers.
- **Render previews** from several angles in a single labelled grid. Use a fast clay view to check form, a material view to check surfaces, or a slower Cycles lookdev render for a final check.
- **Bake texture maps** from a high-poly source onto a low-poly target, including in headless mode. Supported maps are normal, AO, curvature, roughness, base colour and a packed mask.
- **Validate game-readiness** by checking scale, non-manifold edges, normals, loose geometry, UVs, materials and triangle budget.
- **Import and export** assets: glb, gltf, fbx, obj, stl and ply in, binary glTF out.

## How it works

Blender's `bpy` is only safe on the main thread. The server receives HTTP requests on a background thread and queues them for a main-thread pump to run. It uses only the Python standard library, so there is no Node, `uvx` or socket bridge to install. It also runs headless without a UI.

## Technologies Used

- **Python** (standard library only)
- **Blender / bpy**
- **Model Context Protocol** (Streamable HTTP)
- **glTF**

## Repository

The source code and install steps are on [GitHub](https://github.com/ravindukd/blender-mcp). The project is MIT licensed.
