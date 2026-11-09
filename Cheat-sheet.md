The functions you'll use most, on one page. Each name links to its full entry. Positions and sizes are `float`s, in pixels; (0, 0) is the top left and y points down. Colors are 0 to 255.

# Program shape
```C
#include "cprocessing.h"

void game_init(void)   { /* once, at the start: window size, loading */ }
void game_update(void) { /* every frame: input, update, draw */ }
void game_exit(void)   { /* once, at the end: free what you loaded */ }

int main(void)
{
    CP_Engine_SetNextGameState(game_init, game_update, game_exit);
    CP_Engine_Run();
    return 0;
}
```

# Window and time
| Function | Does |
|---|---|
| [CP_System_SetWindowSize](System/#CP_System_SetWindowSize)`(w, h)` | window size (starts 400 by 400) |
| [CP_System_Fullscreen](System/#CP_System_Fullscreen)`()` | fill the screen |
| [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)`()`, [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)`()` | window size, as `int`s |
| [CP_System_SetWindowTitle](System/#CP_System_SetWindowTitle)`("My Game")` | the window's title |
| [CP_System_GetDt](System/#CP_System_GetDt)`()` | seconds the last frame took: multiply speeds by it |
| [CP_System_GetSeconds](System/#CP_System_GetSeconds)`()` | seconds since the start |
| [CP_System_SetFrameRate](System/#CP_System_SetFrameRate)`(fps)` | frames per second to aim for (starts at 60) |
| [CP_Engine_SetNextGameState](Engine/#CP_Engine_SetNextGameState)`(init, update, exit)` | switch to another [game state](Game-states) |
| [CP_Engine_Terminate](Engine/#CP_Engine_Terminate)`()` | quit |

# Drawing
| Function | Does |
|---|---|
| [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)`(color)` | paint the whole window |
| [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)`(x, y, diameter)` | circle |
| [CP_Graphics_DrawEllipse](Graphics/#CP_Graphics_DrawEllipse)`(x, y, w, h)` | ellipse |
| [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)`(x, y, w, h)` | rectangle |
| [CP_Graphics_DrawRectAdvanced](Graphics/#CP_Graphics_DrawRectAdvanced)`(x, y, w, h, degrees, cornerRadius)` | turned, rounded rectangle |
| [CP_Graphics_DrawLine](Graphics/#CP_Graphics_DrawLine)`(x1, y1, x2, y2)` | line |
| [CP_Graphics_DrawTriangle](Graphics/#CP_Graphics_DrawTriangle)`(x1, y1, x2, y2, x3, y3)` | triangle |
| [CP_Graphics_DrawPoint](Graphics/#CP_Graphics_DrawPoint)`(x, y)` | point (stroke color and weight) |
| [CP_Font_DrawText](Font/#CP_Font_DrawText)`("text", x, y)` | text |

# Settings (they stay until changed)
| Function | Does |
|---|---|
| [CP_Color_Create](Color/#CP_Color_Create)`(r, g, b, a)` | a color; `a` 255 is solid, 0 invisible |
| [CP_Settings_Fill](Settings/#CP_Settings_Fill)`(color)`, [CP_Settings_NoFill](Settings/#CP_Settings_NoFill)`()` | inside color of shapes, and text color |
| [CP_Settings_Stroke](Settings/#CP_Settings_Stroke)`(color)`, [CP_Settings_NoStroke](Settings/#CP_Settings_NoStroke)`()` | outline and line color |
| [CP_Settings_StrokeWeight](Settings/#CP_Settings_StrokeWeight)`(pixels)` | outline and line thickness (starts at 3) |
| [CP_Settings_RectMode](Settings/#CP_Settings_RectMode)`(CP_POSITION_CORNER)` | (x, y) is the top left, not the middle; also EllipseMode, ImageMode |
| [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)`(size)` | text size (starts at 16) |
| [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)`(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE)` | center text on (x, y) |
| [CP_Settings_Translate](Settings/#CP_Settings_Translate)`(x, y)`, [CP_Settings_Rotate](Settings/#CP_Settings_Rotate)`(degrees)`, [CP_Settings_Scale](Settings/#CP_Settings_Scale)`(x, y)` | move, turn, stretch what's drawn after; undone every frame ([Transforms](Transforms)) |
| [CP_Settings_Save](Settings/#CP_Settings_Save)`()`, [CP_Settings_Restore](Settings/#CP_Settings_Restore)`()` | remember the settings, and go back to them |

All the starting values are on [Defaults](Defaults).

# Input
| Function | Does |
|---|---|
| [CP_Input_KeyDown](Input/#CP_Input_KeyDown)`(KEY_W)` | `TRUE` every frame the key is held: movement |
| [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)`(KEY_SPACE)` | `TRUE` only on the frame it's pressed: jump, shoot, menus |
| [CP_Input_KeyReleased](Input/#CP_Input_KeyReleased)`(KEY_SPACE)` | `TRUE` only on the frame it's let go |
| [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)`()`, [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)`()` | mouse position |
| [CP_Input_MouseClicked](Input/#CP_Input_MouseClicked)`()` | `TRUE` on the frame the left button is clicked |
| [CP_Input_MouseDown](Input/#CP_Input_MouseDown)`(MOUSE_BUTTON_LEFT)` | `TRUE` while the button is held |
| [CP_Input_MouseWheel](Input/#CP_Input_MouseWheel)`()` | wheel movement this frame |
| [CP_Input_GamepadDown](Input/#CP_Input_GamepadDown)`(GAMEPAD_A)` | gamepad button held; also Triggered and Released |
| [CP_Input_GamepadLeftStick](Input/#CP_Input_GamepadLeftStick)`()` | stick position as a [CP_Vector](Types/#CP_Vector), -1 to 1 |

Keys are `KEY_A` to `KEY_Z`, `KEY_0` to `KEY_9`, `KEY_SPACE`, `KEY_ENTER`, `KEY_ESCAPE`, `KEY_UP`, `KEY_DOWN`, `KEY_LEFT`, `KEY_RIGHT`, `KEY_LEFT_SHIFT` and more: see [CP_KEY](Types/#CP_KEY).

# Images, sounds and fonts
Load in init, free in exit. Paths look like `"Assets/player.png"` ([Assets and paths](Assets-and-paths)).

| Function | Does |
|---|---|
| [CP_Image_Load](Image/#CP_Image_Load)`("Assets/player.png")` | load an image (`NULL` if it can't) |
| [CP_Image_Draw](Image/#CP_Image_Draw)`(image, x, y, w, h, alpha)` | draw it |
| [CP_Image_DrawAdvanced](Image/#CP_Image_DrawAdvanced)`(image, x, y, w, h, alpha, degrees)` | draw it turned |
| [CP_Image_Free](Image/#CP_Image_Free)`(&image)` | free it |
| [CP_Sound_Load](Sound/#CP_Sound_Load)`("Assets/jump.wav")` | load a sound |
| [CP_Sound_Play](Sound/#CP_Sound_Play)`(sound)` | play it once |
| [CP_Sound_LoadStream](Sound/#CP_Sound_LoadStream)`("Assets/music.ogg")` | load music, which [CP_Sound_Play](Sound/#CP_Sound_Play) loops |
| [CP_Sound_Free](Sound/#CP_Sound_Free)`(&sound)` | free it |
| [CP_Font_Load](Font/#CP_Font_Load)`("Assets/title.ttf")`, [CP_Font_Set](Font/#CP_Font_Set)`(font)` | use another font |

# Math and random numbers
| Function | Does |
|---|---|
| [CP_Random_RangeInt](Random/#CP_Random_RangeInt)`(1, 6)` | random whole number, 1 to 6 |
| [CP_Random_RangeFloat](Random/#CP_Random_RangeFloat)`(0.0f, 1.0f)` | random number with a fraction |
| [CP_Math_ClampFloat](Math/#CP_Math_ClampFloat)`(value, min, max)` | keep a value in a range |
| [CP_Math_Distance](Math/#CP_Math_Distance)`(x1, y1, x2, y2)` | distance between two points: circles touch when it's less than the sum of their radii |
| [CP_Math_LerpFloat](Math/#CP_Math_LerpFloat)`(a, b, t)` | from `a` (t = 0) to `b` (t = 1) |
| [CP_Vector_Set](Vector/#CP_Vector_Set)`(x, y)` | a vector: `.x` and `.y` |
| [CP_Vector_Add](Vector/#CP_Vector_Add), [CP_Vector_Subtract](Vector/#CP_Vector_Subtract), [CP_Vector_Scale](Vector/#CP_Vector_Scale)`(v, s)` | vector math |
| [CP_Vector_Normalize](Vector/#CP_Vector_Normalize)`(v)`, [CP_Vector_Length](Vector/#CP_Vector_Length)`(v)` | direction (length 1), and length |

# Remember
* Clear the background at the start of each frame, or what was drawn before stays.
* Multiply speeds by [CP_System_GetDt](System/#CP_System_GetDt)`()` ([Moving with delta time](Moving-with-delta-time)).
* `1 / 2` is 0 in C: write `1.0f / 2.0f`.
* Never wait in a loop in an update function: check once per frame instead.
* More on the [Debugging](Debugging) page.
