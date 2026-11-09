This page walks through a first CProcessing program: what's in the template, how a program is shaped, and how to draw something that moves.

# Get the template
Download the template for your computer from the [Releases page](https://github.com/DigiPen-Faculty/CProcessing/releases) (the [Home](Home) page says which file), unzip it, and build and run it once before changing anything. A grey window opens: CProcessing is working.

The template has:

* `main.c`, your program. Everything on this page happens in this file.
* An `Assets` folder, for the images, sounds and fonts your program loads. It starts with the DigiPen logo, some drum sounds and piano notes to try out. See [Assets and paths](Assets-and-paths).
* The CProcessing library, already built, and the project files that build your program with it.

# The shape of every program
Open `main.c`. Every CProcessing program has the same four parts:

```C
#include "cprocessing.h"

// Runs once, when the program starts
void game_init(void)
{
}

// Runs every frame, 60 times a second
void game_update(void)
{
}

// Runs once, when the program ends
void game_exit(void)
{
}

int main(void)
{
    CP_Engine_SetNextGameState(game_init, game_update, game_exit);
    CP_Engine_Run();
    return 0;
}
```

* `#include "cprocessing.h"` gives your program every CProcessing function. They all start with `CP_`.
* `game_init` sets things up: the window size, starting values, images to load.
* `game_update` is where the program happens. It runs again and again, once per *frame*, about 60 times a second. Each time, it checks the keyboard and mouse, moves things, and draws them.
* `game_exit` cleans up, for example freeing images you loaded.
* `main` tells CProcessing which three functions to use, with [CP_Engine_SetNextGameState](Engine/#CP_Engine_SetNextGameState), then starts it with [CP_Engine_Run](Engine/#CP_Engine_Run). `CP_Engine_Run` opens the window and keeps calling your functions until the window is closed.

The names `game_init`, `game_update` and `game_exit` are only a convention: you can name them anything, as long as `main` passes the same names. Bigger programs have several sets of these functions, one for each part of the game, such as a menu and a level. See [Game states](Game-states).

# Draw something
Fill in `game_init` and `game_update` like this, and run it:

```C
#include "cprocessing.h"

void game_init(void)
{
    // A bigger window, with a name
    CP_System_SetWindowSize(800, 600);
    CP_System_SetWindowTitle("My First Program");
}

void game_update(void)
{
    // Paint the whole window dark grey: this erases the last frame
    CP_Graphics_ClearBackground(CP_Color_Create(40, 40, 40, 255));

    // Orange shapes from here on
    CP_Settings_Fill(CP_Color_Create(255, 160, 0, 255));

    // A circle 50 pixels across, wherever the mouse is
    CP_Graphics_DrawCircle(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 50.0f);
}

void game_exit(void)
{
}

int main(void)
{
    CP_Engine_SetNextGameState(game_init, game_update, game_exit);
    CP_Engine_Run();
    return 0;
}
```

Move the mouse over the window: the circle follows it. Every frame, `game_update` paints over the last frame and draws the circle where the mouse is now.

Colors are made of red, green, blue and alpha (opacity), each from 0 to 255: `CP_Color_Create(255, 160, 0, 255)` is all red, a bit more than half green, no blue, and fully opaque. See [Using color](Using-color).

# Try this
* Change the numbers in `CP_Color_Create` to make the circle and the background other colors.
* Make the circle bigger when the mouse button is held down: [CP_Input_MouseDown](Input/#CP_Input_MouseDown)`(MOUSE_BUTTON_LEFT)` is `TRUE` while it is.
* Delete the `CP_Graphics_ClearBackground` line. What happens, and why? [How a frame works](How-a-frame-works) explains it.

# Next
* [How a frame works](How-a-frame-works): what happens every frame, and what stays from one frame to the next.
* [Coordinates and position modes](Coordinates-and-position-modes): where things go in the window.
* The [Cheat sheet](Cheat-sheet): the functions you'll use most, on one page.
