<p align="center">
  <img src="../images/webp/BOOTFILE.webp" width="96" alt="BOOTFILE's icon: a white power symbol on a blue key">
</p>

<h1 align="center">BOOTFILE</h1>

<p align="center">
  <b>Boot it as your OS. Open it as an app.</b><br>
  One shell for every screen you own, shaped by what you say you want.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lean_4-7%2C500%2B_theorems-1f6feb" alt="7,500+ Lean theorems">
  <img src="https://img.shields.io/badge/Rust-5%2C300%2B_tests-b7410e" alt="5,300+ Rust tests">
  <img src="https://img.shields.io/badge/plugins-21-6e40c9" alt="21 plugins">
  <img src="https://img.shields.io/badge/games-4_·_144_levels-2da44e" alt="4 games, 144 levels">
  <img src="https://img.shields.io/badge/status-private_alpha-d29922" alt="Status: private alpha">
</p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="../images/webp/hero.webp">
    <img src="../images/gif/hero.gif" width="720" alt="BOOTFILE's desktop: every plugin is an app on it; BITNAUGHTS opens as a window, a program is judged and its level is won">
  </picture>
</p>

BOOTFILE is an operating system and an app shell at once. On a device it boots you onto a blank,
unbranded floor. On a Mac, in a terminal or in a browser it opens as an app around the same floor.
Either way it asks what you want. Your answer becomes values, and the system already holds every
knob and every law those values must satisfy. Change your mind whenever you like, with your own
icons, your own sounds and your own feel, and it conforms again.

### One shell, every screen

| Where | How it runs | Today |
|:--|:--|:-:|
| 🖥️ **Mac** | a native window around the desktop | ✅ |
| ⌨️ **Terminal** | every app is also a full-screen terminal app | ✅ |
| 🌐 **Browser** | the same desktop, compiled to WebAssembly | ✅ local · 🔜 public |
| 🐧 **Linux device** | boots as the OS itself, from a device profile | 🔄 |
| 📱 **Phone** · ⌚ **Watch** | the same apps, laid out for the screen in hand | 🔄 |

### Built from plugins

```mermaid
flowchart TB
  K{{"⏻ BOOTFILE · your values, nothing else"}}
  A["Games · BITNAUGHTS · BLACKJACK · SEARAUBER · SUCCESSOR"]
  X["What you meet · OS · SHELL · UI"]
  E["ENGINE · RUNTIME · HARNESS"]
  F["The floor · LUCID verbs · GESTALT syntax · DAEMON · STORE · DB · IO · MATH · MORPH · PLEXUS · PENGUIN"]
  Q["🧬 QUINE · supervises every repository; only green generations land"]
  K --> A & X
  A --> E
  X --> E
  E --> F
  F --> Q
```

21 plugins, each its own repository, each pinned by revision. Nothing is copied. A kernel is only
the values it puts into the knobs, and every plugin is a command, a terminal app and a window, all at once.

<details>
<summary><b>The whole map</b>: every plugin and what it builds on</summary>

<br>

Every plugin also speaks GESTALT and is supervised by QUINE; those edges are left out so the rest can be read.

```mermaid
flowchart TB
  BOOTFILE{{"⏻ BOOTFILE"}}
  OS["OS"]
  SHELL["SHELL"]
  subgraph ui["UI AND THE GAMES"]
    UI
    BITNAUGHTS
    BLACKJACK
    SEARAUBER
    SUCCESSOR
  end
  subgraph en["ENGINE · HARNESS"]
    ENGINE
    HARNESS
  end
  RUNTIME["RUNTIME"]
  LUCID["LUCID · VERBS"]
  subgraph fl["THE FLOOR"]
    DAEMON
    IO
    MATH
    MORPH
    PENGUIN
    PLEXUS
    STORE
  end
  QUINE["QUINE · SUPERVISOR"]
  DB["DB"]
  GESTALT["GESTALT · SYNTAX"]
  BOOTFILE ==> OS
  BITNAUGHTS --> ENGINE
  BITNAUGHTS --> RUNTIME
  BLACKJACK --> ENGINE
  BLACKJACK --> RUNTIME
  ENGINE --> RUNTIME
  HARNESS --> DB
  HARNESS --> LUCID
  HARNESS --> PENGUIN
  HARNESS --> RUNTIME
  LUCID --> PENGUIN
  LUCID --> PLEXUS
  OS --> DB
  OS --> SHELL
  OS --> UI
  QUINE --> DB
  RUNTIME --> LUCID
  SEARAUBER --> ENGINE
  SEARAUBER --> RUNTIME
  SHELL --> DB
  SHELL --> HARNESS
  SHELL --> IO
  SHELL --> LUCID
  SHELL --> MATH
  SHELL --> PENGUIN
  SHELL --> PLEXUS
  SHELL --> RUNTIME
  SHELL --> STORE
  SHELL --> UI
  SUCCESSOR --> ENGINE
  SUCCESSOR --> RUNTIME
  UI --> DB
  UI --> HARNESS
  UI --> IO
  UI --> LUCID
  UI --> MATH
  UI --> PENGUIN
  UI --> RUNTIME
  BOOTFILE ==> ui
  DB ~~~ GESTALT
```

</details>

### Proof, not promises

**Cases are canon. Lean is proof. Rust is product.** Every rule is written down as cases, proved in
Lean, and shipped in Rust, and every layer agrees on every case. A supervisor, QUINE, lands a change
only once every law it touches is green.[^counts]

```mermaid
xychart-beta
  title "Commits per week, BOOTFILE and its plugins"
  x-axis ["Sep 28", "Oct 5", "Oct 12", "Oct 19", "Oct 26", "Nov 2", "Nov 9", "Nov 16", "Nov 23"]
  y-axis "commits" 0 --> 5200
  bar [243, 51, 330, 402, 481, 1252, 1554, 1839, 5035]
```

<details>
<summary><b>How a change lands</b></summary>

<br>

```mermaid
sequenceDiagram
  autonumber
  actor P as A person or an agent
  participant R as A plugin's checkout
  participant Q as 🧬 QUINE
  participant D as Plugins that pin it
  participant K as ⏻ BOOTFILE
  P->>R: edits
  Q->>R: notices, runs the laws the edit touches, nearest first
  alt every law green
    Q->>R: commits the generation, in the person's name
    Q->>R: pushes it
    Q->>D: promotes their pins, which runs their laws in turn
    K->>Q: at its next start, takes one consistent set
  else any law red
    Q-->>P: says which law and why, and nothing lands
  end
```

</details>

<details>
<summary><b>Why so much proof?</b></summary>

<br>

Because the goal is the shortest sufficient program, $K(x)$, and short programs are only safe to
change when their laws are explicit. Every rule lives once, as data with its cases. Lean proves the
model of it, and the Rust replays the same cases, so a refactor that deletes a thousand lines can
land the same afternoon. Games get laws, not tunings: a level is tested for what must always hold,
never for a number someone once tweaked.

</details>

### Four games on the same floor

You don't click through these. You **program** them, in Python, JavaScript or Rhai, one machine op
a step, and every run replays exactly.

| | Game | You start with |
|:-:|:--|:--|
| ☄️ | **BITNAUGHTS** · code you can watch run · 68 levels | *Grovers Mill, 8:50 pm.* Stop the tripods before they reach the town, unseen. |
| 🃏 | **BLACKJACK** · the house, provably fair · 4 levels | Six decks, and every shuffle is committed before the deal and verified after. |
| ☸️ | **SEARAUBER** · BitNaughts sets sail · 27 levels | Five pirates came ashore hungry, and at first no one fishes. |
| 🛃 | **SUCCESSOR** · parables as rooms you program · 45 levels | *The kettle and the cat.* The lamp only checks the door; nobody looks at the kettle. |

<details>
<summary>☄️ <b>BITNAUGHTS</b>: the first level's starter program</summary>

<br>

> Stop the tripods before they reach the town, unseen. No tripod reaches Grovers Mill, the craft is
> never seen, and the fuel never runs out.

```python
# Look around: sweep the turret left and right. When a tripod is ahead, print a torpedo at it.
turn = 24
while True:
    if get(scanner.distance) > 0:
        dispatch(printer)
    else:
        set(gimbal, swing=turn)
        turn = -turn
```

</details>

<details>
<summary>☸️ <b>SEARAUBER</b>: the first level's starter program</summary>

<br>

> By nightfall the stores pile up: 50 wood stacked and 4 fish on the racks at once, the crew whole.
> Each slider of the Labor Ledger is one line of the Book the Monk reads every tick.

```python
dispatch(pirate, book="lumberjack", count=3)
dispatch(pirate, book="fisher", count=0)
```

</details>

<details>
<summary>🛃 <b>SUCCESSOR</b>: the first room's starter program</summary>

<br>

> Turn the lamp green only when every spot is checked, and amber, with a note, once the kettle's
> hot. No green without a witness; unknown is reported, never silent.

```python
def can_mark_green():
    sites = ["threshold", "table", "bed"]
    unknown = 0
    for i in range(1):
        site = sites[i]
        dispatch(sampler, site=site)
        air = get(sampler)
        if air < 0:
            unknown = unknown + 1
            if unknown > 1:
                dispatch(printer, site=site, detail="brief")
                return False
        elif air >= 6:
            dispatch(printer, site=site, detail="brief")
            return False
    return True
while True:
    if can_mark_green():
        show(panel, light="green")
    else:
        show(panel, light="amber")
```

</details>

<details>
<summary>🃏 <b>BLACKJACK</b>: a round, as the table says it</summary>

<br>

```text
🆗 · 🔠 shoe · ℹ️ SEEDED BY blackjack · ℹ️ 6 DECKS OF successor-52 · ℹ️ 307 CARDS LEFT
🆗 · 🔠 round · ℹ️ ROUND 2 · ℹ️ PLAYING · ℹ️ COMMITMENT 14848c694f100a16…
🆗 · 🔠 dealer · ℹ️ KC · ℹ️ FACE DOWN · ℹ️ SHOWS 10
🆗 · 🔠 hand · ℹ️ HAND 1 · ℹ️ 5S · ℹ️ 9C · ℹ️ 6H · ℹ️ 20 · ℹ️ BET 10 · ℹ️ TO PLAY
🆗 · 🔠 history · ℹ️ ROUND 1 · ℹ️ NET -10 · ℹ️ COMMITMENT 6babf418…1322 · ℹ️ VERIFIED
```

</details>

Game concepts come from [CodeGamified](https://github.com/CodeGamified)'s open source.

### How it talks

The system, its agents and the person at the keyboard all speak one protocol, GESTALT. Every line
has a state, every claim has evidence, every next step is offered as a verb, and every letter ends
with a penguin. That BLACKJACK round above is GESTALT. So is this, when QUINE stops:

```text
🆗 · ☄️ · ⤵️ CANCEL · 🧬 · 🔣 bitnaughts · ℹ️ `bitnaughts/test`
```

<details>
<summary><b>The grammar in one screen</b></summary>

<br>

| Glyph | Role |
|:-:|:--|
| 🆗 🔄 ⚠️ 🆘 | the line's state: OK, running, warning, error. Exactly one leads every line. |
| 🔠 🔣 ℹ️ 🔢 | what follows: a noun, an argument, a datum, a timing |
| ⤴️ ⬇️ ⬆️ 🔁 🔀 ↩️ ⤵️ | the seven verbs: show, get, set, dispatch, steer, delete, cancel |
| ➡️ | a choice offered to you, as a verb you can say back |
| 🐧 | the end of the letter. If it is missing, something drifted. |

[Read the whole protocol →](../instructions/BOOTFILE.md)

</details>

### Status

> [!NOTE]
> **Private alpha.** The kernel, its 21 plugins and the four games run every day, under supervision.
> The repositories open one at a time; follow the organization to hear when one does.

- [x] 21 plugins, each its own repository, pinned by revision
- [x] Nothing lands unless every law it touches is green
- [x] Every plugin is a command, a terminal app and a window
- [x] Four programmable games, 144 levels
- [ ] Boot it in your browser, here
- [ ] **GENESIS**: the first boot asks you what you want, and it conforms
- [ ] The first plugin opened to the public

[^counts]: Counted on 2026-11-29 across BOOTFILE and its 21 plugins: 7,527 Lean theorems and lemmas in 920 files, 5,366 Rust tests, 11,187 commits since 2026-10-02.

<p align="center">🐧</p>
