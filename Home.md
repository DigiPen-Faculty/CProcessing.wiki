Welcome to the CProcessing documentation wiki!

CProcessing is a C library for making 2D games and interactive programs, patterned after [Processing](https://processing.org). It handles the window, drawing, images, text, sound and input, so a program only needs to say what to draw and how to react.

CProcessing runs on Windows, Linux and macOS, with the same functions on every platform.

# Getting started
* **Windows with Visual Studio:** download `CProcessingTemplate.zip` from the [Releases page](https://github.com/DigiPen-Faculty/CProcessing/releases), unzip it and open the solution.
* **Linux or macOS:** download `CProcessingTemplate-linux-x64.zip` or `CProcessingTemplate-macos.zip` from the [Releases page](https://github.com/DigiPen-Faculty/CProcessing/releases). Each is a CMake starter project with CProcessing already built; its README says how to build and run it.
* **Windows with CMake (for example in VS Code):** copy the [Processing_Empty_CMake](https://github.com/DigiPen-Faculty/CProcessing/tree/main/Processing_Empty_CMake) folder from the repository. It's the same starter project without the built library, so its first build downloads CProcessing and builds it from source.
* **Building CProcessing from source:** see [BUILDING.md](https://github.com/DigiPen-Faculty/CProcessing/blob/main/BUILDING.md).
* **What changed in each version:** see the [Changelog](https://github.com/DigiPen-Faculty/CProcessing/blob/main/CHANGELOG.md).
* **Offline?** Each release on the [Releases page](https://github.com/DigiPen-Faculty/CProcessing/releases) has this documentation as `CProcessing-Offline-Documentation.zip` (unzip it and open `Open CProcessing Docs.html`) and as a PDF, `CProcessing-Documentation.pdf`.

Every program has the same shape: functions for a game state's start, every frame, and end, handed to [CP_Engine_SetNextGameState](Engine/#CP_Engine_SetNextGameState), then [CP_Engine_Run](Engine/#CP_Engine_Run).

```C
#include "cprocessing.h"

void game_init(void)
{
    CP_System_SetWindowSize(800, 600);
}

void game_update(void)
{
    // Clear the screen, then draw a circle that follows the mouse
    CP_Graphics_ClearBackground(CP_Color_Create(40, 40, 40, 255));
    CP_Settings_Fill(CP_Color_Create(255, 160, 0, 255));
    CP_Graphics_DrawCircle(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 50);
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

Files the program loads, such as images, fonts and sounds, usually go in an `Assets` folder and are loaded with paths like `"Assets/player.png"`.

If you have documentation requests or suggestions, or if you find any errors, feel free to submit an issue or a pull request.

# Learn
New to CProcessing? These pages explain how it works, in this order:

1. [Your first program](Your-first-program): what's in the template, and drawing something that moves
2. [How a frame works](How-a-frame-works): what happens every frame, and what stays from one frame to the next
3. [Coordinates and position modes](Coordinates-and-position-modes): where things go in the window
4. [Using color](Using-color): red, green and blue light, transparency, and HSL
5. [Moving with delta time](Moving-with-delta-time): smooth movement at the same speed on every computer
6. [Transforms](Transforms): spinning, scaling, and a camera
7. [Game states](Game-states): menus, levels and game over screens
8. [Assets and paths](Assets-and-paths): loading images, sounds and fonts
9. [Debugging](Debugging): printing values, the debugger, and common mistakes

And for reference: [Defaults](Defaults), what every setting starts as, and the [Cheat sheet](Cheat-sheet), the most-used functions on one page.

# Documentation
- [Engine](Engine)
- [System](System)
- [Settings](Settings)
- [Color](Color)
- [Graphics](Graphics)
- [Image](Image)
- [Sound](Sound)
- [Font](Font)
- [Input](Input)
- [Math](Math)
- [Vector](Vector)
- [Matrix](Matrix)
- [Random](Random)
- [Types](Types)
