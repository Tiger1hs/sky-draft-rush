# Sky Draft Rush

A 75-second booth game with a draft phase — built for **Category 3 (Event Mini Game)** of the Cloud9 × JetBrains “Sky's The Limit” hackathon.

**Tagline:** Catch tokens, dodge storms, and draft a power-up every 15 seconds.

## Play

Open `index.html` in any modern browser — no build step, no dependencies.
Live demo: https://tiger1hs.github.io/sky-draft-rush/ (GitHub Pages; if it 404s, Pages may still be enabling — the game also runs by opening `index.html` locally.)

## How to play

- One run lasts **75 seconds** — designed for a booth queue: zero setup, back-to-back players.
- Steer the airship with **arrow keys / WASD / mouse / touch drag**.
- Catch golden star tokens to build a combo multiplier.
- Dodge storm clouds: a hit costs hull and clears your combo.
- Every **15 seconds** play pauses for a **Draft Pick**: choose 1 of 3 power-ups
  (magnet, shield, tailwind, combo keeper, double points, repair) — a nod to the
  esports draft phase that booth visitors understand instantly.
- Runs end with an **S–D grade** and a local **Booth Best** score (localStorage).
  Press **Enter** to restart instantly.

## Built with

- HTML5 Canvas + vanilla JavaScript, single file, zero dependencies.
- All artwork drawn in code; sound synthesized with WebAudio (no copyrighted music).
- Original name, art and presentation. No Riot Games or Cloud9 content is used.

## JetBrains tool usage

See [AI_SHOWCASE.md](AI_SHOWCASE.md) for the honest, dated record of the
development workflow, including the WebStorm inspection session of
2026-12-30 and its committed results in `docs/webstorm-inspection-20261230/`.

## License

MIT — see [LICENSE](LICENSE).
