# Snake Game

The classic snake game inside a retro console, written in plain JavaScript with no libraries and no canvas.

![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-F7DF1E?logo=javascript&logoColor=black)
![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-Grid-1572B6)

**[Play it now](https://dpinto9.github.io/Snake-Game-v2/)** (needs a keyboard)

![Game in progress with a score of 65](docs/game.png)

## How to play

| Key | Action |
|---|---|
| `Enter` | Start, and play again |
| `↑` `↓` `←` `→` | Move |
| `X` | Drop an extra apple |

Eat apples to grow. Hitting a wall or yourself ends the game.

Before starting, choose a board (20x20 or 30x30) and a speed. The game then gets faster as you score:

| Mode | Start | First boost | Second boost |
|---|---|---|---|
| Slow | 10 steps/s | 14 above 30 points | 16 above 200 points |
| Fast | 15 steps/s | 18 above 40 points | 19 above 240 points |

Each apple is worth 5 points. Your high score and volume are saved in the browser.

## How it works

```mermaid
flowchart LR
    I[input.js<br/>direction] --> S
    T[game.js<br/>one step] --> S[snake.js<br/>move and grow] --> F[food.js<br/>eat and score] --> D{Wall or body?}
    D -->|no| R[Draw] --> T
    D -->|yes| G[Game over]
```

**Update first, draw after.** Each step moves the snake, checks the food and collisions, and only then draws the board. The rules never depend on what is on the screen.

**CSS Grid is the board.** Each part of the snake is an element placed by row and column. The browser does the positioning, and images and animations come from CSS.

**No turning back on yourself.** A new direction is compared with the last one actually *used*, not the last key pressed. Two quick keys in the same step can't send the snake into its own neck.

**Each part remembers its direction.** The head and tail rotate with the direction they travelled, so the tail turns a corner when it gets there, not when the head does.

**The speed changes without stopping.** A boost replaces the timer with a faster one, flashes the board and plays a sound.

## Run it

The code uses JavaScript modules, which browsers don't load from a file. Use any local server:

```bash
git clone https://github.com/Dpinto9/Snake-Game-v2.git
cd Snake-Game-v2
npx serve
```

## Project structure

```
├── index.html
├── style.css
├── Assets/            Images and sounds
└── Scripts/
    ├── game.js        Steps, speed, start and end
    ├── snake.js       Body, movement and collisions
    ├── food.js        Apples, score and high score
    ├── grid.js        Board size and limits
    ├── input.js       Keyboard
    ├── audio.js       Sounds and volume
    └── button.js      Board and speed options
```

## Next steps

- Touch controls for phones.
- Move only the elements that changed instead of drawing the board again at each step.
