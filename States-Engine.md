The **states engine** is a small, generic finite-state-machine helper bundled with pvsneslib. It lets you split a game into independent "states" (intro, title screen, menu, gameplay, game over, …), each with its own `init` and `update` function, and it takes care of calling the right functions at the right time, frame after frame.

## what is a state machine (FSM)?

It is especially useful for organizing games into clear logical sections such as menus, gameplay, pause screens, and game over states.

| State | Purpose |
|-------|---------|
| **Intro** | Show intro screen |
| **Menu** | Show menu screen, wait for START |
| **Playing** | Run game, handle input, render |
| **Paused** | Freeze game, show overlay message |
| **Game Over** | Display score, wait for restart |

Each state has its own code, logic.

## Concepts

A **state** is identified by a small integer (an enum value, e.g. `INTRO`, `MENU`).  

Each state provides exactly two functions:  
  * `staini_<STATE_ID>(void)` — called **once**, when the engine switches *into* that state.  
  * `staupd_<STATE_ID>(void)` — called **once per frame**, for as long as the state is active.  

At any point, your code can call `staSetState(NEXT_STATE)` to tell the engine "stop the current state and switch to `NEXT_STATE`". The switch actually happens on the next pass of the engine loop: the current state's `init`/`update` cycle is abandoned, `staini_<NEXT_STATE>` runs once, and then `staupd_<NEXT_STATE>` starts running every frame.

* `staProcess()` never returns — it *is* your game loop. Once you call it (after setting the first state), it loops forever, calling init/update for whichever state is current.

## Declaring your states in an include file on game side  

Your game must provide a `.h`  file which:

1. Lists every state in a `STATESDEF` macro, using `_STATEDEF`.
2. Turns that list into a `STATES` enum.

```c
#ifndef _STA_MAIN_H
#define _STA_MAIN_H

#define STATESDEF \
 _STATEDEF(INTRO) \
 _STATEDEF(TITLE) \
STATE_DEF_END

typedef enum {
    STATESDEF
    N_STATES
} STATES;

#endif
```

Each `_STATEDEF(NAME)` expands to `NAME,`, so `STATESDEF` produces a comma-separated list of enum values (`INTRO, TITLE,`).  

`N_STATES` is automatically added at the end and gives you the total number of declared states — handy for sanity checks, but not required by the engine.  

`STATE_DEF_END` is defined by the engine as nothing; it just closes the macro cleanly (no trailing backslash issues).

To add a new state, add one `_STATEDEF(YOURSTATE)` line here.

## Writing a state  

Each state lives in its own `.c` file and implements two functions named after the state:

```c
void staini_<STATE_ID>(void);   // called once, when entering the state
void staupd_<STATE_ID>(void);   // called every frame, while the state is active
```

### Example: the INTRO state (`stateintro.c`)

Base on the example you can find in `snes-examples/systems/states`.

```c
#include <snes.h>
#include "../res/libfontintro.inc"
#include "states.h"

extern u16 pad0;

void staini_INTRO(void) {
    consoleInitText(0, 16 * 2, &libfontintro_til, &libfontintro_pal);
    consoleDrawText(7, 10, "Hello Intro State!");
}

void staupd_INTRO(void) {
    pad0 = padsCurrent(0);

    if (pad0 & KEY_A) {
        staSetState(TITLE);   // leave INTRO, go to TITLE
    }
}
```

`staini_INTRO` sets up the font and prints a message. It runs exactly once.  

`staupd_INTRO` runs every frame: it reads the pad, and as soon as the player presses **A** it calls `staSetState(TITLE)`. From that point on the engine will stop calling `staupd_INTRO` and instead call `staini_TITLE` once, then `staupd_TITLE` every frame.

### Rules for state functions

Names **must** follow the `staini_<ID>` / `staupd_<ID>` pattern, where `<ID>` is exactly the identifier used in `_STATEDEF`/`_STATEINIT` (e.g. `INTRO`, `TITLE`).  

Both functions take **no parameters** and return `void`.  

Nothing stops a state's `update` function from calling `staSetState()` for another state (this is how transitions happen), or from never calling it at all (a state that never ends, e.g. a "game over — reset console" screen).

## Wiring states into the engine

In your main file, you declare which states exist for *this* game and boot the engine.

Base on the example you can find in `snes-examples/systems/states`.

```c
#include <snes.h>
#include "states.h"

// Forward-declare init/update pairs for each state
DECLARE_STATE(INTRO);
DECLARE_STATE(TITLE);

// need to undef as it is also defined (empty) in the library
#undef STATESINIT

// need to declare local states
#define STATESINIT \
 _STATEINIT(INTRO) \
 _STATEINIT(TITLE) \
STATE_DEF_END

u16 pad0;   // shared across all states

int main(void) {
    spcBoot();

    consoleSetTextMapPtr(0x6800);
    consoleSetTextGfxPtr(0x3000);
    consoleSetTextOffset(0x0100);

    bgSetGfxPtr(0, 0x2000);
    bgSetMapPtr(0, 0x6800, SC_32x32);

    setMode(BG_MODE1, 0);
    bgSetDisable(1);
    bgSetDisable(2);

    staInitEngine();      // register all states declared in STATESINIT

    setScreenOn();

    staSetState(INTRO);   // pick the first state to run

    staProcess();          // enter the state loop — never returns

    return 0;
}
```

Step by step:

1. **`DECLARE_STATE(NAME)`** — a convenience macro (see `states.h` engine header) that forward-declares `staini_NAME` and `staupd_NAME` as `extern`, so `states.c` can reference functions defined in `stateintro.c` / `statetitle.c`.
2. **`STATESINIT`** — redefined locally to list, via `_STATEINIT(NAME)`, every state that should be registered with the engine. This must mirror the list of states in your `.h` file (`STATESDEF`).
3. **`staInitEngine()`** — expands to `STATESINIT`, i.e. it calls `staInitFunctions()` once per state to register each state's init/update function pointers with the engine.
4. **`staSetState(INTRO)`** — selects which state runs first.
5. **`staProcess()`** — starts the infinite engine loop. This call does not return; it *is* the game loop from this point on.

That's all for the states engine, you can now play with it for your own game!
