# Windows XP Minesweeper: Technical Deep Dive

## A Complete Reconstruction Guide for Engineering Teams

This document provides every detail a technical product manager and engineering team would need to rebuild the classic Windows XP Minesweeper from scratch. It is based on a full reverse-engineering reconstruction of the original binary (SHA256: `bcff89311d792f6428468e813ac6929a346a979f907071c302f418d128eaaf41`), performed through static assembly analysis without a decompiler.

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Architecture & Module Breakdown](#2-architecture--module-breakdown)
3. [Data Model: The Board Representation](#3-data-model-the-board-representation)
4. [Core Game Logic](#4-core-game-logic)
5. [Rendering System](#5-rendering-system)
6. [Input Handling & Mouse State Machine](#6-input-handling--mouse-state-machine)
7. [Configuration & Persistence](#7-configuration--persistence)
8. [Sound System](#8-sound-system)
9. [Help System](#9-help-system)
10. [The XYZZY Cheat Code](#10-the-xyzzy-cheat-code)
11. [Surprising Findings & Bugs in the Original](#11-surprising-findings--bugs-in-the-original)
12. [UI Layout Pixel Map](#12-ui-layout-pixel-map)
13. [State Machine & Game Lifecycle](#13-state-machine--game-lifecycle)
14. [Build & Platform Details](#14-build--platform-details)
15. [File-by-File Reference](#15-file-by-file-reference)
16. [Reconstruction Notes vs. the NT 4.0 Leak](#16-reconstruction-notes-vs-the-nt-40-leak)

---

## 1. Product Overview

### What It Is

Windows Minesweeper (`winmine.exe`) is a single-player puzzle game shipped with every copy of Windows from 3.1 through XP. The player reveals cells on a grid, using numeric clues to deduce which cells contain hidden mines. Flag all mines (or reveal every safe cell) to win. Click a mine to lose.

### Product Requirements (Inferred from the Binary)

| Requirement | Detail |
|---|---|
| **Difficulty presets** | Beginner (9x9, 10 mines), Intermediate (16x16, 40 mines), Expert (30x16, 99 mines) |
| **Custom mode** | User-defined board from 9-30 wide, 9-24 tall, 10 to (H-1)*(W-1) mines (max 999) |
| **Timer** | Counts seconds 1-999, starts on first click |
| **Mine counter** | Shows remaining unflagged mines (can go negative) |
| **Best times** | Persisted per-difficulty (Beginner/Intermediate/Expert only, not Custom) |
| **Right-click cycling** | Empty -> Flag -> Question Mark -> Empty (Question Marks are optional via menu toggle) |
| **Middle-click / chord** | Reveals 3x3 area around a revealed number if flag count matches the number |
| **First-click safety** | The very first click can never be a mine. If it would be, the mine is silently relocated |
| **Sound effects** | Tick (each second), Win fanfare, Lose sound |
| **Color/Mono modes** | Switchable between color and monochrome bitmap sets |
| **Persistent settings** | Window position, difficulty, sound, marks, color mode, high scores — all saved to the Windows registry |
| **Hidden cheat code** | Typing "XYZZY" then Shift reveals mine positions via a single pixel at screen coordinate (0,0) |

---

## 2. Architecture & Module Breakdown

The application is organized into 7 modules, each with a `.c` and `.h` pair (except `resource.h` which is header-only). All modules communicate through global variables — there is no object-oriented abstraction.

```
┌─────────────────────────────────────────────────────────┐
│                    WinMain (windowing.c)                 │
│        Entry point, message loop, event dispatch         │
├─────────────┬──────────────┬────────────────────────────┤
│  game.c     │  drawing.c   │  config.c                  │
│  Board state│  Bitmap       │  Registry I/O              │
│  Mine logic │  rendering    │  Settings persistence      │
│  Win/lose   │  HUD drawing  │  INI fallback              │
├─────────────┼──────────────┼────────────────────────────┤
│  sound.c    │  help.c      │  utils.c                   │
│  PlaySound  │  HTML Help   │  Random numbers            │
│  Win32 MM   │  hhctrl.ocx  │  Error dialogs             │
└─────────────┴──────────────┴────────────────────────────┘
                    resource.h
              100+ resource ID constants
```

### Module Dependency Graph

```
windowing.c ──► game.c ──► drawing.c
     │              │           │
     ▼              ▼           ▼
  config.c       sound.c    (Win32 GDI)
     │
     ▼
  (Registry)

  help.c ──► hhctrl.ocx (loaded dynamically)
  utils.c ──► (standalone)
```

### Key Architectural Decisions

- **Everything is global.** The board array, game state flags, timer, config — all global variables. The original reverse engineer comments: *"This state variable is very bad from a code quality point of view. Why don't you just use different variables?"*
- **No heap allocation.** The entire game uses static/global arrays. The board is a fixed 27x32 byte array, sized for the maximum possible board plus borders.
- **Single-threaded, message-loop driven.** The Windows message pump drives all game logic. The timer is a `SetTimer` callback posting `WM_TIMER` messages.
- **Bitmap rendering via DIBs.** All sprites (blocks, numbers, smiles) are loaded from embedded resources as Device Independent Bitmaps and blitted to screen.

---

## 3. Data Model: The Board Representation

### The BlockArray

The board is a flat 2D array of bytes:

```c
BYTE BlockArray[27][32];  // [rows][columns]
```

- **Dimensions**: 27 rows x 32 columns — this accommodates the maximum Expert board (30 wide x 24 tall) plus a 1-cell border on all sides.
- **Indexing**: Row 0 and Row `Height+1` are borders. Column 0 and Column `Width+1` are borders. Playable cells are at `[1..Height][1..Width]`.
- **Border cells** have value `0x10` and act as sentinel values, eliminating the need for bounds checking in neighbor-counting loops.

### Block Encoding (8-bit)

Each cell is a single byte with this bit layout:

```
Bit 7 (0x80): Is Bomb
Bit 6 (0x40): Is Revealed
Bit 5 (0x20): Unused
Bits 4-0 (0x1F): State value
```

### State Values (Lower 5 Bits)

| Value | Hex  | Meaning |
|-------|------|---------|
| 0     | 0x00 | Revealed empty (0 adjacent mines) |
| 1-8   | 0x01-0x08 | Revealed number (1-8 adjacent mines) |
| 9     | 0x09 | Clicked question mark (visual feedback during mouse-down) |
| 10    | 0x0A | Black bomb (shown on loss — unrevealed mines) |
| 11    | 0x0B | Bomb with X (shown on loss — incorrectly flagged cells) |
| 12    | 0x0C | Red-background bomb (the specific mine the player clicked) |
| 13    | 0x0D | Question mark |
| 14    | 0x0E | Flag |
| 15    | 0x0F | Empty unclicked (default state) |
| 16    | 0x10 | Border cell (sentinel) |

### Key Insight: Dual-Purpose Encoding

The bomb flag (bit 7) and the state value (bits 0-4) are **independent**. A cell can be a bomb (`0x80`) AND have state "Flag" (`0x0E`), yielding `0x8E`. When revealing, the code checks `block & BLOCK_IS_BOMB` for mine detection, and `block & BLOCK_STATE_MASK` for display. This compact encoding allows a single byte to carry all cell information.

### Access Patterns

```c
// Access a cell by BoardPoint
#define ACCESS_BLOCK(point) (BlockArray[point.Row][point.Column])

// Check if a cell is in a specific state
#define BLOCK_IS_STATE(Block, State) ((Block & BLOCK_STATE_MASK) == State)

// Set a cell's state while preserving bomb/revealed flags
*pBlock = (*pBlock & 0xE0) | newState;
```

### The BoardPoint Struct

```c
typedef struct {
    int Column;  // X coordinate (1-based, column first)
    int Row;     // Y coordinate (1-based)
} BoardPoint;
```

Note: Column comes before Row in the struct. The sentinel value for "no selection" is `{-1, -1}`, and `{-2, -2}` is used after game-over (which causes a deliberate out-of-bounds access — see Bugs section).

---

## 4. Core Game Logic

### 4.1 New Game Initialization

`InitializeNewGame()` in `game.c:79`:

1. Compare current and new board dimensions to decide if the window needs resizing
2. Fill the entire `BlockArray` with `0x0F` (empty unclicked) using a reverse memset
3. Set border cells to `0x10` (top, bottom, left, right rows/columns)
4. Place mines randomly using `rand() % Width + 1` for column, `rand() % Height + 1` for row
5. If a mine would land on an occupied cell, re-roll (retry loop)
6. Reset timer to 0, set mine counter, calculate `NumberOfEmptyBlocks = (Width * Height) - Mines`
7. Set `StateFlags = STATE_GAME_IS_ON`

**Random seed**: `srand(GetTickCount())` is called once at startup.

### 4.2 Mine Placement Algorithm

```c
Mines_Copy = GameConfig.Mines;
do {
    BoardPoint randomPoint;
    do {
        randomPoint = (BoardPoint) {
            .Column = GetRandom(Width) + 1,
            .Row = GetRandom(Height) + 1
        };
    } while (ACCESS_BLOCK(randomPoint) & BLOCK_IS_BOMB);  // Re-roll if already a mine

    ACCESS_BLOCK(randomPoint) |= BLOCK_IS_BOMB;
    Mines_Copy--;
} while (Mines_Copy);
```

This is a rejection-sampling approach: pick a random cell, check if it's already a mine, try again if so. This works well when the mine density is low but degrades for near-full boards.

### 4.3 First-Click Safety

`HandleNormalBlockClick()` in `game.c:566`:

If the player's very first click (`NumberOfRevealedBlocks == 0`) lands on a mine, the function `ReplaceFirstNonBomb()` is called. It scans the board from `[1][1]` to find the first non-mine cell, swaps the mine there, and reveals the originally clicked cell.

**Bug**: The scan loop uses `<` instead of `<=` for both row and height, meaning the last row and last column are never checked as relocation targets. The original developer apparently noticed this — the reverse engineer marked it as "WIERD: LOOP IS WITHOUT AN EQUAL SIGN."

### 4.4 Flood Fill (Empty Cell Expansion)

`ExpandEmptyBlock()` in `game.c:588`:

When a cell with 0 adjacent mines is revealed, the game uses a **circular buffer BFS** (Breadth-First Search) to expand outward:

```c
int RowsList[100];     // Circular buffer for rows
int ColumnsList[100];  // Circular buffer for columns

void ExpandEmptyBlock(BoardPoint point) {
    CurrentRowColumnListIndex = 1;
    ShowBlockValue(point);  // Reveals this cell; if it has 0 neighbors, enqueues it

    int i = 1;
    while (i != CurrentRowColumnListIndex) {
        int row = RowsList[i];
        int column = ColumnsList[i];

        // Reveal all 8 neighbors
        ShowBlockValue((BoardPoint) { column - 1, row - 1 });
        ShowBlockValue((BoardPoint) { column,     row - 1 });
        ShowBlockValue((BoardPoint) { column + 1, row - 1 });
        ShowBlockValue((BoardPoint) { column - 1, row     });
        ShowBlockValue((BoardPoint) { column + 1, row     });
        ShowBlockValue((BoardPoint) { column - 1, row + 1 });
        ShowBlockValue((BoardPoint) { column,     row + 1 });
        ShowBlockValue((BoardPoint) { column + 1, row + 1 });

        i++;
        if (i == 100) { i = 0; }  // Wrap around
    }
}
```

`ShowBlockValue()` reveals a cell, computes its neighbor count, draws it, and if the neighbor count is 0, enqueues it into the circular buffer. The buffer has a fixed size of 100 — enough for any valid Minesweeper board because at most ~100 cells can be in the BFS frontier simultaneously.

**Key detail**: The circular buffer avoids heap allocation entirely. The index wraps at 100 using `if (i == 100) { i = 0; }`. This is a classic embedded-style BFS.

### 4.5 Neighbor Counting

```c
int CountNearBombs(BoardPoint point) {
    int count = 0;
    for (int loop_row = (point.Row - 1); loop_row <= (point.Row + 1); loop_row++) {
        for (int loop_column = (point.Column - 1); loop_column <= (point.Column + 1); loop_column++) {
            if (BlockArray[loop_row][loop_column] & BLOCK_IS_BOMB) {
                count++;
            }
        }
    }
    return count;
}
```

Because border cells never have the bomb flag set, this 3x3 scan never needs bounds checking. The border sentinel pattern makes this possible.

### 4.6 Right-Click State Cycling

`HandleRightClick()` in `game.c:395`:

```
Empty Unclicked ──► Flag ──► Question Mark ──► Empty Unclicked
                              (only if Mark is enabled)
```

When `GameConfig.Mark` is false, the cycle skips question marks: `Empty -> Flag -> Empty`.

Placing a flag decrements `LeftFlags`; removing a flag increments it. The flag counter can go negative (displayed with a minus sign).

### 4.7 The 3x3 "Chord" Click

When the player middle-clicks (or left+right clicks) on a revealed number, and the number of adjacent flags equals the cell's number value, all non-flagged neighbors are revealed. If any non-flagged neighbor is a mine, the game is lost.

```c
void Handle3x3BlockClick(BoardPoint point) {
    BYTE blockValue = ACCESS_BLOCK(point);
    if ((blockValue & BLOCK_IS_REVEALED) && GetFlagBlocksCount(point) == blockValue) {
        // Reveal all non-flagged neighbors...
    }
}
```

### 4.8 Win/Loss Detection

- **Win condition**: `NumberOfRevealedBlocks == NumberOfEmptyBlocks` (all non-mine cells revealed)
- **Loss condition**: A mine cell is clicked (directly or via chord)
- **Alternate win trigger**: When the last non-mine cell is revealed via flag removal (edge case in `HandleRightClick`)

On win: all mines become flags, the smiley shows sunglasses, win sound plays.
On loss: the clicked mine shows red, all other unrevealed mines show as black bombs, incorrectly flagged cells show bombs with X, the smiley shows dead face.

### 4.9 Game State Flags

A single integer `StateFlags` uses bit flags:

```c
#define STATE_GAME_IS_ON          0b00001  // Game is active
#define STATE_WINDOW_MINIMIZED    0b00010  // Window is minimized (pauses timer)
#define STATE_WINDOW_MINIMIZED_2  0b01000  // Secondary minimize flag (prevents position save)
#define STATE_GAME_FINISHED       0b10000  // Game is over
```

The reverse engineer noted this as poor code quality — separate boolean variables would be clearer.

---

## 5. Rendering System

### 5.1 Sprite System

All graphics are embedded as Win32 bitmap resources (BMP format) in the executable:

| Resource ID | Content | Sprite Size | Count |
|---|---|---|---|
| 410 | Block sprites | 16x16 px | 16 states |
| 420 | Number sprites | 13x23 px | 12 (0-9, minus, blank) |
| 430 | Smile sprites | 24x24 px | 5 states |

Each resource exists in two variants:
- **Color** (4-bit color depth): Resource ID as-is (410, 420, 430)
- **Monochrome** (1-bit): Resource ID + 1 (411, 421, 431)

### 5.2 Bitmap Loading Pipeline

1. `FindBitmapResource()` selects color or mono resource based on `GameConfig.Color`
2. `LoadResource()` loads the BMP data into memory
3. `LockResource()` pins the data and returns a `PBITMAPINFO` pointer
4. `InitializeBitmapIndexes()` computes byte offsets for each sprite within the bitmap strip
5. `ProcessBlockBitmaps()` creates 16 compatible DCs (one per block state) and blits each sprite into its own DC via `SetDIBitsToDevice()`

The byte offset calculation considers color depth:

```c
int GetBitmapByteLength(int width, int height) {
    int colorDepth = (GameConfig.Color) ? 4 : 1;
    colorDepth = (colorDepth * width + 31) / 8;
    colorDepth &= ~0b11;  // DWORD-align each scan line
    return colorDepth * height;
}
```

### 5.3 Block Drawing

```c
void DrawBlock(BoardPoint point) {
    HDC hDC = GetDC(hWnd);
    BYTE BlockValue = ACCESS_BLOCK(point) & BLOCK_STATE_MASK;
    BitBlt(hDC,
        point.Column * 16 - 4,    // X position
        point.Row * 16 + 39,      // Y position
        16, 16,                    // 16x16 block
        BlockStates[BlockValue],   // Pre-rendered DC for this state
        0, 0, SRCCOPY);
    ReleaseDC(hWnd, hDC);
}
```

The magic offsets `-4` and `+39` account for the window border and HUD area above the board.

### 5.4 The Smile Face

5 states for the face button in the top center:

| ID | State | When Shown |
|---|---|---|
| 0 | `SMILE_NORMAL` | Default — yellow smiley |
| 1 | `SMILE_WOW` | "O" face — while mouse is held down on the board |
| 2 | `SMILE_LOST` | Dead face — X eyes, game over (loss) |
| 3 | `SMILE_WINNER` | Sunglasses — game won |
| 4 | `SMILE_CLICKED` | Pressed-in smiley — while clicking the face button |

The face doubles as a "New Game" button. The click handling uses a modal loop (`HandleLeftClick`) that captures the mouse and processes `WM_MOUSEMOVE` / `WM_LBUTTONUP` events directly.

### 5.5 HUD Number Displays

Two 3-digit seven-segment-style displays:

- **Left**: Mine counter (`LeftFlags` — mines minus flags placed). Shows a minus sign for negative values.
- **Right**: Timer (0-999 seconds).

Each digit is drawn via `SetDIBitsToDevice()` at fixed pixel positions:

```c
// Mine counter digits
#define POINT_BIG_NUM_X 17   // Hundreds
#define POINT_MID_NUM_X 30   // Tens
#define POINT_LOW_NUM_X 43   // Ones
```

### 5.6 3D Border Drawing

The classic Windows "beveled" 3D effect is drawn procedurally using GDI `LineTo()` calls with alternating `R2_WHITE` and `R2_COPYPEN` raster operations:

```c
void DrawHUDRectangle(HDC hDC, RECT rect, int lines_width, char white_or_copypen);
```

- `lines_width` controls border thickness (1, 2, or 3 pixels)
- `white_or_copypen` controls which edges are light vs. dark
  - `0`: Light top-left, dark bottom-right (raised)
  - `1`: Dark top-left, light bottom-right (sunken)
  - `2`: Same color on all sides (flat, used for the smile border)

The pen color for "dark" is `RGB(128, 128, 128)` in color mode or `BLACK_PEN` in mono mode.

---

## 6. Input Handling & Mouse State Machine

### 6.1 Mouse Button Mapping

| Input | Action |
|---|---|
| Left click on face | New game (modal loop) |
| Left click on board | Reveal cell |
| Right click on board | Cycle: Empty -> Flag -> Question Mark |
| Middle click on board | Chord (3x3 reveal) |
| Left + Right click | Also chord (same as middle click) |
| Right click while left held | Convert to chord mode |

### 6.2 Mouse Capture

When a board click begins, `SetCapture(hWnd)` is called to track the mouse even outside the window. This allows:
- The "wow" face to revert if the mouse leaves the board
- Click cancellation by releasing outside the board
- Smooth tracking of which cell is under the cursor

### 6.3 Click Feedback

While the mouse is held down, unrevealed cells under the cursor show as "pressed" (empty look). For chord mode, a 3x3 area shows as pressed. `UpdateClickedBlocksState()` handles the visual transitions, swapping cells between clicked and unclicked appearance as the mouse moves.

### 6.4 Coordinate Translation

Mouse coordinates are translated from window-space to board-space:

```c
BoardPoint = {
    .Column = (LOWORD(lParam) + 4) / 16,
    .Row = (HIWORD(lParam) - 39) / 16
};
```

### 6.5 The WA_CLICKACTIVE Guard

When the window is activated by clicking on it (`WM_ACTIVATE` with `WA_CLICKACTIVE`), the `IgnoreSingleClick` flag is set. This prevents the activation click from being interpreted as a game action — a subtle but important UX detail.

### 6.6 Menu Open Guard

The `IsMenuOpen` flag (toggled by `WM_ENTERMENULOOP` / `WM_EXITMENULOOP`) prevents right-clicks from being processed while a menu is open.

---

## 7. Configuration & Persistence

### 7.1 Registry Path

```
HKEY_CURRENT_USER\Software\Microsoft\winmine
```

### 7.2 Stored Values (18 Total)

| Key | Type | Default | Range | Purpose |
|---|---|---|---|---|
| `Difficulty` | DWORD | 0 | 0-3 | 0=Beginner, 1=Intermediate, 2=Expert, 3=Custom |
| `Mines` | DWORD | 10 | 10-999 | Number of mines |
| `Height` | DWORD | 9 | 9-25 | Board height |
| `Width` | DWORD | 9 | 9-25 | Board width |
| `Xpos` | DWORD | 80 | 0-1024 | Window X position |
| `Ypos` | DWORD | 80 | 0-1024 | Window Y position |
| `Sound` | DWORD | 0 | 0-3 | Sound state |
| `Mark` | DWORD | 1 | 0-1 | Question marks enabled |
| `Menu` | DWORD | 0 | 0-2 | Menu bar visibility |
| `Tick` | DWORD | 0 | 0-1 | Timer tick sound |
| `Color` | DWORD | auto | 0-1 | Color vs. mono mode |
| `Time1` | DWORD | 999 | 0-999 | Best time, Beginner |
| `Name1` | REG_SZ | "Anonymous" | 32 chars | Best player, Beginner |
| `Time2` | DWORD | 999 | 0-999 | Best time, Intermediate |
| `Name2` | REG_SZ | "Anonymous" | 32 chars | Best player, Intermediate |
| `Time3` | DWORD | 999 | 0-999 | Best time, Expert |
| `Name3` | REG_SZ | "Anonymous" | 32 chars | Best player, Expert |
| `AlreadyPlayed` | DWORD | 0 | 0-1 | First-run flag |

### 7.3 First-Run Behavior

On first launch (`AlreadyPlayed == 0`), settings are loaded from an INI file (`entpack.ini`) rather than the registry, using `GetPrivateProfileIntW()`. After the first session, settings are saved to the registry and `AlreadyPlayed` is set to 1.

### 7.4 Color Auto-Detection

Color mode defaults based on display capabilities:

```c
HDC hDC = GetDC(GetDesktopWindow());
int desktopColors = GetDeviceCaps(hDC, NUMCOLORS);
GameConfig.Color = (desktopColors == 2) ? 0 : 1;  // Mono if only 2 colors
```

### 7.5 Lazy Save

Settings are not saved on every change. A `NeedToSaveConfigToRegistry` flag is set whenever config changes, and `SaveConfigToRegistry()` is called only once on application exit.

---

## 8. Sound System

### 8.1 Sound Resources

| ID | Sound | When Played |
|---|---|---|
| 432 | Tick | Every timer second |
| 433 | Win | Game won |
| 434 | Lose | Game lost |

### 8.2 Sound States

The `Sound` config value has 4 states:

| Value | Meaning |
|---|---|
| 0 | Sound disabled |
| 1 | Unknown/unused |
| 2 | SND_PURGE was called (sound system in transitional state) |
| 3 | Sound is active and playing |

### 8.3 Implementation

Sounds are played asynchronously from embedded resources:

```c
PlaySoundW((LPCWSTR)soundResourceId, hModule, SND_ASYNC | SND_RESOURCE);
```

The `FreeSound()` function calls `PlaySoundW(NULL, NULL, SND_PURGE)` to stop all sounds immediately.

### 8.4 Quirk: StopAllSound Return Value

```c
DWORD StopAllSound() {
    if (PlaySoundW(NULL, NULL, SND_PURGE)) {
        3;  // Dead code! Should be "return 3;"
    }
    return 2;
}
```

The expression `3;` is a statement with no effect — it does nothing. This was likely `return 3;` in the original source. As reconstructed, the function always returns 2.

---

## 9. Help System

### 9.1 Dynamic Loading

The HTML Help system is loaded dynamically to avoid a hard dependency:

1. Look up `hhctrl.ocx` path from registry: `HKCR\CLSID\{ADB880A6-D8FF-11CF-9377-00AA003B7A11}\InprocServer32`
2. Fall back to loading `hhctrl.ocx` by name
3. Get the `HtmlHelpW` function by ordinal (`0x0E`)

### 9.2 Help File Path Construction

The `.chm` help file path is derived by replacing the `.exe` extension of the module filename:

```c
DWORD dwLength = GetModuleFileNameA(hModule, ChmFilename, sizeof(ChmFilename));
PSTR copyDest = &ChmFilename[dwLength - 1];
if ((copyDest - ChmFilename) > 4 && *(copyDest - 3) == '.') {
    copyDest = copyDest - 3;
}
memcpy(copyDest, ".chm", 4);  // No null terminator!
```

### 9.3 Bugs in the Help Module

- **Missing null terminator**: `memcpy(ChmFilename, "NTHelp.chm", 10)` copies only 10 bytes of an 11-byte string (missing the `\0`)
- **Buffer overflow**: `memcpy(copyDest, ".chm", 4)` writes exactly 4 bytes without a null terminator
- **Unicode/ASCII mismatch**: The `HtmlHelpW` (Unicode) function is called with an ASCII string for the filename

These bugs exist in the original binary and are faithfully reconstructed.

---

## 10. The XYZZY Cheat Code

### How It Works

1. The player types the letters `X`, `Y`, `Z`, `Z`, `Y` on the keyboard (tracked via `WM_KEYDOWN` → `KeyDownHandler`)
2. The `CheatPasswordIndex` advances from 0 to 5 as each correct letter is typed. Any wrong letter resets it to 0.
3. Once `CheatPasswordIndex >= 5`, pressing Shift activates the cheat: `CheatPasswordIndex ^= 0x14` (toggles between values 5 and 17/21)
4. While active, mouse movement over the board reads the block under the cursor and sets the pixel at screen coordinate (0,0):
   - **Black** `(0x000000)`: Cell contains a mine
   - **White** `(0xFFFFFF)`: Cell is safe

### Implementation Detail

```c
// In MouseMoveHandler, when cheat is active:
HDC hDesktop = GetDC(NULL);
BYTE block = ACCESS_BLOCK(ClickedBlock);
SetPixel(hDesktop, 0, 0, (block & BLOCK_IS_BOMB) ? BLACK_COLOR : WHITE_COLOR);
```

The cheat writes to the **desktop DC** at pixel (0,0) — the absolute top-left corner of the screen. The player would need to look at that single pixel while moving the mouse. The `MK_CONTROL` modifier key determines when the cheat pixel is actively drawn vs. when it's drawn via the alternate path.

---

## 11. Surprising Findings & Bugs in the Original

### 11.1 First-Click Mine Relocation Bug

The `ReplaceFirstNonBomb` function scans with strict `<` instead of `<=`:

```c
for (int current_row = 1; current_row < Height; ++current_row) {
    for (int current_column = 1; current_column < Width; ++current_column) {
```

This means the last row and last column are **never** considered as relocation targets. On a 9x9 Beginner board, row 9 and column 9 are excluded. For 10 mines, this is unlikely to matter, but on a nearly-full Expert board it could theoretically fail to find a relocation cell.

### 11.2 The (-2, -2) Buffer Overflow

When the game state is not `STATE_GAME_IS_ON` during `HandleBlockClick()`:

```c
if (!(StateFlags & STATE_GAME_IS_ON)) {
    ClickedBlock = (BoardPoint) { -2, -2 };
}
// Later:
BYTE blockValue = ACCESS_BLOCK(ClickedBlock);  // BlockArray[-2][-2] = out of bounds!
```

This reads memory before the start of `BlockArray`. In practice, this memory likely contains other global variables and the read value fails the subsequent checks, so no visible bug occurs — but it is undefined behavior.

### 11.3 Reverse MemSet

Instead of `memset()`, the board is cleared with a custom backward-filling function:

```c
__inline void ReverseMemSet(PBYTE buffer, BYTE value, DWORD size) {
    do {
        size--;
        buffer[size] = value;
    } while (size != 0);
}
```

This fills from the end of the buffer toward the start. The reason for this pattern is unclear — it may be an artifact of compiler optimization in the original binary.

### 11.4 Border Initialization Off-by-One

```c
for (int row = Height + 1; row != 0; row++) {
    BlockArray[row][0] = BLOCK_STATE_BORDER_VALUE;
    BlockArray[row][Width + 1] = BLOCK_STATE_BORDER_VALUE;
}
```

The condition `row != 0` with `row++` starting from `Height + 1` means this loop wraps around through all possible integer values. In practice, because `BlockArray[0]` is handled by the column-border loop and the array is pre-filled with `0x0F`, this doesn't cause visible issues — but it's technically incorrect.

### 11.5 The `UpdateBlockStateToUnclicked` Bug

```c
void UpdateBlockStateToUnclicked(BoardPoint point) {
    PBYTE pBlock = &ACCESS_BLOCK(point);
    BYTE Block = *pBlock & BLOCK_STATE_MASK;
    BYTE res;

    if (Block == BLOCK_STATE_CLICKED_QUESTION_MARK || Block == BLOCK_STATE_READ_EMPTY) {
        res = BLOCK_STATE_QUESTION_MARK;
    } else {
        res = BLOCK_STATE_EMPTY_UNCLICKED;
    }

    *pBlock = (Block & BLOCK_STATE_FLAG) | res;  // Uses "Block" (masked value) not "*pBlock"
```

The final line uses `Block` (which was `AND`ed with `BLOCK_STATE_MASK`, giving 5 bits) and then `AND`s it with `BLOCK_STATE_FLAG` (0x0E). This discards the bomb flag (bit 7) and revealed flag (bit 6). The intent was likely `*pBlock & 0xE0` to preserve the upper flags.

### 11.6 Sound Module Dead Code

In `StopAllSound()`:

```c
if (PlaySoundW(NULL, NULL, SND_PURGE)) {
    3;  // This is a no-op, not "return 3"
}
return 2;
```

The expression `3;` compiles to nothing. This was almost certainly `return 3;` in the original source.

### 11.7 Custom Field Dialog Always Sets Difficulty to Custom

```c
void CustomFieldDialogBox() {
    DialogBoxParamW(...);
    GameConfig.Difficulty = 3;  // Always! Even if the user pressed Cancel
    // ...
}
```

Opening the Custom Field dialog and canceling still changes the difficulty to Custom. The reverse engineer marks this as "WIERD: Unconditionally change the difficulty to 3..."

### 11.8 Global Variable Architecture

The reverse engineer repeatedly notes the heavy use of globals. The game has 40+ global variables across all modules. There is no encapsulation — any module can read or write the board array, game state, or config. This was typical of early Windows C programming but would be unacceptable in a modern codebase.

---

## 12. UI Layout Pixel Map

### Window Structure

```
┌──────────────────────────────────────────────┐ ← 0,0
│ 3px raised border (top/left = white)         │
│  ┌────────────────────────────────────────┐  │ ← 9,9
│  │ 2px sunken border                      │  │
│  │  ┌──────┐           ┌──────┐          │  │
│  │  │ 999  │   😊      │ 000  │          │  │ ← 16 (Y)
│  │  │13x23 │  24x24    │13x23 │          │  │
│  │  │ each │           │ each │          │  │
│  │  └──────┘           └──────┘          │  │ ← 39
│  └────────────────────────────────────────┘  │ ← 45
│                                              │
│  ┌────────────────────────────────────────┐  │ ← 52
│  │ 3px sunken border                      │  │
│  │                                        │  │ ← 55
│  │   16x16  16x16  16x16  ...            │  │
│  │   block  block  block                 │  │
│  │                                        │  │
│  │   16x16  16x16  16x16  ...            │  │
│  │   block  block  block                 │  │
│  │                                        │  │
│  └────────────────────────────────────────┘  │
│                                              │
└──────────────────────────────────────────────┘
```

### Dimension Formulas

```c
xRight = (Width * 16) + 24;    // Total window client width
yBottom = (Height * 16) + 67;  // Total window client height
```

### Board-to-Pixel Mapping

```c
// Block pixel position:
x = column * 16 - 4;   // Column 1 starts at x=12
y = row * 16 + 39;      // Row 1 starts at y=55
```

### Mouse-to-Board Mapping

```c
column = (mouse_x + 4) / 16;
row = (mouse_y - 39) / 16;
```

### Smile Button Hit Area

```c
rect.left = (xRight - 24) / 2;
rect.right = rect.left + 24;
rect.top = 16;
rect.bottom = 40;
```

---

## 13. State Machine & Game Lifecycle

### Application Lifecycle

```
WinMain()
  ├── InitMetricsAndFirstGame()     // srand, load strings, system metrics, first-run INI
  ├── InitCommonControlsEx()        // Initialize Windows common controls
  ├── RegisterClassW()              // Register window class
  ├── InitializeConfigFromRegistry() // Load settings from registry
  ├── CreateWindowExW()             // Create main window
  ├── InitializeWindowBorder()      // Position and size window
  ├── InitializeBitmapsAndBlockArray() // Load sprites, init board
  ├── InitializeMenu()              // Setup menu bar and checkmarks
  ├── InitializeNewGame()           // Place mines, reset state
  ├── ShowWindow() / UpdateWindow()
  ├── Message Loop                  // GetMessage → TranslateAccelerator → Dispatch
  │     ├── WM_LBUTTONDOWN → Click handling
  │     ├── WM_RBUTTONDOWN → Flag/chord handling
  │     ├── WM_MBUTTONDOWN → Chord handling
  │     ├── WM_MOUSEMOVE   → Visual feedback + cheat pixel
  │     ├── WM_*BUTTONUP   → Release + reveal/action
  │     ├── WM_TIMER       → TickSeconds()
  │     ├── WM_PAINT       → RedrawUIOnDC()
  │     ├── WM_COMMAND     → Menu actions
  │     ├── WM_KEYDOWN     → Cheat code + shortcuts
  │     └── WM_DESTROY     → Cleanup
  ├── FreePenAndBlocksAndSound()    // Cleanup GDI + sound
  └── SaveConfigToRegistry()        // Persist settings (if changed)
```

### Game State Transitions

```
                    ┌──────────────┐
                    │  GAME_IS_ON  │◄──── InitializeNewGame()
                    │  (StateFlags │
                    │   bit 0 set) │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
         First Click   Normal Click   Chord Click
         (starts       (reveal or     (3x3 reveal)
          timer)        lose)
              │            │            │
              ▼            ▼            ▼
        ┌─────────┐  ┌─────────┐  ┌─────────┐
        │ Playing  │  │  Lost   │  │   Won   │
        │ (timer   │  │FinishGame│ │FinishGame│
        │  active) │  │(FALSE)  │  │(TRUE)   │
        └─────────┘  └─────────┘  └─────────┘
              │            │            │
              │            ▼            ▼
              │       STATE_GAME_FINISHED
              │       (StateFlags bit 4)
              ▼
        Click smiley or menu → InitializeNewGame() → Back to GAME_IS_ON
```

### Timer Lifecycle

1. Timer starts on the **first click** (not on new game)
2. `SetTimer(hWnd, TIMER_ID, 1000, NULL)` creates a 1-second Windows timer
3. Each `WM_TIMER` message calls `TickSeconds()` which increments and displays the counter
4. Timer stops at 999 (capped, not wrapped)
5. Timer pauses when the window is minimized (`IsTimerOnAndShowed` / `IsTimerOnTemp` swap)
6. `KillTimer()` is called on `WM_DESTROY`

---

## 14. Build & Platform Details

### Build Configuration

| Property | Value |
|---|---|
| **IDE** | Visual Studio 2017 (v141 toolset) |
| **Target SDK** | Windows 10 SDK (10.0.17134.0) |
| **Language** | C (compiled as C++) |
| **Platforms** | x86, x64 |
| **Character Set** | MultiByte |
| **Window Style** | `WS_MINIMIZEBOX \| WS_SYSMENU \| WS_DLGFRAME \| WS_BORDER` |
| **Background** | `LTGRAY_BRUSH` (stock object) |

### Linked Libraries

```
kernel32.lib    user32.lib     gdi32.lib      winspool.lib
comdlg32.lib    advapi32.lib   shell32.lib    ole32.lib
oleaut32.lib    uuid.lib       odbc32.lib     odbccp32.lib
comctl32.lib    winmm.lib
```

The critical dependencies are:
- `user32.lib` — Window management, message handling
- `gdi32.lib` — All drawing operations
- `winmm.lib` — Sound playback (`PlaySoundW`)
- `advapi32.lib` — Registry operations
- `comctl32.lib` — Common controls initialization
- `shell32.lib` — `ShellAboutW` dialog

### Window Class Configuration

```c
WNDCLASSW cls;
cls.style = 0;                      // No special styles
cls.lpfnWndProc = WindowProc;
cls.hCursor = LoadCursorW(NULL, IDC_ARROW);
cls.hbrBackground = (HBRUSH)GetStockObject(LTGRAY_BRUSH);
cls.lpszMenuName = NULL;             // Menu loaded separately
```

---

## 15. File-by-File Reference

### game.h (98 lines)
- Block encoding constants (`BLOCK_IS_BOMB`, `BLOCK_IS_REVEALED`, all state values)
- `BoardPoint` struct definition
- `BlockArray` declaration (27x32 extern)
- `ACCESS_BLOCK` and `BLOCK_IS_STATE` macros
- All game logic function declarations

### game.c (616 lines)
- **Core state**: `StateFlags`, `ClickedBlock`, `GlobalSmileId`, `IsTimerOnAndShowed`, `LeftFlags`, `Width`, `Height`, `TimerSeconds`, `NumberOfEmptyBlocks`, `NumberOfRevealedBlocks`
- **Flood fill buffers**: `RowsList[100]`, `ColumnsList[100]`, `CurrentRowColumnListIndex`
- **Functions**: `InitializeNewGame`, `RevealAllBombs`, `GetFlagBlocksCount`, `CountNearBombs`, `ExpandEmptyBlock`, `HandleNormalBlockClick`, `Handle3x3BlockClick`, `HandleRightClick`, `HandleBlockClick`, `FinishGame`, `TickSeconds`, `ReplaceFirstNonBomb`, `ShowBlockValue`, `UpdateClickedBlocksState` (normal + 3x3 variants)

### windowing.h (52 lines)
- Window extern variables (`hWnd`, `hModule`, `xRight`, `yBottom`, etc.)
- Difficulty and border flag constants
- All windowing function declarations

### windowing.c (921 lines) — The largest file
- **XYZZY cheat**: `CheatPassword[]`, `CheatPasswordIndex`, detection in `KeyDownHandler`, pixel drawing in `MouseMoveHandler`
- **Difficulty table**: `DifficultyConfigTable[]` with Beginner/Intermediate/Expert presets
- **WinMain**: Full application lifecycle — init, window creation, message loop, cleanup
- **WindowProc**: Central message dispatcher handling 15+ message types
- **Dialog procs**: `CustomFieldDialogProc`, `SaveWinnerNameDialogProc`, `WinnersDialogProc`
- **Mouse handling**: `HandleLeftClick` (smiley modal loop), `CaptureMouseInput`, `MouseMoveHandler`
- **Menu system**: `MenuHandler`, `InitializeMenu`, `InitializeCheckedMenuItems`
- **Window sizing**: `InitializeWindowBorder`, `SimpleGetSystemMetrics`

### drawing.h (37 lines)
- Smile state constants (0-4)
- All drawing function declarations

### drawing.c (443 lines)
- **Resources**: 16 block DCs, 16 block bitmaps, bitmap index arrays
- **Loading pipeline**: `LoadBitmaps` → `LoadBitmapResources` → `InitializeBitmapsIndexes` → `ProcessBlockBitmaps`
- **Drawing**: `DrawBlock`, `DisplayAllBlocks`, `DisplaySmile`, `DisplayLeftFlags`, `DisplayTimerSeconds`
- **HUD**: `DrawHUDRectangles` (5 nested rectangles), `DrawHUDRectangle` (3D border engine)
- **Cleanup**: `FreePenAndBlocks`, `FreePenAndBlocksAndSound`

### config.h (67 lines)
- Config index constants (0-17)
- Time/Name index constants
- `NameString` typedef (`WCHAR[32]`)
- `Config` struct definition (all 14 fields)

### config.c (261 lines)
- `GameConfig` global instance
- Registry key names array (18 entries)
- **Registry I/O**: `InitializeConfigFromRegistry`, `SaveConfigToRegistry`, `GetIntegerFromRegistry`, `GetStringFromRegistry`, `SetIntegerInRegistry`, `SetStringInRegistry`
- **INI fallback**: `GetIntegerFromInitFile`, `GetStringFromInitFile`
- **First-run**: `InitMetricsAndFirstGame` (seeds random, loads strings, checks `AlreadyPlayed`)

### sound.h (12 lines)
- Sound state and type constants

### sound.c (44 lines)
- `StopAllSound`, `FreeSound`, `PlayGameSound`

### help.h (8 lines)
- `ShowAboutWindow`, `ShowHelpHtml`, `DisplayHelpWindow`, `FindHtmlHelpDLL` declarations

### help.c (116 lines)
- Dynamic `hhctrl.ocx` loading
- Help file path construction (with bugs)
- About dialog via `ShellAboutW`

### utils.h (8 lines)
- `GetRandom`, `DisplayErrorMessage`, `LoadResourceString` declarations

### utils.c (32 lines)
- `GetRandom`: `rand() % maxValue`
- `DisplayErrorMessage`: Format and show error dialog
- `LoadResourceString`: Load string resource with error handling

### resource.h (82 lines)
- 100+ `#define` constants for strings, menus, dialogs, bitmaps, sounds, icons, accelerators

---

## 16. Reconstruction Notes vs. the NT 4.0 Leak

### Context

The Windows NT 4.0 source code was previously leaked (documented at [TCRF](https://tcrf.net/Minesweeper_(Windows,_1990)#Source_Code_Oddities)). This reconstruction was performed independently through pure static assembly analysis, without decompiler assistance.

### Validation

After completing the reconstruction, the author compared against the leaked source and found it was "almost identical." This provides high confidence that:

1. The module boundaries and function decomposition are accurate
2. The global variable layout matches the original
3. The algorithmic implementations (flood fill, mine placement, etc.) are faithful
4. The bugs and quirks documented above exist in the original source

### What's Missing

- **Resource files** (.rc, .dlg, bitmap files): The reconstruction includes only the C source. Building a fully functional binary would also require the original resource script and asset files.
- **Variable ordering**: The author notes that variable ordering in one module was not fully resolved from the assembly analysis.
- **Original comments and naming**: All variable and function names are the reverse engineer's choices, not the original developer's names.

---

## Appendix A: Difficulty Presets

| Difficulty | Width | Height | Mines | Mine Density |
|---|---|---|---|---|
| Beginner | 9 | 9 | 10 | 12.3% |
| Intermediate | 16 | 16 | 40 | 15.6% |
| Expert | 30 | 16 | 99 | 20.6% |
| Custom | 9-30 | 9-24 | 10 to (H-1)*(W-1) | Variable |

## Appendix B: Keyboard Shortcuts

| Key | Action |
|---|---|
| F2 | New Game (via accelerator table) |
| F4 | Toggle sound on/off |
| F5 | Hide menu bar |
| F6 | Show menu bar |
| X,Y,Z,Z,Y + Shift | Activate cheat pixel |

## Appendix C: Window Messages Handled

| Message | Handler | Purpose |
|---|---|---|
| `WM_LBUTTONDOWN` | `HandleLeftClick` / `CaptureMouseInput` | Left click |
| `WM_RBUTTONDOWN` | Direct / `CaptureMouseInput` | Right click / chord |
| `WM_MBUTTONDOWN` | `CaptureMouseInput` | Middle click (chord) |
| `WM_LBUTTONUP` / `WM_RBUTTONUP` / `WM_MBUTTONUP` | `ReleaseMouseCapture` | Button release |
| `WM_MOUSEMOVE` | `MouseMoveHandler` | Mouse tracking + cheat |
| `WM_KEYDOWN` | `KeyDownHandler` | Keyboard input + cheat code |
| `WM_COMMAND` | `MenuHandler` | Menu commands |
| `WM_SYSCOMMAND` | Direct | Minimize/restore/close |
| `WM_TIMER` | `TickSeconds` | Timer tick |
| `WM_PAINT` | `RedrawUIOnDC` | Full repaint |
| `WM_ACTIVATE` | Direct | Click-activation guard |
| `WM_WINDOWPOSCHANGED` | Direct | Save window position |
| `WM_ENTERMENULOOP` / `WM_EXITMENULOOP` | Direct | Menu state tracking |
| `WM_DESTROY` | Direct | Cleanup and quit |
