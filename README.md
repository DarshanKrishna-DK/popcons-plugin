<p align="center"><img src="media/readme/header.svg" width="100%" alt="Popcons: bring your website to life with 800+ animated icons, 550+ React components and 29 style packs"></p>

<p align="center">
  <img alt="800+ animated icons" src="https://img.shields.io/badge/animated_icons-800%2B-ff4fa3?style=for-the-badge&labelColor=17171c">
  <img alt="550+ React and Tailwind components" src="https://img.shields.io/badge/React_%2B_Tailwind_components-550%2B-2f5bea?style=for-the-badge&labelColor=17171c">
  <img alt="29 style packs" src="https://img.shields.io/badge/style_packs-29-ffd53d?style=for-the-badge&labelColor=17171c">
  <img alt="Remote MCP server" src="https://img.shields.io/badge/MCP-remote_server-8f84ff?style=for-the-badge&labelColor=17171c">
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude_Code-plugin-d97757?style=for-the-badge&labelColor=17171c">
  <a href="LICENSE"><img alt="Plugin files are MIT licensed" src="https://img.shields.io/badge/plugin_files-MIT-8b8b96?style=for-the-badge&labelColor=17171c"></a>
</p>

<p align="center">
  <a href="https://popcons.dev"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://popcons.dev/icons"><b>Icons</b></a> &nbsp;·&nbsp;
  <a href="https://popcons.dev/components"><b>Components</b></a> &nbsp;·&nbsp;
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="https://popcons.dev/docs/mcp"><b>MCP docs</b></a>
</p>

**Popcons** is a library of animated icons, animated React + Tailwind CSS components and style packs. This plugin connects your AI agent to it, so you can ask for "an animated bell icon with a sound" or "a pricing section that matches my site" and get the source written into your project.

> [!IMPORTANT]
> **A Popcons license is required.** The plugin installs without one, but every tool answers "license required" until you sign in with a licensed account. It is a one-time purchase with no subscription: [popcons.dev/pricing](https://popcons.dev/pricing).

<p align="center"><img src="media/readme/demo.gif" width="720" alt="Popcons icons moving on hover, click and loop, then one icon exported to React, Vue, SVG, CSS and HTML"></p>

<img src="media/readme/divider.svg" width="100%" alt="">

## ✨ What you get

<table>
  <tr>
    <td width="33%" valign="top">🎞️ <b>Motion built in</b><br>Every icon has its own animation, triggered on hover, click or loop, and respects reduced motion.</td>
    <td width="33%" valign="top">🪶 <b>Small</b><br>Each icon is under 1 KB gzipped. <a href="https://popcons.dev/performance">Measured sizes</a>.</td>
    <td width="33%" valign="top">🔊 <b>Sound without audio files</b><br>UI sounds are synthesized with Web Audio. Opt in for icons; components play them by default and are easy to mute.</td>
  </tr>
  <tr>
    <td valign="top">📦 <b>Your format</b><br>SVG, React, Vue, CSS, HTML and Lottie from the agent. Rive and Figma exports are on the site.</td>
    <td valign="top">🎨 <b>29 style packs</b><br>Brutal, neon, retro OS, sketch, playful and more, so a whole page looks like one design.</td>
    <td valign="top">✏️ <b>Make your own</b><br>Your agent can design a new icon, validate it, export it and save it to your account.</td>
  </tr>
</table>

<img src="media/readme/flow.svg" width="100%" alt="You ask, your agent calls the Popcons MCP server, and the source lands in your project">

<img src="media/readme/divider.svg" width="100%" alt="">

<a id="install"></a>

## 🚀 Install

**Claude Code (plugin: MCP server and skill)**

```text
/plugin marketplace add DarshanKrishna-DK/popcons-plugin
/plugin install popcons@popcons
```

Then run `/mcp`, select `popcons` and sign in from the browser.

**Claude apps:** add the Popcons connector from the Claude connectors directory.

**Any other MCP client** (Cursor, Codex, Windsurf, VS Code): add the Streamable HTTP endpoint `https://popcons.dev/api/mcp`. Sign-in is OAuth in the browser, with no API key. [Setup guides](https://popcons.dev/docs/mcp).

**Terminal, without an agent**

```bash
npx popcons login
npx popcons add bell heart --sound
npx popcons ui add button tabs
npx popcons pack add <pack-id>
```

## 💬 Try asking

- "Add an animated bell icon to the navbar that rings on hover and plays a notify sound."
- "Find a loading spinner in Popcons and give it to me as Lottie."
- "Pick a Popcons style pack that fits this project and add a pricing section from it."
- "Swap the static icons in `components/Sidebar.tsx` for Popcons animated icons, same size and color."
- "Design a rocket icon that lifts off on click, validate it and save it to my account."

<details>
<summary><b>🧰 The 8 MCP tools</b></summary>

| Tool | Access | What it does |
|---|---|---|
| `search_icons` | Read | Search icons by name, tag or category. |
| `get_icon` | Read | One icon as SVG, React, Vue, CSS, HTML or Lottie, with size, color, stroke, variant, trigger and optional sound. |
| `list_components` | Read | Components and style packs, each pack with a "Best for" line. |
| `get_component` | Read | The source files of a component and its dependencies. |
| `validate_icon` | Read | Check a new icon definition against the Popcons format. |
| `export_icon` | Read | Export a valid icon definition. Nothing is stored. |
| `save_icon` | **Write** | Save an icon definition to your account (can replace a saved one). |
| `list_my_icons` | Read | List the icons saved to your account. |

</details>

<img src="media/readme/divider.svg" width="100%" alt="">

## 🔒 What runs and what is sent

- The plugin has no executable code, hooks or scripts: a manifest, an `.mcp.json` entry and one skill file.
- Your agent talks to `https://popcons.dev/api/mcp` over HTTPS. Your MCP client stores the access token, not this plugin.
- Tool calls send what you ask for: search terms, names, format options and any icon definition you ask to validate, export or save.
- `save_icon` is the only tool that stores something in your account.

[Privacy](https://popcons.dev/privacy) · [Terms](https://popcons.dev/terms)

## 🛟 Support

[Open an issue](https://github.com/DarshanKrishna-DK/popcons-plugin/issues) or write to support@popcons.dev.

## 📄 License

The files in this repository are [MIT licensed](LICENSE). Popcons icons, components and style packs are not part of this repository and are covered by the [Popcons license](https://popcons.dev/license).
