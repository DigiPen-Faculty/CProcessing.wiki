Every position in CProcessing is a pair of numbers, x and y, measured in pixels. This page explains where (0, 0) is, which way is up, and how the position modes decide which part of a shape goes at the position you give.

# The window's coordinates
* (0, 0) is the **top left** corner of the window.
* **x** grows to the right.
* **y** grows **down**, not up as in math class. A bigger y is lower in the window.
* The bottom right corner is (width, height): [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth) and [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight).

The window starts 400 pixels wide and 400 tall. Change it in your init function with [CP_System_SetWindowSize](System/#CP_System_SetWindowSize), or fill the screen with [CP_System_Fullscreen](System/#CP_System_Fullscreen). Using the window's width and height, rather than numbers like 400, keeps a program working at any size:

```C
void game_update(void)
{
    float width = (float)CP_System_GetWindowWidth();
    float height = (float)CP_System_GetWindowHeight();

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    // A circle in each corner, and one in the middle
    CP_Graphics_DrawCircle(0.0f, 0.0f, 60.0f);
    CP_Graphics_DrawCircle(width, 0.0f, 60.0f);
    CP_Graphics_DrawCircle(0.0f, height, 60.0f);
    CP_Graphics_DrawCircle(width, height, 60.0f);
    CP_Graphics_DrawCircle(width / 2.0f, height / 2.0f, 60.0f);
}
```

The corner circles are cut off: only the quarter inside the window shows.

The mouse uses the same coordinates: [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX) and [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY).

# Angles
Angles are in degrees, and because y points down, **positive angles turn clockwise**. [CP_Settings_Rotate](Settings/#CP_Settings_Rotate)`(90)`, [CP_Graphics_DrawRectAdvanced](Graphics/#CP_Graphics_DrawRectAdvanced) with 90 degrees, and [CP_Image_DrawAdvanced](Image/#CP_Image_DrawAdvanced) all turn a quarter of the way clockwise. [CP_Math_Radians](Math/#CP_Math_Radians) and [CP_Math_Degrees](Math/#CP_Math_Degrees) convert to and from radians, which C's `sinf` and `cosf` use.

# Position modes: which part goes at (x, y)
When you draw a rectangle at (200, 150), is (200, 150) its middle, or its top left corner? The position mode decides:

* `CP_POSITION_CENTER` (the default): (x, y) is the **middle** of the shape.
* `CP_POSITION_CORNER`: (x, y) is the **top left corner**, and the shape extends right and down from it.

Rectangles, ellipses (and circles) and images each have their own mode: [CP_Settings_RectMode](Settings/#CP_Settings_RectMode), [CP_Settings_EllipseMode](Settings/#CP_Settings_EllipseMode) and [CP_Settings_ImageMode](Settings/#CP_Settings_ImageMode). This draws the same rectangle in both modes, with a dot at (200, 200):

```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    // CORNER: the rectangle hangs down and to the right of (200, 200)
    CP_Settings_RectMode(CP_POSITION_CORNER);
    CP_Settings_Fill(CP_Color_Create(255, 120, 120, 255));
    CP_Graphics_DrawRect(200.0f, 200.0f, 120.0f, 80.0f);

    // CENTER: the rectangle's middle is at (200, 200)
    CP_Settings_RectMode(CP_POSITION_CENTER);
    CP_Settings_Fill(CP_Color_Create(120, 120, 255, 160));
    CP_Graphics_DrawRect(200.0f, 200.0f, 120.0f, 80.0f);

    // The point (200, 200)
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Graphics_DrawCircle(200.0f, 200.0f, 8.0f);
}
```

CENTER is handy for things that move, since a character's position is usually its middle. CORNER is handy for things laid out on a grid, like tiles and menus. Pick one for each kind of shape and set it in your init function.

Lines, triangles and quads always use the exact points you give them, and text has its own setting, [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment).

# Moving the coordinates
[CP_Settings_Translate](Settings/#CP_Settings_Translate), [CP_Settings_Rotate](Settings/#CP_Settings_Rotate) and [CP_Settings_Scale](Settings/#CP_Settings_Scale) move, turn and stretch the coordinates themselves, for example to follow the player with a camera. See [Transforms](Transforms).

# Next
* [Using color](Using-color)
* [Transforms](Transforms)
