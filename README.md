# Popcons plugin for Claude

Popcons is a library of 800+ animated icons, 550+ animated React + Tailwind components and 29 style packs, with optional UI sounds synthesized in the browser. This plugin connects Claude to the hosted Popcons MCP server and adds a skill that tells Claude when and how to use it, so you can ask for "an animated bell icon with a sound" or "a pricing section that matches my site" and Claude writes the source into your project.

**A Popcons license is required.** Installing the plugin is free, but every MCP tool returns a "license required" message until you sign in with a licensed account. Licenses are a one-time purchase: see https://popcons.dev/pricing.

## What is in this plugin

| File | What it does |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest. |
| `.mcp.json` | Adds the remote MCP server `popcons` at `https://popcons.dev/api/mcp` (Streamable HTTP). |
| `skills/popcons/SKILL.md` | Instructions for Claude: which tool to call for icons, sounds, components and style packs. |
| `.claude-plugin/marketplace.json` | Lets this repository work as a self-hosted plugin marketplace. |
| `logo.png` | Listing icon. |

The plugin contains no executable code, hooks or scripts. It does not run anything on your machine.

## What it sends and fetches

- Claude connects to `https://popcons.dev/api/mcp` over HTTPS and signs you in with OAuth in your browser. The access token is stored by Claude, not by this plugin.
- Tool calls send what you ask for (search terms, icon or component names, format options, and icon definitions you ask Claude to validate, export or save) to popcons.dev.
- The server returns icon and component source code, which Claude writes into your project when you ask it to.
- `save_icon` stores an icon definition in your Popcons account. `list_my_icons` reads them back. No other tool writes data.

Privacy policy: https://popcons.dev/privacy. Terms: https://popcons.dev/terms.

## Install

From the Claude directory, or in Claude Code from this repository:

```
/plugin marketplace add DarshanKrishna-DK/popcons-plugin
/plugin install popcons@popcons
```

Then run `/mcp`, select `popcons` and complete the browser sign-in with your Popcons account.

## Tools

| Tool | Read or write | Purpose |
|---|---|---|
| `search_icons` | Read | Search icons by name, tag or category. |
| `get_icon` | Read | One icon as SVG, React, Vue, CSS, HTML or Lottie, with size, color, stroke, variant, trigger and optional sound. |
| `list_components` | Read | Components and style packs, each pack with a "Best for" line. |
| `get_component` | Read | Every source file of a component and its dependencies. |
| `validate_icon` | Read | Check a new icon definition against the Popcons format. |
| `export_icon` | Read | Export a valid icon definition. Nothing is stored. |
| `save_icon` | Write | Save an icon definition to your Popcons account. |
| `list_my_icons` | Read | List the icons saved to your account. |

## Example prompts

1. "Add an animated bell icon to the navbar that rings on hover and plays a notify sound."
2. "Find a loading spinner icon in Popcons and give it to me as a Lottie file."
3. "Pick a Popcons style pack that fits this project and add a pricing section from it."
4. "Replace the static icons in `components/Sidebar.tsx` with Popcons animated icons in the same size and color."
5. "Design a new icon of a rocket that lifts off on click, validate it and save it to my Popcons account."

## Without Claude

The same items install from a terminal with the Popcons CLI: `npx popcons add bell heart --sound`, `npx popcons ui add button tabs` or `npx popcons pack add <pack-id>`. Docs: https://popcons.dev/docs.

## Support

Open an issue at https://github.com/DarshanKrishna-DK/popcons-plugin/issues.

## License

The files in this repository are MIT licensed. Popcons icons, components and style packs are not included here and are covered by the Popcons license: https://popcons.dev/license.
