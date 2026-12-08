# Obsidian LaTeX snippets

An Obsidian plugin for typing LaTeX quickly. Type a short trigger and run **Autocomplete** (bind it to a hotkey) to expand it: `a` becomes `\alpha`, `fr` a `\frac{}{}`, and so on. Snippets are in `obsidian_snips.mjs`.

A `%` in a snippet is a cursor stop; **Next cursor position** jumps to the next one. There are also commands to raise or lower heading levels.

To build, run `npm install && npm run build`, then copy `main.js`, `manifest.json` and `styles.css` into your vault's `.obsidian/plugins/` folder.
