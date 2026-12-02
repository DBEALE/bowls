# Jack High

A lawn bowls game that runs in the browser. Play singles against the computer or a friend on a summer-evening green: read the bias, judge the weight, and finish closer to the jack than your opponent.

The game is a single `index.html` file plus two backdrop photos: `pavilion-end.webp` (the front of the pavilion, with the sky cut out) and `backdrop.jpg` (hedges and trees). Ends alternate direction, so odd ends face the pavilion and even ends face the hedge. It has no build step and no dependencies apart from Google Fonts. If the photos fail to load, the game draws its own hedge instead.

## Running it

Open `index.html` in any modern browser. If you'd rather serve it locally:

```sh
npx serve .
# or
python -m http.server
```

It works on desktop and mobile, with touch, mouse, or keyboard.

## How to play

Each player has four bowls per end. Once all eight have been bowled, every bowl closer to the jack than your opponent's best one scores a shot. The first player to reach the target score wins.

- **Aim:** drag across the green to move your aiming mark.
- **Bowl:** pull the bowl down and let go. A longer pull gives more weight.
- **Bias:** bowls curve as they slow down. A forehand curls right to left and a backhand curls left to right, so aim wide and let the bowl draw in.
- **Touchers:** a bowl that touches the jack is chalked and stays live, even in the ditch. Any other bowl that reaches the ditch is dead.
- **Speed up:** tap or hold while a bowl is running.
- **Replay:** after a shot, the replay button shows the last few seconds again in slow motion, from straight above. Tap anywhere to close it.

### Keyboard

| Key | Action |
| --- | --- |
| `←` `→` | Aim (hold `Shift` for fine adjustment) |
| `Space` (hold) | Bowl |
| `H` | Swap hand (forehand/backhand) |
| `V` | Look at the head |
| `R` | Replay the last shot (`R`, `Space` or `Esc` closes it) |

## Options

| Setting | Choices |
| --- | --- |
| Opponent | Computer, or two players on one device |
| Standard | **Roll-up**: Doris, full aiming line<br>**Club**: Geoff, aiming line for the first half of the run<br>**County**: The Skip, no aiming line, will fire at your shot |
| Game | First to 5, 7, or 11 |

At the start of each end, the player with the jack chooses its length: short (24 m), middle (26.5 m), or long (29 m).

## Under the hood

- Bowl physics use rolling friction, a speed-dependent bias force, and elastic collisions between bowls and the jack. The simulation steps at a fixed 120 Hz.
- The computer opponent simulates a set of candidate shots (draws, yard-on shots, firm shots, drives, and trailing the jack), adds noise based on its skill level, and picks the shot that leaves the best head.
- The green, hedge, and clubhouse are drawn procedurally on a `<canvas>`. Sound effects are generated with the Web Audio API.
- Your sound preference (`jackhigh-sound`) and your win/loss record against each computer level (`jackhigh-record`) are saved in `localStorage`.
