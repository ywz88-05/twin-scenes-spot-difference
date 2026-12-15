# Twin Scenes — Spot the Difference

![make.fun badge](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)
![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/ywz88-05/twin-scenes-spot-difference/rank.svg)
![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/ywz88-05/twin-scenes-spot-difference/reward.svg)

Entry for the [make.fun best spot the difference game bounty](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400).

A complete, original spot-the-difference game in one self-contained
`game/index.html`. It runs offline in a desktop browser — no network
requests, no assets, every scene hand-drawn with canvas vector shapes
and every sound synthesized with WebAudio.

## The five scenes

1. **Lighthouse Harbor** — dusk over the water, boats, buoys and a keeper's cottage.
2. **Mountain Tea House** — snow peaks, a koi pond, bamboo and a stone lantern.
3. **Night Market** — string lights, noodle/fruit/toy stalls and a scooter.
4. **Greenhouse Garden** — glasshouse, hanging baskets, sunflowers and a gnome.
5. **Snowy Village** — cabins, a decorated pine, a snowman and a gift sled.

Each scene hides **7 differences** between its two near-identical panels:
things that vanish, appear, change colour or swap places.

## How to play

- Click either picture where you spot a difference. A gold ring with a
  green tick marks it on **both** panels, and the big REMAINING counter
  in the header counts down from 7.
- Wrong clicks cost a heart — five misses ends the hunt.
- The clock counts down (later scenes give you less time); faster finds
  score more, and leftover time becomes a bonus.
- **H** or the HINT button pulses a blue ring around one hiding
  difference, for 40 points. You get three hints per scene.
- Keys: **1–5** choose a scene, **R** restart, **Esc** menu, **M** mute.

## Run it

Serve locally with `node serve.ts`, then open http://localhost:8080 —
or just open `game/index.html` in a desktop browser.

Hand in with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`,
which writes `out/dossier.json`.
