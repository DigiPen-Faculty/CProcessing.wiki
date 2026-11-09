This section contains all C_Processing types declared in cprocessing_common.h

# Table Of Contents
* [CP_BOOL](#CP_BOOL)
* [CP_Image](#CP_Image)
* [CP_Sound](#CP_Sound)
* [CP_Font](#CP_Font)
* [CP_Color](#CP_Color)
* [CP_ColorHSL](#CP_ColorHSL)
* [CP_LINE_CAP_MODE](#CP_LINE_CAP_MODE)
* [CP_LINE_JOINT_MODE](#CP_LINE_JOINT_MODE)
* [CP_POSITION_MODE](#CP_POSITION_MODE)
* [CP_BLEND_MODE](#CP_BLEND_MODE)
* [CP_IMAGE_FILTER_MODE](#CP_IMAGE_FILTER_MODE)
* [CP_IMAGE_WRAP_MODE](#CP_IMAGE_WRAP_MODE)
* [CP_TEXT_ALIGN_HORIZONTAL](#CP_TEXT_ALIGN_HORIZONTAL)
* [CP_TEXT_ALIGN_VERTICAL](#CP_TEXT_ALIGN_VERTICAL)
* [CP_SOUND_GROUP](#CP_SOUND_GROUP)
* [CP_Vector](#CP_Vector)
* [CP_Matrix](#CP_Matrix)
* [CP_KEY](#CP_KEY)
* [CP_MOUSE](#CP_MOUSE)
* [CP_GAMEPAD](#CP_GAMEPAD)
* [CP_MAX_GAMEPADS](#CP_MAX_GAMEPADS)
* [CP_CURSOR_MODE](#CP_CURSOR_MODE)

# CP_BOOL
A TRUE (1) or FALSE (0) type.

# CP_Image
A type used to store loaded images.

## Related
* [All Image Functions](Image)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_Draw](Image/#CP_Image_Draw)
* [CP_Image_Free](Image/#CP_Image_Free)

# CP_Sound
A type used to store loaded sounds.

## Related
* [All Sound Functions](Sound)
* [CP_Sound_Load](Sound/#CP_Sound_Load)
* [CP_Sound_Play](Sound/#CP_Sound_Play)
* [CP_Sound_Free](Sound/#CP_Sound_Free)

# CP_Font
A type used to store loaded fonts.

## Related
* [All Font Functions](Font)
* [CP_Font_Load](Font/#CP_Font_Load)
* [CP_Font_Set](Font/#CP_Font_Set)
* [CP_Font_Free](Font/#CP_Font_Free)

# CP_Color
A type that stores red, green, blue, and alpha values of a color (RGBA). Each color is represented by a number between 0 and 255.

## Common Colors
* black - CP_Color_Create(0, 0, 0, 255)
* white - CP_Color_Create(255, 255, 255, 255)
* gray 50% - CP_Color_Create(128, 128, 128, 255)
* red - CP_Color_Create(255, 0, 0, 255)
* green - CP_Color_Create(0, 255, 0, 255)
* blue - CP_Color_Create(0, 0, 255, 255)

## Related
* [All Color Functions](Color)
* [CP_ColorHSL](#CP_ColorHSL)
* [CP_Color_Create](Color/#CP_Color_Create)

# CP_ColorHSL
A type that stores the hue, saturation, light, and alpha of a color (HSLA). Hue has a range of 0 - 360, Saturation and Light have a range of 0 - 100, and Alpha has a range of 0 - 255.

## Related
* [All HSL Color Functions](Color)
* [CP_ColorHSL_Create](Color/#CP_ColorHSL_Create)

# CP_LINE_CAP_MODE
Indicates how the ends of lines should be drawn. The default is CP_LINE_CAP_BUTT.

## Valid Enums
* CP_LINE_CAP_BUTT
* CP_LINE_CAP_ROUND
* CP_LINE_CAP_SQUARE

## Related
* [CP_Settings_LineCapMode](Settings/#CP_Settings_LineCapMode)

# CP_LINE_JOINT_MODE
Controls how sharp corners are when drawing. Default is CP_LINE_JOINT_BEVEL.

## Valid Enums
* CP_LINE_JOINT_ROUND
* CP_LINE_JOINT_BEVEL
* CP_LINE_JOINT_MITER

## Related
* [CP_Settings_LineJointMode](Settings/#CP_Settings_LineJointMode)

# CP_POSITION_MODE
Controls the local origin for drawing functions. Center will draw objects from the center, corner will draw from the top left corner.

## Valid Enums
* CP_POSITION_CENTER
* CP_POSITION_CORNER

## Related
* [CP_Settings_RectMode](Settings/#CP_Settings_RectMode)
* [CP_Settings_EllipseMode](Settings/#CP_Settings_EllipseMode)
* [CP_Settings_ImageMode](Settings/#CP_Settings_ImageMode)

# CP_BLEND_MODE
Controls the math that is done when two colors are drawn on top of each other. CP_BLEND_ALPHA is the default.

## Valid Enums
* CP_BLEND_ALPHA - Blends the two colors together naturally
* CP_BLEND_ADD - Adds the overlapping color values together
* CP_BLEND_SUBTRACT - Subtracts the first color from the second color
* CP_BLEND_MULTIPLY - Multiplies the color values together
* CP_BLEND_MIN - Takes the lower values in each color
* CP_BLEND_MAX - Takes the highest values in each color

## Related
* [CP_Settings_BlendMode](Settings/#CP_Settings_BlendMode)

# CP_IMAGE_FILTER_MODE
Chooses how images are drawn bigger or smaller than their own size.

## Valid Enums
* CP_IMAGE_FILTER_NEAREST - Uses the nearest pixel of the image: sharp edges, good for pixel art
* CP_IMAGE_FILTER_LINEAR - Blends neighboring pixels together for a smooth look (the default)

## Related
* [CP_Settings_ImageFilterMode](Settings/#CP_Settings_ImageFilterMode)

# CP_IMAGE_WRAP_MODE
Controls the math for what happens at the edge of textures.

## Valid Enums
* CP_IMAGE_WRAP_CLAMP - Samples the edge of the border when drawing texels outside the image
* CP_IMAGE_WRAP_CLAMP_EDGE - Samples the pixel closest to the edge of the border when drawing texels outside the image
* CP_IMAGE_WRAP_REPEAT - Consistently repeats the image when drawing texels outside the image
* cp_IMAGE_WRAP_MIRROR - Consistently mirrors the image when drawing texels outside the image

## Related
* [CP_Settings_ImageWrapMode](Settings/#CP_Settings_ImageWrapMode)

# CP_TEXT_ALIGN_HORIZONTAL
Controls the horizontal alignment of text when drawing.

## Valid Enums
* CP_TEXT_ALIGN_H_LEFT - Aligns it so the starting point is to the left of the text and grows towards the right.
* CP_TEXT_ALIGN_H_CENTER - Aligns it so the starting point is the center of the text and it grows outward.
* CP_TEXT_ALIGN_H_RIGHT - Aligns it so the starting point is to the right of the text and grows towards the left.

## Related
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)

# CP_TEXT_ALIGN_VERTICAL
Controls the vertical alignment of text when drawing.

## Valid Enums
* CP_TEXT_ALIGN_V_TOP - Aligns it so that the starting point is above the tallest letter in the text.
* CP_TEXT_ALIGN_V_MIDDLE - Aligns it so the starting point is in the center (vertically) of the text.
* CP_TEXT_ALIGN_V_BOTTOM - Aligns it so that the starting point is below the lowest letter in the text, including tails (such as lower-case g).
* CP_TEXT_ALIGN_V_BASELINE - Aligns it so that the starting point is below the letters in the text, excluding tails.

## Related
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)

# CP_SOUND_GROUP
Allows for the organization of sounds within different groups.

## Valid Enums
* CP_SOUND_GROUP_0
* CP_SOUND_GROUP_1
* CP_SOUND_GROUP_2
* CP_SOUND_GROUP_3
* CP_SOUND_GROUP_4
* CP_SOUND_GROUP_5
* CP_SOUND_GROUP_6
* CP_SOUND_GROUP_7
* CP_SOUND_GROUP_8
* CP_SOUND_GROUP_9
* CP_SOUND_GROUP_MAX
* CP_SOUND_GROUP_SFX = CP_SOUND_GROUP_0
* CP_SOUND_GROUP_MUSIC = CP_SOUND_GROUP_1

## Related
* [All Sound Functions](Sound)
* [CP_Sound_ResumeGroup](Sound/#CP_Sound_ResumeGroup)
* [CP_Sound_PauseGroup](Sound/#CP_Sound_PauseGroup)

# CP_Vector
A structure that holds two float values. Used for linear algebra, position values, or any purpose requiring two floats.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    // create a position vector
    CP_Vector position;

    // set the position
    position.x = 100.0f;
    position.y = 200.0f;

    // scale the position by 1.5: (150, 300)
    position = CP_Vector_Scale(position, 1.5f);

    // draw a rectangle at the position
    CP_Graphics_DrawRect(position.x, position.y, 50.0f, 50.0f);
}
```
## Related
* [All Vector Functions](Vector)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Matrix
A structure that holds 9 floats, used for linear algebra, transformations, or any other purpose requiring 9 floats.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    // a translation transform: it moves points by (100, 50)
    CP_Matrix transform = CP_Matrix_Translate(CP_Vector_Set(100.0f, 50.0f));

    // a position vector
    CP_Vector position = CP_Vector_Set(100.0f, 100.0f);

    // apply the matrix to the point: (200, 150)
    position = CP_Vector_MatrixMultiply(transform, position);

    // draw a rectangle at the moved position
    CP_Graphics_DrawRect(position.x, position.y, 50.0f, 50.0f);
}
```

## Related
* [All Matrix Functions](Matrix)
* [CP_Vector_MatrixMultiply](Vector/#CP_Vector_MatrixMultiply)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_KEY
An Enum used to check keyboard operations.

## Valid Enums
* KEY_SPACE
* KEY_APOSTROPHE
* KEY_COMMA
* KEY_MINUS
* KEY_PERIOD
* KEY_SLASH
* KEY_0
* KEY_1
* KEY_2
* KEY_3
* KEY_4
* KEY_5
* KEY_6
* KEY_7
* KEY_8
* KEY_9
* KEY_SEMICOLON
* KEY_EQUAL
* KEY_A
* KEY_B
* KEY_C
* KEY_D
* KEY_E
* KEY_F
* KEY_G
* KEY_H
* KEY_I
* KEY_J
* KEY_K
* KEY_L
* KEY_M
* KEY_N
* KEY_O
* KEY_P
* KEY_Q
* KEY_R
* KEY_S
* KEY_T
* KEY_U
* KEY_V
* KEY_W
* KEY_X
* KEY_Y
* KEY_Z
* KEY_LEFT_BRACKET
* KEY_BACKSLASH
* KEY_RIGHT_BRACKET
* KEY_GRAVE_ACCENT
* KEY_WORLD_1
* KEY_WORLD_2
* KEY_ESCAPE
* KEY_ENTER
* KEY_TAB
* KEY_BACKSPACE
* KEY_INSERT
* KEY_DELETE
* KEY_RIGHT
* KEY_LEFT
* KEY_DOWN
* KEY_UP
* KEY_PAGE_UP
* KEY_PAGE_DOWN
* KEY_HOME
* KEY_END
* KEY_CAPS_LOCK
* KEY_SCROLL_LOCK
* KEY_NUM_LOCK
* KEY_PRINT_SCREEN
* KEY_PAUSE
* KEY_F1
* KEY_F2
* KEY_F3
* KEY_F4
* KEY_F5
* KEY_F6
* KEY_F7
* KEY_F8
* KEY_F9
* KEY_F10
* KEY_F11
* KEY_F12
* KEY_F13
* KEY_F14
* KEY_F15
* KEY_F16
* KEY_F17
* KEY_F18
* KEY_F19
* KEY_F20
* KEY_F21
* KEY_F22
* KEY_F23
* KEY_F24
* KEY_F25
* KEY_KP_0
* KEY_KP_1
* KEY_KP_2
* KEY_KP_3
* KEY_KP_4
* KEY_KP_5
* KEY_KP_6
* KEY_KP_7
* KEY_KP_8
* KEY_KP_9
* KEY_KP_DECIMAL
* KEY_KP_DIVIDE
* KEY_KP_MULTIPLY
* KEY_KP_SUBTRACT
* KEY_KP_ADD
* KEY_KP_ENTER
* KEY_KP_EQUAL
* KEY_LEFT_SHIFT
* KEY_LEFT_CONTROL
* KEY_LEFT_ALT
* KEY_LEFT_SUPER
* KEY_RIGHT_SHIFT
* KEY_RIGHT_CONTROL
* KEY_RIGHT_ALT
* KEY_RIGHT_SUPER
* KEY_MENU

## Related
* [All Input Functions](Input)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_Input_KeyReleased](Input/#CP_Input_KeyReleased)

# CP_MOUSE
An Enum to check Mouse operations.

## Valid Enums
* MOUSE_BUTTON_1
* MOUSE_BUTTON_2
* MOUSE_BUTTON_3
* MOUSE_BUTTON_4
* MOUSE_BUTTON_5
* MOUSE_BUTTON_6
* MOUSE_BUTTON_7
* MOUSE_BUTTON_8
* MOUSE_BUTTON_LAST = MOUSE_BUTTON_8
* MOUSE_BUTTON_LEFT = MOUSE_BUTTON_1
* MOUSE_BUTTON_MIDDLE = MOUSE_BUTTON_3
* MOUSE_BUTTON_RIGHT = MOUSE_BUTTON_2

## Related
* [All Input Functions](Input)
* [CP_Input_MouseClicked](Input/#CP_Input_MouseClicked)
* [CP_Input_MouseDown](Input/#CP_Input_MouseDown)


# CP_GAMEPAD
An Enum to check gamepad operations.

## Valid Enums
* GAMEPAD_DPAD_UP
* GAMEPAD_DPAD_DOWN
* GAMEPAD_DPAD_LEFT
* GAMEPAD_DPAD_RIGHT
* GAMEPAD_START
* GAMEPAD_BACK
* GAMEPAD_LEFT_THUMB
* GAMEPAD_RIGHT_THUMB
* GAMEPAD_LEFT_SHOULDER
* GAMEPAD_RIGHT_SHOULDER
* GAMEPAD_A
* GAMEPAD_B
* GAMEPAD_X
* GAMEPAD_Y

## Related
* [All Input Functions](Input)
* [CP_Input_GamepadDown](Input/#CP_Input_GamepadDown)
* [CP_Input_GamepadReleased](Input/#CP_Input_GamepadReleased)

# CP_MAX_GAMEPADS
An int indicating the max number of gamepads, the current max is 4.

# CP_CURSOR_MODE
How the mouse cursor behaves over the window. CP_CURSOR_NORMAL is the default. Added in version 3.1.

## Valid Enums
* CP_CURSOR_NORMAL - Visible and free to leave the window
* CP_CURSOR_HIDDEN - Hidden while over the window
* CP_CURSOR_CAPTURED - Visible and kept inside the window (not on macOS yet)
* CP_CURSOR_DISABLED - Hidden, with unlimited movement for mouse look

## Related
* [CP_System_SetCursorMode](System/#CP_System_SetCursorMode)
* [CP_System_GetCursorMode](System/#CP_System_GetCursorMode)
