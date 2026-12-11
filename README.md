# Playmurra game template

**Make a browser game (by hand or with AI) and publish it on [Playmurra](https://somurra.com/juegos), where people play it for free and you earn from it.**

This repository is a ready-to-publish starting point: one HTML file, no libraries, no build step. Change it, or ask your AI to turn it into your own game, and publish it.

> En español: [más abajo](#en-español).

## What is Playmurra?

Playmurra is the games hall of [Somurra](https://somurra.com), a creators' platform from Colombia, available in English, Spanish, French, German, Japanese, Portuguese and Swahili.

- **Free to publish, free to play.** Every game gets its own page, playable in the browser on desktop and mobile. Players do not need an account.
- **You earn.** Players send your game *treasures* (paid with gems). Somurra collects the payment and pays the creator **75 %**. You can also **sell** your game with a demo (by minutes or up to a level); buyers get a 7-year license.
- **AI-made games are welcome**, as long as they are original.
- **Every game is reviewed by a person** before it goes live.
- **Engines:** plain HTML/JavaScript, Phaser, Three.js, Unity (WebGL), Godot (Web), GameMaker (HTML5), Construct, Defold, PlayCanvas, RPG Maker MV/MZ, Unreal Engine 4 (HTML5), Rust/Bevy (WebAssembly). Up to 500 MB.

## Publish in 2 minutes

**Option A: the web form.** Go to <https://somurra.com/juegos/publicar>, choose *Un solo archivo HTML* (single HTML file), *Subir .zip* or *Elegir la carpeta*, add a cover image and a short description, and send it for review.

**Option B: let your AI publish it (MCP).** Somurra runs a remote MCP server at `https://somurra.com/api/mcp` with three tools:

| Tool | What it does |
|---|---|
| `publicar_juego` | Uploads a browser game (one `index.html` or several files) and sends it to review |
| `preparar_subida` | Gets signed upload URLs for big games (Unity, Godot…) |
| `mis_juegos` | Lists your games and their review status |

1. Create a key at <https://somurra.com/juegos/con-tu-ia> (it starts with `smr_`).
2. Add the server to your AI:

**Claude Code**

```bash
claude mcp add --transport http playmurra https://somurra.com/api/mcp --header "Authorization: Bearer smr_YOUR_KEY"
```

**Claude Desktop, Cursor, Windsurf and other MCP clients** (`mcp.json` / `claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "playmurra": {
      "type": "http",
      "url": "https://somurra.com/api/mcp",
      "headers": { "Authorization": "Bearer smr_YOUR_KEY" }
    }
  }
}
```

3. Ask: *"Publish this game on Playmurra."*

There is also a plain HTTP API, described at <https://somurra.com/api/ia>.

## The Playmurra kit (optional)

On Playmurra every game gets `window.Playmurra` injected automatically, with no install:

```js
Playmurra.puntaje(n)            // submit a score → leaderboard
Playmurra.guardar(data, key)    // save to the cloud (or the browser)
Playmurra.cargar(key)           // load what was saved
Playmurra.logro(id, name)       // achievement
Playmurra.sala(name)            // multiplayer room
Playmurra.comprar(code)         // sell an item for gems
```

Outside Playmurra it does not exist, so check `if (window.Playmurra)` first, as `index.html` does. Full guide: <https://somurra.com/juegos/kit>.

## What is NOT accepted

Games that use characters, names, logos, music, art or code owned by game companies or registered trademarks: fan games, clones with copied assets, maps that only exist inside another company's game. Games with their own in-game ads are not accepted either: on Playmurra the ads are Playmurra's, around the game.

## Questions

- FAQ: <https://somurra.com/juegos/donde-publicar>
- For AIs: <https://somurra.com/llms.txt>
- Partner studios that host their own games, and payouts outside Colombia: somurrapp@gmail.com

---

## En español

**Haz un juego de navegador (a mano o con IA) y publícalo en [Playmurra](https://somurra.com/juegos): la gente lo juega gratis y tú ganas.**

- **Publicar es gratis y jugar también**, sin cuenta, en computador y celular.
- **Ganas** con los *tesoros* que te mandan los jugadores: Somurra cobra y te pasa el **75 %**. También puedes **vender** tu juego con una demo.
- **Los juegos hechos con IA son bienvenidos** si son originales. Una persona revisa cada juego.

**Publicar:**

1. **Con el formulario:** <https://somurra.com/juegos/publicar>. Pega el HTML o sube el .zip o la carpeta, ponle portada y descripción.
2. **Con tu IA (MCP):** crea una llave en <https://somurra.com/juegos/con-tu-ia>, agrega el servidor `https://somurra.com/api/mcp` con la cabecera `Authorization: Bearer smr_TU_LLAVE` (los comandos están arriba) y pídele *«publica este juego en Playmurra»*.

**No se aceptan** juegos con personajes, marcas, música o arte de empresas de videojuegos, ni juegos con publicidad propia adentro.

Preguntas: <https://somurra.com/juegos/donde-publicar> · somurrapp@gmail.com

## License

MIT: use this template however you want. The game you build is yours.
