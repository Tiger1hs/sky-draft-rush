# AI Showcase — Sky Draft Rush

An honest, dated record of how this project was built. Nothing here is
backdated or embellished; each step is recorded when it actually happens.

## Timeline

- **2026-12-29** — Prototype designed and built with an AI coding assistant
  (Muse): single-file HTML5 Canvas game (`index.html`), vanilla JavaScript,
  zero dependencies, WebAudio-synthesized sound, all artwork drawn in code.
  Game design: 75-second booth run, token catching with combo multiplier,
  storm dodging, a 1-of-3 Draft Pick every 15 seconds, S–D grading and a
  local Booth Best score. JavaScript syntax was machine-checked.
- **2026-12-30** — Hackathon entry approved by the author. Public repository
  created (MIT), README and this showcase added.
- **2026-12-30 — JetBrains IDE session (real, documented):** WebStorm 2024.3
  (build WS-243.21565.180, official JetBrains tarball, SHA-256 verified) was
  downloaded and run on this project in command-line inspection mode
  (`webstorm.sh inspect`, Project Default profile). First run reported a
  `CssNonIntegerLengthInPixels` weak warning (`letter-spacing: .5px`);
  it was fixed to `1px` and a second inspection run confirmed that warning
  is gone. Remaining findings are false positives for this codebase
  (dynamically created `.card` elements, `window.webkitAudioContext`,
  key-name strings, proper nouns) and are kept, unedited, in
  `docs/webstorm-inspection-20261230/`. Note: the GUI could not start in
  this headless VM (missing `libXtst`), so no `.idea/` folder was generated
  by the IDE here; we do not fabricate one. If a GUI session is run later,
  its `.idea/` will be committed and this section updated. The free
  All Products Pack / AI Ultimate participant codes (emailed within
  5 business days of Devpost registration) had not been claimed yet at
  this point; the inspection above used the unlicensed/trial IDE only,
  at zero cost.

## AI workflow notes

- The AI assistant was used for: game-design iteration (booth pacing, draft
  mechanic), code generation, and documentation drafting.
- Human decisions: entering Category 3, originality constraints (no Riot /
  Cloud9 IP), zero-spend rule, and final approval of every public step
  (repository, demo video, Devpost submission).
- Verification: JS syntax check on the prototype; manual playtest of the
  75-second loop, draft picks, grading and restart flow before submission.
