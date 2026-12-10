---
name: popcons
description: Add animated icons, animated React + Tailwind components, style packs and optional UI sounds to a project with the Popcons MCP server. Use when the user asks for icons, animated icons, icon animation, UI components with motion, button or toggle sounds, a Lottie or SVG icon, or a consistent visual style for a React, Next.js, Vue or plain HTML project.
---

# Popcons

Popcons is a library of animated icons, animated React + Tailwind components and style packs. The `popcons` MCP server in this plugin lets you search the catalogue and write the source straight into the user's project. Every tool needs a Popcons license: if a tool answers that a license is required, tell the user to buy one at https://popcons.dev/pricing and then run `/mcp`, select `popcons` and sign in again.

## First use

The server signs in with OAuth. If its tools are not available yet, ask the user to run `/mcp`, select `popcons` and complete the browser sign-in.

## Icons

1. `search_icons` with a name, tag or category, such as `bell`, `arrow` or `loading`.
2. `get_icon` with the chosen name and a `format` that matches the project: `react`, `vue`, `svg`, `css`, `html` or `lottie`.
   Options: `size`, `color`, `strokeWidth`, `variant` (`outline` or `duotone`) and `trigger` (`hover`, `click`, `loop` or `none`).
3. Save the returned file in the project's icon or component folder and use it where the user asked.

## Sound

Icons can play a short UI sound. Sound is opt-in for icons, synthesized in the browser with Web Audio (no audio files), and plays only after the visitor's first click or key press. Offer it for interactive icons such as buttons, toggles and notifications. Pass `sound: true`, or a recipe name such as `ding`, `pop`, `success`, `notify` or `toggle-on`, to `get_icon` with format `react` or `vue`. The result includes `popcons-sound.ts`: save it in the same folder as the icon.

## Components and style packs

1. `list_components`, optionally with a query. A query of `pack` lists the style packs, each with a "Best for" line.
2. `get_component` returns every source file and its npm dependencies. Save each file where the result says.
3. Interactive components (button, switch, checkbox, tabs, dialog, toast and others) play a sound by default. `sound={false}` silences one component, and `<SoundProvider sound={false}>` silences an area.

When the user names no style pack, read the project (package.json, README, Tailwind theme, fonts, existing components), pick one primary pack and at most one accent pack that match its design, and say which and why in one line.

## Designing new icons

`validate_icon` checks an icon definition, `export_icon` exports a valid one, `save_icon` saves it to the user's Popcons account and `list_my_icons` lists saved icons. The full icon designer guide is served by the MCP server as `popcons://skill/` resources and the `design_icon` prompt, for licensed accounts.

## Without MCP

The same items install from a terminal: `npx popcons add bell heart --sound`, `npx popcons ui add button tabs` and `npx popcons pack add <pack-id>`.
