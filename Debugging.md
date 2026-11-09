When a program doesn't do what you expect, the first step is to see what it's actually doing. This page covers printing values, showing them on screen, using the debugger, and the mistakes that cause most problems.

# Printing with printf
`printf` (from `<stdio.h>`) prints text and values:

```C
#include <stdio.h>

void game_update(void)
{
    if (CP_Input_MouseClicked())
    {
        printf("Clicked at %.0f, %.0f\n", CP_Input_GetMouseX(), CP_Input_GetMouseY());
    }
}
```

Where the text appears depends on the computer:

* **Windows:** CProcessing programs open without a console window. Call [CP_System_ShowConsole](System/#CP_System_ShowConsole)`(TRUE)` (the template's `main` has it, commented out) to open one.
* **Linux and macOS:** start the program from a terminal, and the text appears there.
* **VS Code:** the debugger shows it in its Debug Console or terminal.

`%d` prints an `int`, `%f` a `float` (`%.2f` with two decimals), `%s` a string, and `\n` ends the line.

# Showing values on screen
Printing every frame makes 60 lines a second, too fast to read. For values that change all the time, like a position or a timer, draw them in the window instead. `snprintf` writes the text into a `char` array, which [CP_Font_DrawText](Font/#CP_Font_DrawText) draws:

```C
float x = 0.0f;

void game_update(void)
{
    x += 50.0f * CP_System_GetDt();

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(x, 200.0f, 40.0f);

    // The values to watch, in the top left corner
    char text[128] = { 0 };
    snprintf(text, sizeof(text), "x: %.1f  fps: %.0f", x, CP_System_GetFrameRate());
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Settings_TextSize(20.0f);
    CP_Font_DrawText(text, 10.0f, 25.0f);

    // The fill stays black until it's changed: set it back for the circle
    CP_Settings_Fill(CP_Color_Create(200, 200, 200, 255));
}
```

# The debugger
A debugger stops your program at a line you choose, a *breakpoint*, and lets you look at every variable, then run one line at a time.

* **Visual Studio:** click left of a line number (or press F9) to set a breakpoint, then start with F5. When the program stops there, hover over variables to see their values, and press F10 to run the next line or F5 to continue.
* **VS Code:** the same, with the Debug button in the status bar (see the starter project's README).

A breakpoint in an update function stops every frame, so it's often handier inside an `if`, for example where a key press or a collision is handled.

# Common mistakes
* **Dividing integers.** `1 / 2` is 0 in C, because both are integers and the fraction is thrown away. Write `1.0f / 2.0f`, or turn one side into a float: `(float)count / total`.
* **Forgetting delta time.** Moving by a fixed amount per frame changes speed with the frame rate. See [Moving with delta time](Moving-with-delta-time).
* **Seeding every frame.** Calling [CP_Random_Seed](Random/#CP_Random_Seed) in an update function gives the same "random" numbers every frame. Seed once, in init, or not at all: CProcessing seeds itself from the clock.
* **Settings left over from earlier.** A fill color or a position mode set for one shape stays set for the next ones, even in the next frame. See [How a frame works](How-a-frame-works).
* **Waiting in a loop.** A `while` loop in an update function that waits for a key or a timer freezes the program, because the window only updates when the function returns. Check once per frame instead.
* **Loading in update.** Loading an image or sound every frame is slow and wastes memory. Load in init. See [Assets and paths](Assets-and-paths).
* **A file that won't load.** The load function returns `NULL`, and nothing appears. Check the name, the uppercase and lowercase letters, and that it's in the `Assets` folder. See [Assets and paths](Assets-and-paths).
* **`=` instead of `==`.** `if (lives = 0)` sets `lives` to 0 and is always false. Most compilers warn about it: read the warnings.
* **Drawing outside the window.** A shape at (500, 300) in a 400 by 400 window isn't drawn anywhere you can see. Print its position to check.

# Next
* [Defaults](Defaults)
* [Cheat sheet](Cheat-sheet)
