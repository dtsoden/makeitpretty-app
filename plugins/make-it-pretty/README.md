# Make It Pretty for Claude

This plugin teaches Claude to design in [Make It Pretty](https://makeitpretty.app), a free design app for Windows and Mac. Claude builds screens, websites, dashboards and slides on a real canvas you can see and edit, follows the brand and design rules you set in the app instead of a generic AI look, and exports HTML with CSS or Tailwind, or React.

## Setup

1. Download Make It Pretty free from [makeitpretty.app](https://makeitpretty.app). No account.
2. In the app, open **Settings > AI > AI apps** and click **Connect** next to Claude Code or Claude Desktop. The app shows the exact change and backs up the settings file first.
3. Install this plugin:

   ```
   /plugin install make-it-pretty --marketplace dtsoden/makeitpretty-app
   ```

4. Start a new Claude Code session.

## Use

Ask for what you want, for example: "In Make It Pretty, design a pricing page for a yoga studio in our brand style." Claude reads your design rules first, uses your UI kit and real pictures, checks the layout, and tells you what it changed. The app asks you before Claude's first edit, and every change can be undone on the canvas.

Docs: [docs.makeitpretty.app](https://docs.makeitpretty.app)
