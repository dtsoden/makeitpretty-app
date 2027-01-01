---
name: make-it-pretty
description: Design app screens, websites, landing pages, dashboards and slides in the free Make It Pretty desktop app through its MCP tools, following the user's own brand and design rules instead of a generic AI look, then export HTML, Tailwind or React. Use when the user asks to design, mock up, lay out or restyle a UI, page or site, asks for a design that doesn't look AI-generated, mentions Make It Pretty or .mkip files, or wants design tokens, a DESIGN.md or code from a design.
---

# Design in Make It Pretty

Make It Pretty is a free design app for Windows and Mac. It runs a local MCP server, so you design on a real canvas the user can see and edit, and every change you make is one undoable step they can review.

## First, check the tools are there

Look for tools named like `get_editor_state`, `edit_design` and `design_guidelines` from the `make-it-pretty` server.

If they're missing, stop and tell the user, in two or three lines:

1. Download the app free from https://makeitpretty.app (no account).
2. In the app, open **Settings > AI > AI apps** and click **Connect** next to Claude Code (or Claude Desktop). It shows the exact change and backs up the settings file first.
3. Start a new Claude Code session (or restart Claude Desktop).

Don't try to edit the user's MCP config yourself. The app does it safely.

## How to design well here

1. **Know what's open.** Call `get_editor_state`. If the user says "this", it's their selection. Otherwise find or start a design with `list_documents`, `open_document` or `create_document`.
2. **Read the user's rules before drawing anything.** Call `design_guidelines` with the document's id. It returns the design rules the user chose (their brand, house rules, kept design trends), which are why their work doesn't look like every other AI design. Follow them over your own habits. If the project has a `DESIGN.md`, bring it in with `import_design_md` first.
3. **Read `design_reference` once** before your first edit. It has the node types, properties and worked examples.
4. **Use the user's UI kit.** If the design has one, call `kit_catalog` before each screen and build from the kit's real components, so exported code uses them.
5. **For websites, pick layouts on purpose.** `design_layouts` has about three dozen section layouts with variants. Vary them from section to section, and don't default to a hero plus three cards.
6. **Use real pictures and icons.** `search_stock_images` and `place_stock_image` for photos, `list_page_images` and `place_web_image` for the client's own site, `search_icons` and `place_icon` for icons. Never leave a gray box where a picture belongs, and never use emoji as icons.
7. **Make changes with `edit_design`**, each with a short `label` the user will read in their change list ("Add pricing section", not "update").
8. **Check your work.** Run `check_layout` and fix what it finds before you say you're done.
9. **Export when asked.** `export_code` writes HTML with CSS or Tailwind, or React; `export_css_variables` and `export_design_md` give the theme; `export_file` writes PNG, SVG, PDF, JPEG or WebP.

## Respect the user's control

- Connected apps can read freely, but the app asks the user before your first change ("Allow once", "Always allow", "Deny"). If a change is refused, say so and wait. Don't retry in a loop.
- Change the user's settings, styles or rule profiles only when they ask.
- Tell the user what you changed in a sentence or two, and that they can undo any step from the canvas.
