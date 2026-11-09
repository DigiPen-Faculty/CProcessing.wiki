A CProcessing program draws one picture at a time, like the frames of a movie. This page explains what happens in each frame, and what carries over from one frame to the next.

# The loop
[CP_Engine_Run](Engine/#CP_Engine_Run) opens the window, then:

1. calls your init function once,
2. calls your update function once per frame, about 60 times a second, until the window closes or [CP_Engine_Terminate](Engine/#CP_Engine_Terminate) is called,
3. calls your exit function once.

Each frame, CProcessing reads the keyboard, mouse and gamepads, then calls your update function, then shows what it drew. So your update function does three things, usually in this order:

1. **Input:** check keys and the mouse, for example [CP_Input_KeyDown](Input/#CP_Input_KeyDown).
2. **Update:** change your variables: move the player, count down a timer.
3. **Draw:** draw everything where it is now.

Don't wait for something inside the update function, for example with a `while` loop that runs until a key is pressed. The window only updates when your update function returns, so the program would freeze. Use a variable instead, and check it each frame.

# Drawing stays until you draw over it
CProcessing doesn't erase the window between frames. What you drew last frame is still there, and this frame draws on top of it. That's why most update functions start with [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground), which paints over everything.

Leaving it out can be useful. This program paints with the mouse: nothing is erased, so every circle stays.

```C
void game_init(void)
{
    // Clear once, at the start
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_NoStroke();
    CP_Settings_Fill(CP_Color_Create(0, 120, 255, 255));
}

void game_update(void)
{
    // While the button is held, draw a circle at the mouse.
    // There's no ClearBackground here, so the circles pile up.
    if (CP_Input_MouseDown(MOUSE_BUTTON_LEFT))
    {
        CP_Graphics_DrawCircle(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 20.0f);
    }
}
```

And this one fades instead of erasing: each frame covers the window with a nearly see-through rectangle, so older circles slowly disappear and the mouse leaves a trail.

```C
void game_update(void)
{
    // A white rectangle over the whole window, only 10% opaque
    CP_Settings_NoStroke();
    CP_Settings_RectMode(CP_POSITION_CORNER);
    CP_Settings_Fill(CP_Color_Create(255, 255, 255, 25));
    CP_Graphics_DrawRect(0.0f, 0.0f, (float)CP_System_GetWindowWidth(), (float)CP_System_GetWindowHeight());

    // Then a circle at the mouse
    CP_Settings_Fill(CP_Color_Create(255, 0, 120, 255));
    CP_Graphics_DrawCircle(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 30.0f);
}
```

# Settings stay until you change them
Settings such as [CP_Settings_Fill](Settings/#CP_Settings_Fill), [CP_Settings_Stroke](Settings/#CP_Settings_Stroke), [CP_Settings_TextSize](Settings/#CP_Settings_TextSize) and [CP_Settings_RectMode](Settings/#CP_Settings_RectMode) apply to everything drawn after them, in this frame and the next ones, until you change them again. So if the last thing you draw in a frame is black text, the first shape of the next frame is black too, unless you set its color first. Setting the color right before each thing you draw avoids surprises.

[Defaults](Defaults) lists what each setting starts as.

The exception is the transform: [CP_Settings_Translate](Settings/#CP_Settings_Translate), [CP_Settings_Rotate](Settings/#CP_Settings_Rotate) and [CP_Settings_Scale](Settings/#CP_Settings_Scale) are undone at the start of every frame, so call them every frame before you draw. See [Transforms](Transforms).

# Time
* [CP_System_GetDt](System/#CP_System_GetDt) is how long the last frame took, in seconds: about 0.0167 at 60 frames a second. Multiply speeds by it so things move at the same speed on fast and slow computers. See [Moving with delta time](Moving-with-delta-time).
* [CP_System_GetSeconds](System/#CP_System_GetSeconds) is the time since the program started.
* [CP_System_GetFrameCount](System/#CP_System_GetFrameCount) counts the frames so far.
* [CP_System_SetFrameRate](System/#CP_System_SetFrameRate) changes how many frames a second CProcessing aims for, and [CP_System_GetFrameRate](System/#CP_System_GetFrameRate) is how many it's actually getting.

# Next
* [Coordinates and position modes](Coordinates-and-position-modes)
* [Moving with delta time](Moving-with-delta-time)
