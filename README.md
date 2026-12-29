# triangle-game

**Play it:** https://jaetress.com/triangle-game/

Chrome Dino game for my brand

## Controls

| | Touch | Keyboard |
|---|---|---|
| Jump | Tap | Space, Up, W or Enter |
| Higher jump | Hold | Hold |
| Drop fast | | Down or S |
| Mute | Speaker button | M |

## Files

- `source.html`: the whole game, readable. Edit this one. Speeds, jump height, spin and the wall layout are under `Tuning`.
- `index.html`: the same thing minified, which is what the site serves. Rebuild it after every edit:

```
npx html-minifier-terser --collapse-whitespace --remove-comments --minify-css true --minify-js '{"toplevel":true,"compress":{"passes":3}}' source.html -o index.html
```
