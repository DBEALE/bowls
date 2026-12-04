# Jack High

A lawn bowls game that runs in the browser. Play singles against the computer or a friend, on one device or online, on a summer-evening green: read the bias, judge the weight, and finish closer to the jack than your opponent.

The game is a single `index.html` file plus two backdrop photos: `pavilion-end.webp` (the front of the pavilion, with the sky cut out) and `backdrop.jpg` (hedges and trees). Ends alternate direction, so odd ends face the pavilion and even ends face the hedge. The title screen uses four images made from a photo taken at Rickmansworth Bowls Club: `title-photo.webp` (the original), `title-green.webp` (the green with the logo bowl removed), `title-bowl.webp` (the logo bowl's outline), and `title-face.webp` (the bowl's whole face, with the parts the photo doesn't show rebuilt from its own rings). The bowl rolls in from the left, its whole face turning inside the outline, and stops where it was photographed. Then the original photo fades in over it. It has no build step and no dependencies apart from Google Fonts, plus [PeerJS](https://peerjs.com), which is loaded only when you play online. If the photos fail to load, the game draws its own hedge instead.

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
| Opponent | Computer, two players on one device, or online against a friend |
| Standard | **Roll-up**: Doris, full aiming line<br>**Club**: Geoff, aiming line for the first half of the run<br>**County**: The Skip, no aiming line, will fire at your shot |
| Game | First to 5, 7, or 11 |

At the start of each end, the player with the jack chooses its length: short (24 m), middle (26.5 m), or long (29 m).

## Playing online

1. The game has to be on a website your friend can reach, such as GitHub Pages. A copy opened from your own computer won't work for them.
2. Choose **Online** and press **Invite a friend**. Copy the link and send it to your friend.
3. The game starts as soon as your friend opens the link. The host's standard and game length are used.

The two browsers connect directly to each other. PeerJS's free public server only introduces them, and no game data is stored anywhere. Each shot is sent as its aim, weight and hand, so both players watch it run live. When the bowls stop, the bowler's browser sends where everything finished, so both players always see the same head. If either player leaves or loses their connection, the game ends.

A few strict networks, such as some mobile carriers and office Wi-Fi, block direct connections. If the link never connects, try another network.

## Under the hood

- Bowl physics use rolling friction, a speed-dependent bias force, and elastic collisions between bowls and the jack. The simulation steps at a fixed 120 Hz.
- The computer opponent simulates a set of candidate shots (draws, yard-on shots, firm shots, drives, and trailing the jack), adds noise based on its skill level, and picks the shot that leaves the best head.
- The green, hedge, and clubhouse are drawn procedurally on a `<canvas>`. Sound effects are generated with the Web Audio API.
- Your sound preference (`jackhigh-sound`) and your win/loss record against each computer level (`jackhigh-record`) are saved in `localStorage`.
