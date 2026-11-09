Most games have parts that behave completely differently: a title menu, the game itself, a pause screen, a game over screen. In CProcessing, each part is a *game state*: its own init, update and exit functions. This page shows how to switch between them.

# One state is three functions
The template's `game_init`, `game_update` and `game_exit` are one game state. A menu is another set:

```C
void menu_init(void)
{
    // set up the menu
}

void menu_update(void)
{
    // draw the menu and check for clicks, every frame
}

void menu_exit(void)
{
    // clean up before leaving the menu
}
```

[CP_Engine_SetNextGameState](Engine/#CP_Engine_SetNextGameState) switches to another state. It doesn't switch right away: the current update function finishes, and at the start of the next frame CProcessing calls the current state's exit function, then the new state's init function, then its update function every frame from then on. The init and exit functions can be `NULL` when a state doesn't need them.

# A complete example
A menu, a ten-second game and a game over screen. Press Space on the menu, press Space as many times as you can before the time runs out, and see your score.

```C
#include "cprocessing.h"
#include <stdio.h>

// Each state's update function switches to the others, so C needs to know
// their names before it sees them: these lines (prototypes) say they exist
void menu_update(void);
void play_init(void);
void play_update(void);
void game_over_update(void);

int score = 0;
float timeLeft = 0.0f;

void draw_text(const char* text, float y)
{
    CP_Settings_Fill(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Font_DrawText(text, CP_System_GetWindowWidth() / 2.0f, y);
}

// The menu
void menu_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(40, 40, 90, 255));
    CP_Settings_TextSize(40.0f);
    draw_text("Space Race", 150.0f);
    CP_Settings_TextSize(20.0f);
    draw_text("Press Space to start", 250.0f);

    if (CP_Input_KeyTriggered(KEY_SPACE))
    {
        CP_Engine_SetNextGameState(play_init, play_update, NULL);
    }
}

// The game: init runs each time it starts, so every game starts fresh
void play_init(void)
{
    score = 0;
    timeLeft = 10.0f;
}

void play_update(void)
{
    if (CP_Input_KeyTriggered(KEY_SPACE))
    {
        score++;
    }

    timeLeft -= CP_System_GetDt();
    if (timeLeft <= 0.0f)
    {
        CP_Engine_SetNextGameState(NULL, game_over_update, NULL);
    }

    char text[64] = { 0 };
    CP_Graphics_ClearBackground(CP_Color_Create(30, 90, 40, 255));
    CP_Settings_TextSize(30.0f);
    snprintf(text, sizeof(text), "Score: %d", score);
    draw_text(text, 150.0f);
    snprintf(text, sizeof(text), "Time: %.1f", timeLeft);
    draw_text(text, 250.0f);
}

// Game over
void game_over_update(void)
{
    char text[64] = { 0 };
    CP_Graphics_ClearBackground(CP_Color_Create(90, 30, 30, 255));
    CP_Settings_TextSize(30.0f);
    snprintf(text, sizeof(text), "Final score: %d", score);
    draw_text(text, 150.0f);
    CP_Settings_TextSize(20.0f);
    draw_text("R to play again, M for the menu", 250.0f);

    if (CP_Input_KeyTriggered(KEY_R))
    {
        CP_Engine_SetNextGameState(play_init, play_update, NULL);
    }
    else if (CP_Input_KeyTriggered(KEY_M))
    {
        CP_Engine_SetNextGameState(NULL, menu_update, NULL);
    }
}

int main(void)
{
    // Start on the menu
    CP_Engine_SetNextGameState(NULL, menu_update, NULL);
    CP_Engine_Run();
    return 0;
}
```

# Restarting a state
Switching to the state you're already in does nothing. To start the current state over, for example to restart a level, use [CP_Engine_SetNextGameStateForced](Engine/#CP_Engine_SetNextGameStateForced): it calls the exit function and the init function again, even though the state is the same.

```C
void level_init(void);
void level_update(void);

void level_init(void)
{
    // put the player back at the start, reset the timer...
}

void level_update(void)
{
    // R restarts the level
    if (CP_Input_KeyTriggered(KEY_R))
    {
        CP_Engine_SetNextGameStateForced(level_init, level_update, NULL);
    }
}
```

# Tips
* **Load in init, free in exit.** Images, sounds and fonts a state uses are loaded in its init function and freed in its exit function, so nothing is left loaded after the state is gone. See [Assets and paths](Assets-and-paths).
* **Reset in init.** Since init runs every time a state starts, it's the place to set the score, the timer and the positions back to their starting values.
* **Pausing** doesn't need its own state: a `paused` variable that the update function checks keeps the game's variables exactly as they were. An example is on [CP_System_GetWindowFocus](System/#CP_System_GetWindowFocus).
* **Quitting:** [CP_Engine_Terminate](Engine/#CP_Engine_Terminate) ends the program after the current frame (the current state's exit function still runs).
* [CP_Engine_SetPreUpdateFunction](Engine/#CP_Engine_SetPreUpdateFunction) and [CP_Engine_SetPostUpdateFunction](Engine/#CP_Engine_SetPostUpdateFunction) run a function every frame before or after whichever state is running, for example to draw a frame rate counter on top of every state.

# Next
* [Assets and paths](Assets-and-paths)
