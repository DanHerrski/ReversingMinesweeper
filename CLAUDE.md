# Reversing Minesweeper - Codebase Documentation

This document provides comprehensive documentation for a reverse-engineered reconstruction of the classic Windows XP Minesweeper game. The source code was recreated through static assembly analysis **without using any decompilers**.

**Original Binary:** Windows XP Minesweeper
**SHA256:** `bcff89311d792f6428468e813ac6929a346a979f907071c302f418d128eaaf41`

---

## Project Structure

```
Minesweeper/
├── game.c / game.h         # Core game logic (615 lines)
├── windowing.c / windowing.h   # Window management & events (920 lines)
├── drawing.c / drawing.h   # Graphics rendering (442 lines)
├── config.c / config.h     # Registry/configuration (260 lines)
├── help.c / help.h         # Help system (115 lines)
├── sound.c / sound.h       # Sound effects (43 lines)
├── utils.c / utils.h       # Utilities (31 lines)
├── resource.h              # Resource IDs
└── Minesweeper.sln         # Visual Studio solution
```

### Component Relationships

```
windowing.c (Entry point: WinMain)
    ├── Creates window, loads resources
    ├── Handles all Windows messages
    ├── Routes mouse/keyboard to game.c
    └── Triggers drawing.c rendering

game.c (Core Logic)
    ├── Board state management (BlockArray)
    ├── Mine generation & placement
    ├── Click handling (normal & 3x3 chord)
    ├── Flood-fill block expansion
    └── Win/lose condition detection

drawing.c (Graphics)
    ├── Loads bitmaps from resources
    ├── Pre-renders 16 block states to DCs
    ├── Renders HUD (smile, timer, flags)
    └── Handles color/B&W switching

config.c (Persistence)
    ├── Registry read/write (HKCU\Software\Microsoft\winmine)
    ├── First-run detection via entpack.ini
    └── High score management
```

---

## Core Data Structures

### Block Array & Memory Layout

The game board is stored in a fixed 27x32 byte array with 1-block borders:

```c
BYTE BlockArray[27][32];  // [row][column], includes border padding
```

**Block Encoding (8-bit structure):**
```
Bit 7 (0x80): BLOCK_IS_BOMB     - Cell contains a mine
Bit 6 (0x40): BLOCK_IS_REVEALED - Cell has been clicked/revealed
Bit 5:        (unused)
Bits 0-4:     BLOCK_STATE       - Visual state (masked with 0x1F)
```

**Block States (5-bit values):**
| Value | Constant | Description |
|-------|----------|-------------|
| 0x00 | `BLOCK_STATE_READ_EMPTY` | Revealed empty cell |
| 0x01-0x08 | `BLOCK_STATE_NUMBER_1` to `_8` | Adjacent bomb count |
| 0x09 | `BLOCK_STATE_CLICKED_QUESTION_MARK` | Question mark being clicked |
| 0x0A | `BLOCK_STATE_BLACK_BOMB` | Revealed bomb (game over) |
| 0x0B | `BLOCK_STATE_BOMB_WITH_X` | Incorrectly flagged (not a bomb) |
| 0x0C | `BLOCK_STATE_BOMB_RED_BACKGROUND` | Exploded bomb (the one clicked) |
| 0x0D | `BLOCK_STATE_QUESTION_MARK` | Question mark |
| 0x0E | `BLOCK_STATE_FLAG` | Flagged cell |
| 0x0F | `BLOCK_STATE_EMPTY_UNCLICKED` | Default unclicked state |
| 0x10 | `BLOCK_STATE_BORDER_VALUE` | Border sentinel |

**Access Macro:**
```c
#define ACCESS_BLOCK(point) (BlockArray[point.Row][point.Column])
#define BLOCK_IS_STATE(Block, State) ((Block & BLOCK_STATE_MASK) == State)
```

### BoardPoint Structure

```c
typedef struct {
    int Column;  // X coordinate (1-based, 0 is left border)
    int Row;     // Y coordinate (1-based, 0 is top border)
} BoardPoint;

extern BoardPoint ClickedBlock;  // Currently pressed block
```

### Game Configuration

```c
typedef struct _Config {
    short Difficulty;      // 0=Beginner, 1=Intermediate, 2=Expert, 3=Custom
    int Mines;             // Mine count (10-999)
    DWORD Height;          // Board height (9-24)
    DWORD Width;           // Board width (9-30)
    int Xpos, Ypos;        // Window screen position
    int Sound;             // 0=off, 2=failed, 3=playing
    int Mark;              // Question mark toggle (0/1)
    int Tick;              // Tick sound enabled
    int Menu;              // Menu visibility
    BOOL Color;            // Color vs B&W graphics
    int Times[3];          // Best times per difficulty
    NameString Names[3];   // High score names (32 wide chars each)
} Config;
```

### State Flags

```c
// Combined into single DWORD StateFlags - poor design from original
#define STATE_GAME_IS_ON         0x01  // Game active (not finished)
#define STATE_WINDOW_MINIMIZED   0x02  // Window minimized (timer pause)
#define STATE_WINDOW_MINIMIZED_2 0x08  // Secondary minimize flag
#define STATE_GAME_FINISHED      0x10  // Game over (win or lose)
```

---

## Core Algorithms

### 1. Board Initialization (`InitializeNewGame()`)

Located in `game.c:79-124`

```c
void InitializeNewGame() {
    // 1. Check if board size changed (needs window resize vs repaint)
    // 2. Fill entire array with BLOCK_STATE_EMPTY_UNCLICKED
    // 3. Set borders with BLOCK_STATE_BORDER_VALUE
    // 4. Place mines randomly (rejection sampling)

    do {
        BoardPoint randomPoint;
        do {
            randomPoint = (BoardPoint) {
                .Column = GetRandom(Width) + 1,
                .Row = GetRandom(Height) + 1
            };
        } while (ACCESS_BLOCK(randomPoint) & BLOCK_IS_BOMB);  // Retry if occupied

        ACCESS_BLOCK(randomPoint) |= BLOCK_IS_BOMB;  // Place mine
        Mines_Copy--;
    } while (Mines_Copy);
}
```

**Border Strategy:** The 1-block border of `BLOCK_STATE_BORDER_VALUE` (0x10) eliminates bounds checking in inner loops - border cells are never bombs and never expandable.

### 2. Empty Block Expansion (Flood Fill)

Located in `game.c:588-615`

Uses a **circular buffer** instead of recursion to prevent stack overflow:

```c
int RowsList[100];      // Circular queue for rows
int ColumnsList[100];   // Circular queue for columns
int CurrentRowColumnListIndex;

void ExpandEmptyBlock(BoardPoint point) {
    CurrentRowColumnListIndex = 1;
    ShowBlockValue(point);  // Reveal clicked block

    int i = 1;
    while (i != CurrentRowColumnListIndex) {
        int row = RowsList[i];
        int column = ColumnsList[i];

        // Reveal all 8 neighbors
        ShowBlockValue((BoardPoint) { column - 1, row - 1 });
        ShowBlockValue((BoardPoint) { column,     row - 1 });
        ShowBlockValue((BoardPoint) { column + 1, row - 1 });
        ShowBlockValue((BoardPoint) { column - 1, row });
        ShowBlockValue((BoardPoint) { column + 1, row });
        ShowBlockValue((BoardPoint) { column - 1, row + 1 });
        ShowBlockValue((BoardPoint) { column,     row + 1 });
        ShowBlockValue((BoardPoint) { column + 1, row + 1 });

        i++;
        if (i == 100) i = 0;  // Wrap around
    }
}
```

`ShowBlockValue()` adds empty cells (count=0) to the queue for further expansion.

### 3. First-Click Bomb Protection

Located in `game.c:566-586`

If the player clicks a bomb on their **first move**, the game silently relocates it:

```c
void HandleNormalBlockClick(BoardPoint point) {
    if (!(*pBlock & BLOCK_IS_BOMB)) {
        ExpandEmptyBlock(point);  // Normal empty click
    }
    else if (NumberOfRevealedBlocks == 0) {
        ReplaceFirstNonBomb(point, pBlock);  // Move bomb away!
    }
    else {
        FinishGame(FALSE);  // Game over
    }
}
```

This ensures the first click never loses - a non-obvious design decision discovered through reverse engineering.

### 4. Chording (3x3 Click)

Located in `game.c:490-525`

Middle-click or left+right click on a revealed number expands adjacent cells if flags match:

```c
void Handle3x3BlockClick(BoardPoint point) {
    BYTE blockValue = ACCESS_BLOCK(point);

    // Only works if revealed AND adjacent flags == bomb count
    if ((blockValue & BLOCK_IS_REVEALED) &&
        GetFlagBlocksCount(point) == blockValue) {

        BOOL lostGame = FALSE;

        // Expand all 8 adjacent cells
        for (int row = point.Row - 1; row <= point.Row + 1; ++row) {
            for (int col = point.Column - 1; col <= point.Column + 1; ++col) {
                BYTE cell = BlockArray[row][col];

                if (cell == BLOCK_STATE_FLAG || !(cell & BLOCK_IS_BOMB)) {
                    ExpandEmptyBlock((BoardPoint) { col, row });
                } else {
                    lostGame = TRUE;
                    // Mark as exploded bomb
                    ChangeBlockState((BoardPoint) { col, row },
                        BLOCK_IS_REVEALED | BLOCK_STATE_BOMB_RED_BACKGROUND);
                }
            }
        }

        if (lostGame) FinishGame(FALSE);
    }
}
```

### 5. Right-Click Flag Cycling

Located in `game.c:395-423`

Cycles: Empty → Flag → Question Mark (if enabled) → Empty

```c
void HandleRightClick(BoardPoint point) {
    switch (blockState) {
    case BLOCK_STATE_FLAG:
        blockState = (GameConfig.Mark) ? BLOCK_STATE_QUESTION_MARK
                                       : BLOCK_STATE_EMPTY_UNCLICKED;
        AddAndDisplayLeftFlags(1);  // Increment remaining flags
        break;
    case BLOCK_STATE_QUESTION_MARK:
        blockState = BLOCK_STATE_EMPTY_UNCLICKED;
        break;
    default:
        blockState = BLOCK_STATE_FLAG;
        AddAndDisplayLeftFlags(-1);  // Decrement remaining flags
    }
}
```

---

## Graphics System

### Bitmap Resources

Located in `drawing.c`

Three bitmap sheets loaded from resources:
- **Blocks:** 16x16 pixels each, 16 states (empty, numbers 1-8, flags, bombs, etc.)
- **Numbers:** 13x23 pixels each, 12 digits (0-9, minus, blank) for timer/counter
- **Smiles:** 24x24 pixels each, 5 expressions

### Pre-rendered Block States

For performance, all 16 block states are pre-rendered into device contexts:

```c
HDC BlockStates[16];      // Pre-rendered DCs
HBITMAP BlockBitmaps[16]; // Associated bitmaps

void ProcessBlockBitmaps() {
    HDC hWndDC = GetDC(hWnd);

    for (int i = 0; i < 16; ++i) {
        BlockStates[i] = CreateCompatibleDC(hWndDC);
        BlockBitmaps[i] = CreateCompatibleBitmap(hWndDC, 16, 16);
        SelectObject(BlockStates[i], BlockBitmaps[i]);
        SetDIBitsToDevice(BlockStates[i], 0, 0, 16, 16, ...);
    }
}
```

Drawing a block is then a simple BitBlt:

```c
void DrawBlock(BoardPoint point) {
    HDC hDC = GetDC(hWnd);
    BYTE state = ACCESS_BLOCK(point) & BLOCK_STATE_MASK;
    BitBlt(hDC, point.Column * 16 - 4, point.Row * 16 + 39,
           16, 16, BlockStates[state], 0, 0, SRCCOPY);
    ReleaseDC(hWnd, hDC);
}
```

### Color vs B&W Mode

Color auto-detected from desktop:
```c
int desktopColors = GetDeviceCaps(hDC, NUMCOLORS);
GameConfig.Color = (desktopColors == 2) ? FALSE : TRUE;
```

Bitmap byte length calculation handles bit depth:
```c
int GetBitmapByteLength(int width, int height) {
    int colorDepth = (GameConfig.Color) ? 4 : 1;  // 4-bit or 1-bit
    colorDepth = (colorDepth * width + 31) / 8;
    colorDepth &= ~0b11;  // DWORD alignment
    return colorDepth * height;
}
```

### UI Layout (Pixel Coordinates)

```
y=0          ┌─────────────────────────────┐  Window top
y=9-45       │ [Flags]    :)    [Timer]    │  Control panel
y=16         │    ^       ^        ^       │  Smile at y=16
             │   17      center   -56      │  X positions
y=52         ├─────────────────────────────┤  Board top
y=55+        │ ■ ■ ■ ■ ■ ■ ■ ■ ■          │  Blocks (16px each)
             │ ■ ■ ■ ■ ■ ■ ■ ■ ■          │  First block at x=12
             └─────────────────────────────┘

Window size: xRight = (Width * 16) + 24
             yBottom = (Height * 16) + 67
```

---

## Hidden Features

### XYZZY Cheat Code

Located in `windowing.c:11, 699-737`

A hidden cheat reveals bomb locations via desktop pixel color:

```c
static WCHAR CheatPassword[] = L"XYZZY";
int CheatPasswordIndex;

// When typing "XYZZY" followed by SHIFT...
if (CheatPasswordIndex > 5 || (CheatPasswordIndex == 5 && wParam != MK_CONTROL)) {
    HDC hDesktop = GetDC(NULL);
    BYTE block = ACCESS_BLOCK(ClickedBlock);

    // Set pixel at (0,0) to BLACK if bomb, WHITE if safe
    SetPixel(hDesktop, 0, 0, (block & BLOCK_IS_BOMB) ? 0 : 0x00FFFFFF);
}
```

**How to use:** Type "XYZZY", press Shift, then hover over cells while holding Ctrl. Watch the top-left desktop pixel for bomb detection.

### Difficulty Presets

```c
DifficultyConfigItem DifficultyConfigTable[] = {
    { 10,  9,  9 },   // Beginner:     10 mines,  9x9
    { 40, 16, 16 },   // Intermediate: 40 mines, 16x16
    { 99, 16, 30 }    // Expert:       99 mines, 16x30
};
```

Custom allows: Height 9-24, Width 9-30, Mines 10 to (H-1)*(W-1) max 999.

---

## Bugs & Quirks from Reverse Engineering

### 1. Buffer Overflow Risk (`game.c:443-444`)

```c
// Setting ClickedBlock to (-2, -2) causes out-of-bounds array access
ClickedBlock = (BoardPoint) { -2, -2 };
// Later: ACCESS_BLOCK(ClickedBlock) reads BlockArray[-2][-2]
```

### 2. Off-by-One in ReplaceFirstNonBomb (`game.c:549`)

```c
// Uses < instead of <= missing last row/column
for (int current_row = 1; current_row < Height; ++current_row)
```

### 3. Missing NULL Terminator (`help.c:97, 112`)

```c
memcpy(ChmFilename, "NTHelp.chm", 10);  // No null terminator!
memcpy(copyDest, ".chm", 4);  // Buffer overflow potential
```

### 4. Orphaned Statement (`sound.c:9`)

```c
if (PlaySoundW(NULL, NULL, SND_PURGE)) {
    3;  // Should be "return 3;"
}
```

### 5. Reverse Memset

```c
// Original assembly used backwards loop optimization
__inline void ReverseMemSet(PBYTE buffer, BYTE value, DWORD size) {
    do {
        size--;
        buffer[size] = value;
    } while (size != 0);
}
```

---

## Configuration Persistence

### Registry Location

`HKEY_CURRENT_USER\Software\Microsoft\winmine`

| Value | Type | Description |
|-------|------|-------------|
| Difficulty | DWORD | 0-3 |
| Mines | DWORD | Mine count |
| Height/Width | DWORD | Board dimensions |
| Xpos/Ypos | DWORD | Window position |
| Sound | DWORD | Sound state |
| Mark | DWORD | Question marks enabled |
| Color | DWORD | Color mode |
| Time1/2/3 | DWORD | Best times |
| Name1/2/3 | REG_SZ | High score names |
| AlreadyPlayed | DWORD | First-run detection |

### First-Run Fallback

If `AlreadyPlayed` is not set, loads from `entpack.ini` file instead.

---

## Building

1. Open `Minesweeper.sln` in Visual Studio
2. Target: Windows (x86 recommended for authenticity)
3. Build → Run

**Dependencies:** Windows SDK, no external libraries.

---

## Key Insights from Reverse Engineering

1. **Border Sentinel Pattern:** Using 0x10 borders eliminates all bounds checking in game logic - any out-of-bounds access hits a border that fails all game conditions.

2. **Separated Reveal Flag:** The `BLOCK_IS_REVEALED` bit (0x40) is independent of visual state, allowing a cell to track both "was clicked" and "current display" separately.

3. **Fixed Circular Buffer:** The 100-entry expansion queue prevents recursion depth issues but could theoretically overflow on extremely sparse boards (unlikely in practice).

4. **First-Click Guarantee:** The bomb relocation on first click is invisible to the player - a subtle UX decision only discoverable through reverse engineering.

5. **Pre-rendered DCs:** Rather than computing block graphics on demand, all 16 states are pre-baked into device contexts for O(1) drawing.

6. **State Flag Abuse:** The original code packed 5+ boolean flags into a single DWORD, making code analysis difficult - explicitly commented as "very bad from a code quality point of view" in the reconstructed source.

---

## Related Resources

- [TCRF Minesweeper Analysis](https://tcrf.net/Minesweeper_(Windows,_1990)#Source_Code_Oddities) - NT 4.0 leak comparison
- Original was verified against leaked NT 4.0 source - nearly identical structure confirms accuracy of reverse engineering
