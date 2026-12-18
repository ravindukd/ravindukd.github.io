---
title: "gamedev-mcp - MCP bridges for Unity and Krita"
description: "Open-source MCP bridges that let AI agents work inside the Unity 6 Editor and Krita: scenes, scripts, assets, previews and tests."
date: "December 18 2026"
repoURL: "https://github.com/ravindukd/gamedev-mcp"
---
# gamedev-mcp

A set of embedded MCP bridges for game-development apps. Each bridge runs inside the app and speaks the same protocol, so one agent can move between tools. It is the sibling of [blender-mcp](https://github.com/ravindukd/blender-mcp).

## Unity bridge

The Unity bridge targets the Unity 6 Editor, in the interactive editor or in headless batch mode. An agent can:

- run C# in the editor and read the console,
- inspect scenes and objects and edit their properties the way the Inspector does,
- import assets (glTF through glTFast), build prefabs, open and save scenes, and manage packages,
- render previews, enter Play Mode and run tests.

Long calls become jobs the agent can poll, so a slow import or test run never blocks the connection.

## A proxy that always connects

Editors close, reload scripts and open on different ports. A small stdlib-only stdio proxy hides that. It finds the right editor for the project, even in a git worktree, waits through domain reloads, and answers `initialize` and `tools/list` itself, so the MCP server shows as connected even when Unity isn't running yet.

## Shared spec and conformance tests

All bridges follow one written [bridge spec](https://github.com/ravindukd/gamedev-mcp/blob/main/docs/bridge-spec.md) and can be checked with a conformance script, so a new bridge for another app has a clear target.

## Technologies Used

- **C#** (Unity Editor package)
- **Python** (standard library only)
- **Model Context Protocol**
- **Unity 6**, **Krita**

## Repository

You can find the source code and install steps on [GitHub](https://github.com/ravindukd/gamedev-mcp). It is MIT licensed.
