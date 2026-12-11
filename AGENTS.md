# Instructions for AI coding agents

This repository is a template for browser games published on **Playmurra** (https://somurra.com/juegos).

## When the user asks you to make a game

- Keep it a browser game that runs fully client-side: `index.html` plus assets, no backend.
- A single self-contained `index.html` (no external libraries or CDNs) is the easiest to publish.
- Support keyboard and touch so it works on desktop and mobile.
- The game must be **original**: no characters, names, logos, music, art or code from existing games or registered trademarks.
- Do not add ad networks inside the game. On Playmurra, ads are Playmurra's, around the game.
- Optional: use the Playmurra kit (`window.Playmurra`) for scores, cloud saves, achievements and multiplayer. Always guard with `if (window.Playmurra)`. See README.md.

## When the user asks you to publish the game

Use the Playmurra MCP server if it is configured (`https://somurra.com/api/mcp`, tools `publicar_juego`, `preparar_subida`, `mis_juegos`).

If it is not configured, tell the user to:

1. Create a key at https://somurra.com/juegos/con-tu-ia.
2. Add the server, for example in Claude Code:
   `claude mcp add --transport http playmurra https://somurra.com/api/mcp --header "Authorization: Bearer smr_YOUR_KEY"`

Or they can publish by hand at https://somurra.com/juegos/publicar.

Publishing is free. Every game is reviewed by a person before it goes live. Creators earn 75 % of the treasures players send.
