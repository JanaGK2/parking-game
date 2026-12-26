# Christmas parking dash

A small cartoon driving game set on parking level 2 of Mall of the Emirates in Dubai, on a very busy Christmas Day. Find a free bay close to your entrance before your four free hours run out, without bumping into anyone.

> **This is an unofficial fan project.** It is not affiliated with, endorsed by, sponsored by or connected to Mall of the Emirates, Majid Al Futtaim, Ski Dubai, VOX Cinemas, Carrefour or any other brand named in it. All names and trademarks belong to their owners and are used only to describe the setting. The garage layout is simplified and the zone numbers are made up. Do not use it to find your car.

## Play

Open `index.html` in a desktop browser. There is nothing to install or build.

To play it online, turn on GitHub Pages for this repository (Settings, Pages, deploy from the `main` branch). The game then runs at `https://janagk2.github.io/parking-game/`.

## How it works

- **Goal.** Each round gives you an entrance, A to E. Park in an empty bay (marked P) and stop. The shorter the walk to your entrance, the more points you get, plus a bonus for time left.
- **Clock.** You have four free hours of parking, which pass in three minutes.
- **Bumps.** Driving into a parked car, or fast into a wall or pillar, sends insurance dollars flying and costs 15 minutes. A gentle touch is free.
- **Supercars.** Six bays hold a low, loud supercar. Driving into one costs a whole hour and plays a short clip while the clock waits.
- **People.** Shoppers, kids on skateboards and tricycles, workers, cleaners and reindeer wander everywhere. Hit one and you are arrested, which ends the round.
- **Traffic.** Other drivers hunt for the same bays, and parked cars reverse out. Main roads are two-way and the bay aisles are one-way.
- **Santa.** Now and then Santa appears somewhere on the level. Stop inside his gold ring for a golden ticket to the valet, which wins the game.

## Controls

| Key | Simple steering (default) | Real car steering |
|---|---|---|
| Arrow keys or W A S D | Drive toward that side of the screen | Up accelerates, down brakes and reverses, left and right steer |
| Space | Brake | Handbrake |
| M | Show or hide the map | Same |

The buttons at the top switch the steering style, the sound and the map.

On a phone or tablet, touch the game where you want to go and hold. The car drives to your thumb and follows it as you move, and stops when you lift it. Hold your thumb on an empty bay and the car lines up and parks there. The game works upright and sideways.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole game: layout, drawing, traffic, people, sound and scoring, in one file with no libraries |
| `clips/` | Short video scenes shown at the end of a round |

To add or change a scene, put an MP4 in `clips/` and name it in the `CLIPS` list near the top of the scenes section in `index.html`. An ending with no clip shows a drawn scene instead.

## Credits

- Idea, direction and testing by JanaGK2.
- Code and drawn artwork written with Claude (Anthropic).
- Video clips generated with Google Gemini.
- The tune is "Jingle Bells" (James Lord Pierpont, 1857, public domain), synthesized in the browser.
- The text font is Baloo 2, loaded from Google Fonts under the SIL Open Font License.

## License

The code is released under the [MIT License](LICENSE). The license does not cover third-party names, logos or trademarks.
