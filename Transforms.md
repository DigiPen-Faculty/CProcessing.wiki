Transforms move, turn and stretch the coordinates you draw with. They make some things much easier: spinning a shape around its middle, drawing a whole group of shapes somewhere else, or a camera that follows the player.

# Translate, rotate, scale
* [CP_Settings_Translate](Settings/#CP_Settings_Translate)`(x, y)` moves (0, 0) to (x, y). Everything drawn afterwards is shifted by that much.
* [CP_Settings_Rotate](Settings/#CP_Settings_Rotate)`(degrees)` turns the coordinates around (0, 0), clockwise.
* [CP_Settings_Scale](Settings/#CP_Settings_Scale)`(x, y)` stretches them: 2 doubles sizes and distances, 0.5 halves them, and -1 mirrors.

Each one builds on the ones before it. They're all undone at the start of every frame, so call them in your update function, every frame, before you draw. [CP_Settings_ResetMatrix](Settings/#CP_Settings_ResetMatrix) undoes them in the middle of a frame.

# Spinning a shape around its middle
[CP_Settings_Rotate](Settings/#CP_Settings_Rotate) turns around (0, 0). To spin a shape around its own middle, first move (0, 0) to where the shape goes, then rotate, then draw the shape at (0, 0):

```C
float angle = 0.0f;

void game_update(void)
{
    angle += 90.0f * CP_System_GetDt();  // a quarter turn per second

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    // Move (0, 0) to the mouse, turn, then draw at the new (0, 0)
    CP_Settings_Translate(CP_Input_GetMouseX(), CP_Input_GetMouseY());
    CP_Settings_Rotate(angle);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);  // centered on (0, 0): the default CENTER mode
}
```

The order matters. Rotating first and then translating would move the shape along the turned axes, so it would swing around the window's top left corner instead.

For a single shape, [CP_Graphics_DrawRectAdvanced](Graphics/#CP_Graphics_DrawRectAdvanced), [CP_Graphics_DrawEllipseAdvanced](Graphics/#CP_Graphics_DrawEllipseAdvanced) and [CP_Image_DrawAdvanced](Image/#CP_Image_DrawAdvanced) take an angle and do this for you. Transforms are for groups of shapes.

# Save and Restore
[CP_Settings_Save](Settings/#CP_Settings_Save) remembers the current transform (and the other settings, such as the fill color), and [CP_Settings_Restore](Settings/#CP_Settings_Restore) goes back to it. Between them, you can transform freely without affecting what's drawn after. Saves can be nested, like this moon going around a planet going around the sun:

```C
float angle = 0.0f;

void game_update(void)
{
    angle += 30.0f * CP_System_GetDt();

    CP_Graphics_ClearBackground(CP_Color_Create(10, 10, 40, 255));
    CP_Settings_NoStroke();

    // The sun, in the middle of the window
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Settings_Fill(CP_Color_Create(255, 200, 0, 255));
    CP_Graphics_DrawCircle(0.0f, 0.0f, 80.0f);

    CP_Settings_Save();
        // The planet: turn, then move out 140 pixels
        CP_Settings_Rotate(angle);
        CP_Settings_Translate(140.0f, 0.0f);
        CP_Settings_Fill(CP_Color_Create(60, 140, 255, 255));
        CP_Graphics_DrawCircle(0.0f, 0.0f, 36.0f);

        CP_Settings_Save();
            // The moon goes around the planet, four times as fast
            CP_Settings_Rotate(angle * 4.0f);
            CP_Settings_Translate(35.0f, 0.0f);
            CP_Settings_Fill(CP_Color_Create(200, 200, 200, 255));
            CP_Graphics_DrawCircle(0.0f, 0.0f, 12.0f);
        CP_Settings_Restore();
    CP_Settings_Restore();

    // Back at the sun's coordinates: this ring doesn't turn
    CP_Settings_NoFill();
    CP_Settings_Stroke(CP_Color_Create(255, 255, 255, 60));
    CP_Settings_StrokeWeight(1.0f);
    CP_Graphics_DrawCircle(0.0f, 0.0f, 280.0f);
}
```

Every [CP_Settings_Save](Settings/#CP_Settings_Save) needs a matching [CP_Settings_Restore](Settings/#CP_Settings_Restore) in the same frame.

# A camera
A camera that follows the player is a translate: move the world so the player ends up in the middle of the window. The mouse is still in window coordinates, so [CP_Input_GetMouseWorldX](Input/#CP_Input_GetMouseWorldX) and [CP_Input_GetMouseWorldY](Input/#CP_Input_GetMouseWorldY) say where it is in the world.

```C
CP_Vector player;

void game_init(void)
{
    player = CP_Vector_Set(0.0f, 0.0f);
}

void game_update(void)
{
    // Arrow keys move the player through the world
    float step = 200.0f * CP_System_GetDt();
    if (CP_Input_KeyDown(KEY_LEFT))  player.x -= step;
    if (CP_Input_KeyDown(KEY_RIGHT)) player.x += step;
    if (CP_Input_KeyDown(KEY_UP))    player.y -= step;
    if (CP_Input_KeyDown(KEY_DOWN))  player.y += step;

    CP_Graphics_ClearBackground(CP_Color_Create(230, 230, 230, 255));

    // The camera: put the player in the middle of the window
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f - player.x,
                          CP_System_GetWindowHeight() / 2.0f - player.y);

    // The world: a grid of dots, drawn at their world positions
    CP_Settings_Fill(CP_Color_Create(150, 150, 150, 255));
    for (int x = -1000; x <= 1000; x += 100)
    {
        for (int y = -1000; y <= 1000; y += 100)
        {
            CP_Graphics_DrawCircle((float)x, (float)y, 10.0f);
        }
    }

    // The player, and a marker at the mouse's position in the world
    CP_Settings_Fill(CP_Color_Create(255, 80, 80, 255));
    CP_Graphics_DrawCircle(player.x, player.y, 40.0f);
    CP_Settings_Fill(CP_Color_Create(80, 80, 255, 255));
    CP_Graphics_DrawCircle(CP_Input_GetMouseWorldX(), CP_Input_GetMouseWorldY(), 15.0f);
}
```

Add [CP_Settings_Scale](Settings/#CP_Settings_Scale) after the translate to zoom. To draw a score or a menu that stays put on the screen, call [CP_Settings_ResetMatrix](Settings/#CP_Settings_ResetMatrix) after drawing the world.

[CP_Math_ScreenToWorld](Math/#CP_Math_ScreenToWorld) and [CP_Math_WorldToScreen](Math/#CP_Math_WorldToScreen) convert any point between the two, and [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix) applies a transform made with the [Matrix](Matrix) functions.

# Next
* [Game states](Game-states)
