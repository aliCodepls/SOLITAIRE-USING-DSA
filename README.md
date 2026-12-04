<div align="center">

# Console Solitaire

**Klondike solitaire in the terminal, built on hand-written data structures with no STL containers.**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Data Structures](https://img.shields.io/badge/DSA-linked%20lists%20%C2%B7%20stacks-orange)

</div>

---

## Data structures

| Part of the game | Structure | Why |
|---|---|---|
| 7 tableau columns | `LINKEDLIST<card>` (doubly linked list with iterators) | Moving a run of cards means splicing from the middle of a column |
| Stock, waste and 4 foundations | `Stack<card>` (templated, linked) | Only the top card is ever used |
| Undo history | `Stack<char>` of encoded commands | The last move is undone first |
| Moves | `command` class | Stores action, source, destination and card count, and works out the reverse |

Both containers are templates written from scratch in `list.h` and `stack.h`.

## Features

- Shuffled 52-card deck, dealt into the standard Klondike layout
- Moves between tableau, waste and foundations, including runs of several cards
- Rule checks for alternating colors, descending ranks and foundations by suit
- **Unlimited undo**
- Colored ANSI terminal output

## Controls

| Key | Action |
|---|---|
| `s` | Draw from stock to waste (or `W` to recycle the waste) |
| `m` | Move. Then type `m,<from>,<to>,<count>`, for example `m,W,3,1` or `m,2,F,1` |
| `z` | Undo the last move |
| `e` | Exit |

Locations: `0`–`6` are the tableau columns, `S` is stock, `W` is waste, `F` is foundation.

## Build and run

The source is in `solitaire using dsa.zip`.

```bash
unzip "solitaire using dsa.zip" && cd solitaire
g++ -std=c++17 -o solitaire solitare.cpp card.cpp
./solitaire
```

> On Linux or macOS, change `#include "Card.h"` in `stack.h` to `#include "card.h"`, because
> those file systems are case-sensitive. Use a terminal with ANSI color support.
