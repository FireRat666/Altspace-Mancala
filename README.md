# Mancala

A synced multiplayer Mancala (Kalah) board. Made for **SideQuest / AltspaceVR** worlds, and it also works in **Banter**.

There is no server: players stay in sync through the space's shared state, and the game is plain static files served from <https://mancala.firer.at>.

To try it, open <https://mancala.firer.at> in Altspace or Banter.

## Features

- Standard Kalah rules, with captures and extra turns
- A floating panel showing whose turn it is, with seats, Reset and Mute
- Seat locking: claim a side so only you can move it. While a game is under way only its seated players can reset it (or anyone, once a seat is left idle or empty)
- VS AI button: puts a computer player (Easy, Medium or Hard) in a free seat. Press it again for the next level, and once more after Hard to take the AI out. In a game under way only its seated players can change it (or anyone, when no person is seated)
- Switches itself off when you are far away, so it costs nothing elsewhere in the world
- Several independent boards in one world
- An (i) button on the panel: who made the game, a link to its guide page, and a Donate button
- A bar under the panel moves it: click the bar, take the panel where you want it, and click again to put it down. On desktop the scroll wheel brings it closer or sends it further. Each player moves only their own copy, until they reload the world

## Add it to an Altspace world (snippet)

In a Creator SDK world, add an empty GameObject at the origin, click **Add Component > BS > Snippet** and type `mancala`. Or paste this into `Assets/WebRoot/index.html`, between the snippet section comments:

```html
<!-- snippet section -->
<bs-snippet name="mancala" title="Mancala"
  description="Synced multiplayer Mancala board with seat locking."
  script="https://mancala.firer.at/snippet.js"
  room=""
  position="0 1 2"
  rotation="0 0 0"
  scale="0.5"
  lit="true"
  add-lights="false"
  turn-cooldown="5"
  lock-timeout="90"
  cull-distance="20"
  sound-volume="0.4"
  sound-near="2.5"
  sound-far="10"
  hide-ui="false"
  hide-board="false">
  <bs-gizmo type="position" attribute="position"/>
  <bs-gizmo type="box" attribute="position" size="2.15 0.1 0.68"/>
</bs-snippet>
<!-- end snippet section -->
```

- Each placement is its own game. Its sync id is `room`, or the placement's own id when `room` is empty. Give placements the same `room` to share one game.
- `position` and `rotation` are Unity world values, and `scale` can be a single number. The other settings are listed under [Settings](#settings). An empty setting uses the default.
- The Scene-view gizmo shows the board at its default size; it does not follow `scale`.
- Unity reads the snippet section as XML: quote every attribute, close every element, and write `&` as `&amp;`.

## Add it with a script tag

This works in an Altspace world's `Assets/WebRoot/index.html` (outside the snippet section) and in a Banter space's HTML:

```html
<script src="https://mancala.firer.at/Mancala.js" position="0 1.1 -2" lighting="lit"></script>
```

For more than one board in a space, give each one its own `instance`:

```html
<script src="https://mancala.firer.at/Mancala.js" instance="board1" position="-2 1.1 -2"></script>
<script src="https://mancala.firer.at/Mancala.js" instance="board2" position="2 1.1 -2"></script>
```

Settings can also go in the URL, as in older setups: `https://mancala.firer.at/Mancala.js?boardPosition=0+1.1+-2&boardScale=0.8`.

## Settings

| Setting | Also accepted | Default | Description |
| :--- | :--- | :--- | :--- |
| `instance` |  | page URL | Sync id. Boards with the same id share one game. In a snippet, use `room` instead. |
| `boardPosition` | `position`, `board-position` | `0 1.1 -2` | Board position (x y z). |
| `boardRotation` | `rotation`, `board-rotation` | `0 0 0` | Board rotation in degrees (x y z). |
| `boardScale` | `scale`, `board-scale` | `1` | Board scale: one number, or x y z. |
| `hideUI` | `hide-ui` | `false` | `true` hides the UI panel (turn, seats, Reset, Mute) and the stone counts. |
| `scoreboardPosition` | `scoreboard-position` | `0 0 0` | Position of the UI panel, relative to the board. `0 0 0` puts it just above the board. The panel turns to face each player. Each player can move their own copy with the bar under it. |
| `scoreboardRotation` | `scoreboard-rotation` | `0 0 0` | UI panel rotation. |
| `scoreboardScale` | `scoreboard-scale` | `1` | UI panel size: `1` is normal, `2` twice as big. It also grows with the board's `scale`. |
| `turnCooldown` | `turn-cooldown` | `5` | Seconds after a move before the same person can move for the other side, so a double click or an eager player can't take the opponent's turn. Playing both sides alone still works after the wait. `0` turns it off. |
| `lockTimeout` | `lock-timeout` | `90` | Seconds a seated player can leave their turn untouched before anyone can take their seat. A seat also frees up when its player leaves the space. `0` turns the timeout off. Unclaimed sides can be moved by anyone. The timer starts again with every new saved state, including one that only changes a seat. Each game gets the time from the internet when it loads (from firer.at, timeapi.io, utctime.app or timezone.io): then everyone times it from when that state was saved, by that saved internet time. While a device has no internet time, or when the state was saved by a device without it, that player times it from when their own game saw that state: someone who arrives mid-turn waits the full timeout from their arrival. If the device gets internet time later, a state saved with internet time is timed by that saved time again, so the seat can free up before a full timeout has passed since they arrived. |
| `cullDistance` | `cull-distance` | `20` | Metres from the board beyond which the game switches itself off for you (board, pieces and panel), and back on when you come within a metre less. Moves made meanwhile show up when you return. `0` keeps it always on. |
| `volume` | `sound-volume` | `0.4` | Volume of the sound effects (moves, captures, wins, resets), from `0` to `1`, heard at full strength near the game. `0` turns them off. |
| `soundNear` | `sound-near` | `2.5` | Distance in metres from the game within which the sounds play at full `sound-volume`. |
| `soundFar` | `sound-far` | `10` | Distance in metres at which the sounds have faded out completely, so people elsewhere in the world aren't disturbed. |
| `hideBoard` | `hide-board` | `false` | `true` hides the board, e.g. to use your own. |
| `useCustomModels` | `use-custom-models` | `false` | `true` uses the GLB models in `Models/` for the pieces instead of built-in shapes. |
| `lit` |  | `true` | Uses materials that react to scene lights. `false` uses unlit materials that ignore lighting. |
| `lighting` |  | `lit` | Older form of `lit`: `lit` or `unlit`. `lit` wins if both are set. |
| `addLights` | `add-lights` | `false` | With `lit="true"`, `true` adds a directional light, for worlds that have no lights of their own. |

Settings can be written as `boardPosition` or `board-position`; the snippet uses the hyphenated form.

## How to play

Two players, 6 pits each plus a store, 4 stones per pit.

1. Click one of your pits to pick up its stones and sow them one per pit, counter-clockwise, skipping your opponent's store.
2. Last stone in your store: take another turn.
3. Last stone in an empty pit on your side: capture it and the stones in the opposite pit.
4. The game ends when one side is empty. Most stones wins.

```
    [12] [11] [10] [9] [8] [7]    ← Player 2's pits
[13]                          [6] ← Stores
    [0]  [1]  [2]  [3] [4] [5]    ← Player 1's pits
```

## Files

- `Mancala.js`: the game.

`use-custom-models` needs `Models/MancalaPit.glb`, `Models/MancalaStore.glb` and `Models/MancalaStone.glb` next to `Mancala.js`. They are not included, so it only works on your own copy of the game with those files added.
- `snippet.js`, `snippet.html`: the Creator SDK snippet and its definition.
- `index.html`: a test page with a floor and the game.
