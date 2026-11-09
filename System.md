This section contains all System functions.

# Table Of Contents
* [CP_System_SetWindowSize     ](#CP_System_SetWindowSize)
* [CP_System_SetWindowPosition ](#CP_System_SetWindowPosition)
* [CP_System_Fullscreen        ](#CP_System_Fullscreen)
* [CP_System_FullscreenAdvanced](#CP_System_FullscreenAdvanced)
* [CP_System_GetWindowWidth    ](#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight   ](#CP_System_GetWindowHeight)
* [CP_System_GetDisplayWidth   ](#CP_System_GetDisplayWidth)
* [CP_System_GetDisplayHeight  ](#CP_System_GetDisplayHeight)
* [CP_System_GetDisplayRefreshRate](#CP_System_GetDisplayRefreshRate)
* [CP_System_GetWindowHandle   ](#CP_System_GetWindowHandle)
* [CP_System_SetWindowTitle    ](#CP_System_SetWindowTitle)
* [CP_System_GetWindowFocus    ](#CP_System_GetWindowFocus)
* [CP_System_ShowCursor        ](#CP_System_ShowCursor)
* [CP_System_GetCursorVisible  ](#CP_System_GetCursorVisible)
* [CP_System_SetCursorMode     ](#CP_System_SetCursorMode)
* [CP_System_GetCursorMode     ](#CP_System_GetCursorMode)
* [CP_System_ShowConsole       ](#CP_System_ShowConsole)
* [CP_System_GetConsoleVisible ](#CP_System_GetConsoleVisible)
* [CP_System_GetFrameCount     ](#CP_System_GetFrameCount)
* [CP_System_GetFrameRate      ](#CP_System_GetFrameRate)
* [CP_System_SetFrameRate      ](#CP_System_SetFrameRate)
* [CP_System_GetDt             ](#CP_System_GetDt)
* [CP_System_GetMillis         ](#CP_System_GetMillis)
* [CP_System_GetSeconds        ](#CP_System_GetSeconds)

# CP_System_SetWindowSize
This function modifies the size of the window. Typically, the window size is set in the init function.

## Function
```C
void CP_System_SetWindowSize(int new_width, int new_height);
```

### Parameters
* new_width (int) - The width to set the window to.
* new_height (int) - The height to set the window to.

### Return
This function does not return anything.

## Example
```C
void game_init(void)
{
    // Set the window size to a small square
    CP_System_SetWindowSize(10, 10);

    // Set the background to white
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)

# CP_System_SetWindowPosition
This function sets the position of the application window within the user's monitor screen. The top-left corner of the window will be set to the position provided. Note: The position (0, 0) is at the top left of the monitor screen.

## Function
```C
void CP_System_SetWindowPosition(int x, int y);
```

### Parameters
* x (int) - The X coordinate of the window's top-left corner.
* y (int) - The Y coordinate of the window's top-left corner.

### Return
This function does not return anything.

## Example
```C
void game_init(void)
{
    // Set the window position to be 100 pixels from the top of the screen
    // and 200 pixels from the left edge of the screen
    CP_System_SetWindowPosition(200, 100);
}
```

## Related

# CP_System_Fullscreen
This function sets the window to fullscreen. It automatically sets the window's width and height to the monitor's width and height. With more than one monitor, the window goes fullscreen on the monitor it is on (in 3.1.0 and later; before that, always on the primary monitor). Use [CP_System_FullscreenAdvanced](#CP_System_FullscreenAdvanced) to specify a pixel width and height for the fullscreen window.

## Function
```C
void CP_System_Fullscreen(void);
```

### Parameters
This function has no parameters.

### Return
This function does not return anything.

## Example
```C
void game_init(void)
{
    // Set the window to fill the screen
    CP_System_Fullscreen();

    // Set the background to black
    CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)

# CP_System_FullscreenAdvanced
This function sets the window to fullscreen like [CP_System_Fullscreen](#CP_System_Fullscreen) but lets you set the pixel aspect ratio of the screen as well. If you try to set the screen to an aspect ratio unsupported by the monitor, it will be set to the closest aspect ratio possible.

## Function
```C
void CP_System_FullscreenAdvanced(int targetWidth, int targetHeight);
```

### Parameters
* targetWidth (int) - The pixel width of the window.
* targetHeight (int) - The pixel height of the window.

### Return
This function does not return anything.

## Example
```C
// Horizontal position of the square
float x_pos;

void game_init(void)
{
    // Start the square at the left of the screen
    x_pos = 0;

    // Set the square to draw yellow
    CP_Settings_Fill(CP_Color_Create(255, 255, 0, 255));

    // Set the window to fullscreen 1280x720
    CP_System_FullscreenAdvanced(1280, 720);
}

void game_update(void)
{
    // Set background to black
    CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));

    // Draw the square
    CP_Graphics_DrawRect(x_pos, CP_System_GetWindowHeight() / 2.0f, 100, 100);
    x_pos += 2;

    // If space pressed, reset the state
    if (CP_Input_KeyTriggered(KEY_SPACE))
        CP_Engine_SetNextGameStateForced(game_init, game_update, NULL);
    else if (CP_Input_KeyTriggered(KEY_Q))
        CP_Engine_Terminate();
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Engine_SetNextGameStateForced](Engine/#CP_Engine_SetNextGameStateForced)
* [CP_Engine_Terminate](Engine/#CP_Engine_Terminate)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_System_GetWindowWidth
Gets the width of the window's drawing area, excluding the window frame. It is in the same units as drawing and the mouse position, so `CP_System_GetWindowWidth() / 2.0f` is the middle of the window.

On high-DPI screens, such as a Retina Mac, the window has more pixels than that. Before version 3.0.1, this function returned the pixel count there instead, twice the drawing size on a Retina Mac.

## Function
```C
int CP_System_GetWindowWidth(void);
```

### Parameters
This function has no parameters.

### Return
* int - The width of the game window.

## Example
```C
void game_update(void)
{
    // Clear the background to a blue color
    CP_Graphics_ClearBackground(CP_Color_Create(20, 200, 255, 255));

    // Draw a rectangle in the middle of the window
    CP_Graphics_DrawRect(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f, 25.0f, 25.0f);
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_System_GetWindowHeight
Gets the height of the window's drawing area, excluding the window frame. It is in the same units as drawing and the mouse position, so `CP_System_GetWindowHeight() / 2.0f` is the middle of the window.

On high-DPI screens, such as a Retina Mac, the window has more pixels than that. Before version 3.0.1, this function returned the pixel count there instead, twice the drawing size on a Retina Mac.

## Function
```C
int CP_System_GetWindowHeight(void);
```

### Parameters
This function has no parameters.

### Return
* int - The height of the game window.

## Example
```C
void game_update(void)
{
    // Clear the background to a blue color
    CP_Graphics_ClearBackground(CP_Color_Create(20, 200, 255, 255));

    // Draw a rectangle in the middle of the window
    CP_Graphics_DrawRect(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f, 25.0f, 25.0f);
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)

# CP_System_GetDisplayWidth
Gets the width of the monitor the window is on, in the same units as [CP_System_GetWindowWidth](#CP_System_GetWindowWidth). With more than one monitor, that is the monitor with most of the window on it (in 3.1.0 and later; before that, always the primary monitor).

## Function
```C
int CP_System_GetDisplayWidth(void);
```

### Parameters
This function has no parameters.

### Return
* int - The width of the monitor.

## Example
```C
void game_init(void)
{
    // Set the window size to the same size as the screen
    CP_System_SetWindowSize(CP_System_GetDisplayWidth(), CP_System_GetDisplayHeight());
}
```

## Related
* [CP_System_SetWindowSize](System/#CP_System_SetWindowSize)
* [CP_System_GetDisplayHeight](System/#CP_System_GetDisplayHeight)

# CP_System_GetDisplayHeight
Gets the height of the monitor the window is on, in the same units as [CP_System_GetWindowHeight](#CP_System_GetWindowHeight). With more than one monitor, that is the monitor with most of the window on it (in 3.1.0 and later; before that, always the primary monitor).

## Function
```C
int CP_System_GetDisplayHeight(void);
```

### Parameters
This function has no parameters.

### Return
* int - The height of the monitor.

## Example
```C
void game_init(void)
{
    // Set the window size to the same size as the screen
    CP_System_SetWindowSize(CP_System_GetDisplayWidth(), CP_System_GetDisplayHeight());
}
```

## Related
* [CP_System_SetWindowSize](System/#CP_System_SetWindowSize)
* [CP_System_GetDisplayWidth](System/#CP_System_GetDisplayWidth)

# CP_System_GetDisplayRefreshRate
Gets the refresh rate of the monitor the window is on, in Hz (in 3.1.0 and later; before that, the primary monitor's). It returns 0 before [CP_Engine_Run](Engine/#CP_Engine_Run).

## Function
```C
int CP_System_GetDisplayRefreshRate(void);
```

### Parameters
This function has no parameters.

### Return
* int - The refresh rate in Hz. (60Hz, 120Hz, 144Hz etc.)

## Example
```C
void game_init(void)
{
    // Match the simulation frame rate to the refresh rate of the monitor
    CP_System_SetFrameRate(CP_System_GetDisplayRefreshRate());
}
```

## Related
* [CP_System_SetFrameRate](System/#CP_System_SetFrameRate)
* [CP_System_GetFrameRate](System/#CP_System_GetFrameRate)
* [CP_System_GetDisplayWidth](System/#CP_System_GetDisplayWidth)
* [CP_System_GetDisplayHeight](System/#CP_System_GetDisplayHeight)

# CP_System_GetWindowHandle
Returns the operating system's handle for the program's window, for use with that platform's own APIs. Most programs never need it.

The handle is returned as a `CP_WindowHandle`, which is a `void*`. Cast it to the platform's type:

* Windows - `HWND` (include `<windows.h>` yourself; `cprocessing.h` doesn't include it)
* macOS - `NSWindow*`
* Linux - the X11 `Window` id, or `NULL` under Wayland

Before version 3.0 this function returned an `HWND`.

## Function
```C
CP_WindowHandle CP_System_GetWindowHandle(void);
```

### Parameters
This function has no parameters.

### Return
* CP_WindowHandle (void*) - The native window handle, or NULL if there is none (before CP_Engine_Run, or under Wayland).

## Example
<!-- no-compile -->
```C
#include <windows.h>
#include "cprocessing.h"

void game_init(void)
{
    // Flash the window's taskbar button (Windows only)
    HWND hwnd = (HWND)CP_System_GetWindowHandle();
    FlashWindow(hwnd, TRUE);
}
```

# CP_System_SetWindowTitle
Sets the title of the running program. It can be called before [CP_Engine_Run](Engine/#CP_Engine_Run); the title is used when the window opens.

## Function
```C
void CP_System_SetWindowTitle(const char* title);
```

### Parameters
* title (const char*) - The string containing the title to change the title bar to.

### Return
This function does not return anything.

## Example
```C
void game_update(void)
{
    // Set the window title to the number of frames that have passed.
    char buffer[256] = { 0 };
    snprintf(buffer, sizeof(buffer), "%u frames have passed", CP_System_GetFrameCount());
    CP_System_SetWindowTitle(buffer);
}
```

# CP_System_GetWindowFocus
Checks the focus state of the running program.

## Function
```C
CP_BOOL CP_System_GetWindowFocus(void);
```

### Parameters
This function has no parameters.

### Return
This function returns TRUE if the window has focus and FALSE otherwise.

## Example
```C
CP_BOOL paused = FALSE;

void game_update(void)
{
    // Pause by itself when the player switches to another window
    if (CP_System_GetWindowFocus() == FALSE)
    {
        paused = TRUE;
    }

    // Space carries on
    if (paused && CP_Input_KeyTriggered(KEY_SPACE))
    {
        paused = FALSE;
    }

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(paused ? "Paused: press Space to carry on" : "Playing", 20.0f, 40.0f);
}
```

## Related
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
* [CP_Engine_SetNextGameState](Engine/#CP_Engine_SetNextGameState)

# CP_System_ShowCursor
This function sets whether the cursor is visible or not. Typically, it is used in the init function. It can be called before [CP_Engine_Run](Engine/#CP_Engine_Run); the setting is applied when the window opens. Use [CP_System_GetCursorVisible](#CP_System_GetCursorVisible) to check the current setting.

Showing the cursor sets the normal [cursor mode](#CP_System_SetCursorMode) and hiding it sets the hidden mode, so showing it also releases a captured or disabled cursor. To keep the cursor in the window, or for mouse look, see [CP_System_SetCursorMode](#CP_System_SetCursorMode).

## Function
```C
void CP_System_ShowCursor(CP_BOOL show);
```

### Parameters
* show (CP_BOOL) - True/False for whether the cursor is visible.

### Return
This function does not return anything.

## Example
```C
CP_BOOL cursor = TRUE;

void game_init(void)
{
    // Set the window to fullscreen
    CP_System_Fullscreen();

    // Show the cursor
    CP_System_ShowCursor(cursor);
}

void game_update(void)
{
    // Check if the spacebar is triggered
    if (CP_Input_KeyTriggered(KEY_SPACE))
    {
        // Swap whether the cursor is shown
        cursor = !cursor;
        CP_System_ShowCursor(cursor);
    }
}
```

## Related
* [CP_System_Fullscreen](System/#CP_System_Fullscreen)
* [CP_System_GetCursorVisible](System/#CP_System_GetCursorVisible)
* [CP_System_SetCursorMode](System/#CP_System_SetCursorMode)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_System_GetCursorVisible
Returns whether the mouse cursor is set to be visible, as last set by [CP_System_ShowCursor](#CP_System_ShowCursor) or [CP_System_SetCursorMode](#CP_System_SetCursorMode). The cursor is visible by default. It is visible in the normal and captured cursor modes, and hidden in the hidden and disabled modes.

## Function
```C
CP_BOOL CP_System_GetCursorVisible(void);
```

### Parameters
This function has no parameters.

### Return
* CP_BOOL - TRUE if the cursor is visible, FALSE if it is hidden.

## Example
```C
void game_update(void)
{
    // Toggle the cursor when H is pressed
    if (CP_Input_KeyTriggered(KEY_H))
    {
        CP_System_ShowCursor(!CP_System_GetCursorVisible());
    }
}
```

## Related
* [CP_System_ShowCursor](System/#CP_System_ShowCursor)
* [CP_System_GetCursorMode](System/#CP_System_GetCursorMode)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_System_SetCursorMode
Sets how the mouse cursor behaves over the window. Added in version 3.1.

* CP_CURSOR_NORMAL - The default: the cursor is visible and free to leave the window.
* CP_CURSOR_HIDDEN - The cursor is hidden while it is over the window, the same as `CP_System_ShowCursor(FALSE)`.
* CP_CURSOR_CAPTURED - The cursor is visible and kept inside the window. On macOS the cursor isn't kept in the window yet, because GLFW doesn't support it there; it acts like CP_CURSOR_NORMAL.
* CP_CURSOR_DISABLED - The cursor is hidden and its movement is unlimited, for mouse look in first-person games. Use [CP_Input_GetMouseDeltaX](Input/#CP_Input_GetMouseDeltaX) and [CP_Input_GetMouseDeltaY](Input/#CP_Input_GetMouseDeltaY): the mouse position keeps going past the edges of the window. Where the computer supports it, the movement comes without the operating system's mouse acceleration.

When the window loses focus, for example with Alt+Tab or Cmd+Tab, a captured or disabled cursor is released, and the mode comes back when the window has focus again.

It can be called before [CP_Engine_Run](Engine/#CP_Engine_Run); the mode is applied when the window opens.

## Function
```C
void CP_System_SetCursorMode(CP_CURSOR_MODE mode);
```

### Parameters
* mode ([CP_CURSOR_MODE](Types/#CP_CURSOR_MODE)) - How the cursor behaves, one of the four modes above.

### Return
This function does not return anything.

## Example
```C
float cameraAngle = 0.0f;

void game_init(void)
{
    // Hide the cursor and let the mouse turn the camera
    CP_System_SetCursorMode(CP_CURSOR_DISABLED);
}

void game_update(void)
{
    // Turn the camera by how far the mouse moved this frame
    cameraAngle += CP_Input_GetMouseDeltaX() * 0.25f;

    // P gives the cursor back, for a pause menu
    if (CP_Input_KeyTriggered(KEY_P))
    {
        CP_System_SetCursorMode(CP_CURSOR_NORMAL);
    }
}
```

## Related
* [CP_System_GetCursorMode](System/#CP_System_GetCursorMode)
* [CP_System_ShowCursor](System/#CP_System_ShowCursor)
* [CP_Input_GetMouseDeltaX](Input/#CP_Input_GetMouseDeltaX)
* [CP_CURSOR_MODE](Types/#CP_CURSOR_MODE)

# CP_System_GetCursorMode
Returns the cursor mode last set by [CP_System_SetCursorMode](#CP_System_SetCursorMode) or [CP_System_ShowCursor](#CP_System_ShowCursor). The mode is CP_CURSOR_NORMAL by default. On macOS it returns CP_CURSOR_CAPTURED after that mode is set, even though the cursor isn't kept in the window there. Added in version 3.1.

## Function
```C
CP_CURSOR_MODE CP_System_GetCursorMode(void);
```

### Parameters
This function has no parameters.

### Return
* [CP_CURSOR_MODE](Types/#CP_CURSOR_MODE) - The current cursor mode.

## Example
```C
void game_update(void)
{
    // Tab switches between mouse look and a normal cursor
    if (CP_Input_KeyTriggered(KEY_TAB))
    {
        if (CP_System_GetCursorMode() == CP_CURSOR_DISABLED)
        {
            CP_System_SetCursorMode(CP_CURSOR_NORMAL);
        }
        else
        {
            CP_System_SetCursorMode(CP_CURSOR_DISABLED);
        }
    }
}
```

## Related
* [CP_System_SetCursorMode](System/#CP_System_SetCursorMode)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_System_ShowConsole
Shows or hides a console where `printf` output appears, for printf debugging.

On Windows, a CProcessing program normally starts without a console. The first time the console is shown, the program uses the terminal it was started from, or else opens a console window. Hiding the console only hides it; output printed while it is hidden is still there when it is shown again. The console window has no close button, because closing it would end the whole program. A terminal the program was started from is never hidden.

On Linux and macOS, `printf` output goes to the terminal the program was started from. There is no console window to open, so run the program from a terminal to see its output.

On every platform, showing the console makes each `printf` appear immediately, so output isn't lost if the program crashes right after printing.

It can be called at any time, including in main before [CP_Engine_Run](Engine/#CP_Engine_Run).

## Function
```C
void CP_System_ShowConsole(CP_BOOL show);
```

### Parameters
* show (CP_BOOL) - TRUE to show the console, FALSE to hide it.

### Return
This function does not return anything.

## Example
```C
#include <stdio.h>
#include "cprocessing.h"

void game_update(void)
{
    if (CP_Input_MouseClicked())
    {
        printf("Clicked at %.0f, %.0f\n", CP_Input_GetMouseX(), CP_Input_GetMouseY());
    }

    // C shows or hides the console
    if (CP_Input_KeyTriggered(KEY_C))
    {
        CP_System_ShowConsole(!CP_System_GetConsoleVisible());
    }
}

int main(void)
{
    CP_System_ShowConsole(TRUE);
    CP_Engine_SetNextGameState(NULL, game_update, NULL);
    CP_Engine_Run();
    return 0;
}
```

## Related
* [CP_System_GetConsoleVisible](System/#CP_System_GetConsoleVisible)

# CP_System_GetConsoleVisible
Returns whether a console showing the program's output is visible.

On Windows this is TRUE while a console is shown, and FALSE before the first CP_System_ShowConsole(TRUE) or after the console is hidden. On Linux and macOS it is TRUE when the program's output goes to a terminal.

## Function
```C
CP_BOOL CP_System_GetConsoleVisible(void);
```

### Parameters
This function has no parameters.

### Return
* CP_BOOL - TRUE if the console is visible, FALSE otherwise.

## Example
```C
void game_update(void)
{
    // Toggle the console when C is pressed
    if (CP_Input_KeyTriggered(KEY_C))
    {
        CP_System_ShowConsole(!CP_System_GetConsoleVisible());
    }
}
```

## Related
* [CP_System_ShowConsole](System/#CP_System_ShowConsole)

# CP_System_GetFrameCount
Returns the current frame count. The frame count is 1 during the first frame and goes up by one every frame until the program ends.

Note: the frame count can't be set by the user and isn't reset when changing game states.

## Function
```C
unsigned CP_System_GetFrameCount(void);
```

### Parameters
This function has no parameters.

### Return
* unsigned - The current frame count.

## Example
```C
void game_update(void)
{
    // print the current frame count to the center of the window
    CP_Settings_TextSize(200);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));

    int currentFrameCount = CP_System_GetFrameCount();

    char buffer[16] = { 0 };
    snprintf(buffer, sizeof(buffer), "%i", currentFrameCount);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_System_GetFrameRate
Returns the current frames per second.

## Function
```C
float CP_System_GetFrameRate(void);
```

### Parameters
This function has no parameters.

### Return
* float - The current number of frames per second.

## Example
```C
void game_update(void)
{
    // print the current frame rate to the center of the window
    CP_Settings_TextSize(200);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));

    float currentFrameRate = CP_System_GetFrameRate();

    char buffer[16] = { 0 };
    snprintf(buffer, sizeof(buffer), "%.1f", currentFrameRate );
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)

# CP_System_SetFrameRate
Sets the target frame rate (fps) for the application.

The internal frame rate controller manages when each update call happens. If the processing required to complete one update finishes quickly then the frame rate controller will idle the CPU. Once the total desired frame time has passed it will then start the next frame. If the processing required to complete one update takes longer than one frame's worth of time then the next frame will start immediately.

## Function
```C
void CP_System_SetFrameRate(float fps);
```

### Parameters
* fps (float) - The target application update speed in frames per second.

### Return
This function does not return anything.

## Example
```C
void game_init(void)
{
    // set framerate to 2 fps (slow)
    CP_System_SetFrameRate(2.0f);

    // initialize settings
    CP_Settings_TextSize(200);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
}

void game_update(void)
{
    // clear the screen
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // print the current frame count to the center of the window
    int currentFrameCount = CP_System_GetFrameCount();

    char buffer[16] = { 0 };
    snprintf(buffer, sizeof(buffer), "%i", currentFrameCount);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_System_GetFrameCount](System/#CP_System_GetFrameCount)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_System_GetDt
Returns the elapsed time (in seconds) from the last frame. This is very important when making frame independent calculations such as movement or physics.

## Function
```C
float CP_System_GetDt(void);
```

### Parameters
This function has no parameters.

### Return
* float - The fraction of a second that has passed since the last frame.

## Example
```C
void game_init(void)
{
    // initialize settings
    CP_Settings_TextSize(150);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
}

void game_update(void)
{
    // clear the background
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // get dt and then print total elapsed time
    float currentElapsedTime = CP_System_GetDt();
    static float totalElapsedTime = 0;
    totalElapsedTime += currentElapsedTime;

    char buffer[16] = { 0 };
    snprintf(buffer, sizeof(buffer), "%.2f", totalElapsedTime);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_System_GetMillis
Returns the total milliseconds from the start of the program.

NOTE: This number is always increasing and cannot be changed or reset by the user.

## Function
```C
float CP_System_GetMillis(void);
```

### Parameters
This function has no parameters.

### Return
* float - The milliseconds that have passed since the program started.

## Example
```C
void game_init(void)
{
    // initialize settings
    CP_Settings_TextSize(150);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
}

void game_update(void)
{
    // clear the background
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // print milliseconds since program start
    float totalMillis = CP_System_GetMillis();

    char buffer[16] = { 0 };
    snprintf(buffer, sizeof(buffer), "%.1f", totalMillis);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_System_GetSeconds
Returns the total number of seconds from the start of the program.

NOTE: This number is always increasing and cannot be changed or reset by the user.

## Function
```C
float CP_System_GetSeconds(void);
```

### Parameters
This function has no parameters.

### Return
* float - The number of seconds that have passed since the program started.

## Example
```C
void game_init(void)
{
    // initialize settings
    CP_Settings_TextSize(150);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
}

void game_update(void)
{
    // clear the background
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // print seconds since program start
    float totalSeconds = CP_System_GetSeconds();

    char buffer[16] = { 0 };
    snprintf(buffer, sizeof(buffer), "%.2f", totalSeconds);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
