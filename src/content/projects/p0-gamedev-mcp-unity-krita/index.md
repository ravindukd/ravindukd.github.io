---
title: "gamedev-mcp - MCP bridges for Unity and Krita"
description: "Open-source MCP bridges that let AI agents work inside the Unity 6 Editor and Krita: scenes, scripts, assets, previews and tests."
date: "December 18 2026"
repoURL: "https://github.com/ravindukd/gamedev-mcp"
---
# gamedev-mcp

Game development moves between apps. gamedev-mcp gives agents embedded MCP bridges for those tools, with a shared protocol that lets one agent move between them. In Unity, an agent can inspect a scene, edit objects, import assets, render previews and run tests. The project is the sibling of [blender-mcp](https://github.com/ravindukd/blender-mcp).

## Unity bridge

The Unity bridge runs in the Unity 6 Editor, either interactively or in headless batch mode. An agent can:

- run C# in the editor and read the console,
- inspect scenes and objects and edit their properties as it would in the Inspector,
- import assets, including glTF through glTFast, build prefabs, open and save scenes, and manage packages,
- render previews, enter Play Mode and run tests.

Long calls become jobs the agent can poll. A slow import or test run does not block the connection.

## A proxy that always connects

Editors close, reload scripts and open on different ports. A small stdlib-only stdio proxy handles those changes. It finds the right editor for the project, including in a git worktree, and waits through domain reloads. It also answers `initialize` and `tools/list` itself, so the MCP server appears connected even before Unity is running.

## Shared spec and conformance tests

Every bridge follows the written [bridge spec](https://github.com/ravindukd/gamedev-mcp/blob/main/docs/bridge-spec.md). A conformance script can check each bridge against it, giving a bridge for another app a clear target.

## Technologies Used

- **C#** (Unity Editor package)
- **Python** (standard library only)
- **Model Context Protocol**
- **Unity 6**, **Krita**

## Repository

The source code and install steps are on [GitHub](https://github.com/ravindukd/gamedev-mcp). The project is MIT licensed.
