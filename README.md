# Cinder Citrus GP

![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Mumet69/best-kart-racer-game-20261222-1600/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Mumet69/best-kart-racer-game-20261222-1600/reward.svg)

Entry for the [make.fun kart racer bounty](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

A lantern-lit kart racer in a single offline HTML file — no assets, no
network, everything drawn and sounded procedurally on a canvas.

## Race

- **Three circuits** — Citrus Canyon at sunset, Moonlit Harbor under the
  lanterns, and Prism Peaks above the clouds — each with its own bends,
  hills, roadside dressing and palette.
- **Eight racers on the grid**: you start last behind Piko, Saffron, Bibi,
  Nox, Taro, Wren and Milo, with a countdown, lap counter, live standings,
  minimap, speedometer and a podium finish you can cross first.
- **Drift boosts**: hold SHIFT while steering through a bend, release for a
  burst of speed with sparks and exhaust flames.
- **Spark-pod items**: drive through a glowing pod, then SPACE fires an
  Ember Boost, Bubble Guard, Magnet Bell or Tailwind Gust.
- **Hazards and collectibles**: oil slicks spin you out (unless shielded),
  grass slows you down, and ✦ sparks are scattered along the racing line.
- **1, 3 or 5 laps**, steer assist toggle, pause/help overlays, procedural
  engine and music (M mutes), keyboard, mouse and touch controls.

## Controls

| Input | Action |
| --- | --- |
| W / ↑ | accelerate |
| S / ↓ | brake |
| A D / ← → | steer |
| SHIFT | drift (release for boost) |
| SPACE | use item |
| P / H / M | pause / help / mute |
| Mouse / touch | hold left or right side to steer, tap the item slot |

## Run it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
python3 -m http.server -d game 8080
```

`main.ts` (Node 22) hands the entry in: it copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
kit's `buildDossier`.
