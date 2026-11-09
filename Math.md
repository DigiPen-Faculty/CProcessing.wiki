This section contains all Math functions.

# Table Of Contents
* [CP_Math_ClampInt](#CP_Math_ClampInt)
* [CP_Math_ClampFloat](#CP_Math_ClampFloat)
* [CP_Math_LerpInt](#CP_Math_LerpInt)
* [CP_Math_LerpFloat](#CP_Math_LerpFloat)
* [CP_Math_Square](#CP_Math_Square)
* [CP_Math_Distance](#CP_Math_Distance)
* [CP_Math_Degrees](#CP_Math_Degrees)
* [CP_Math_Radians](#CP_Math_Radians)
* [CP_Math_ScreenToWorld](#CP_Math_ScreenToWorld)
* [CP_Math_WorldToScreen](#CP_Math_WorldToScreen)


# CP_Math_ClampInt
Clamps an int to a range and returns the clamped value. If the provided int value is less than the provided min value the min value will be returned; if the provided int value is greater than the provided max value the max value will be returned; otherwise the provided int value will be returned.

## Function
```C
int CP_Math_ClampInt(int value, int min, int max);
```

### Parameters
* value (int) - The value to clamp to the input range.
* min (int) - The minimum value in the range.
* max (int) - The maximum value in the range.

### Return
* int - The clamped value within the provided range.

## Example
```C
void game_update(void)
{
    // Get the mouse position/canvas size ratio
    float mx = (float)CP_Input_GetMouseWorldX() / (float)CP_System_GetWindowWidth();
    float my = (float)CP_Input_GetMouseWorldY() / (float)CP_System_GetWindowHeight();

    // Convert to 0-255 values for color
    int r_color = (int)(mx * 255);
    int b_color = (int)(my * 255);

    // Clamp the values
    r_color = CP_Math_ClampInt(r_color, 0, 255);
    b_color = CP_Math_ClampInt(b_color, 0, 255);

    // Set the background as the color
    CP_Graphics_ClearBackground(CP_Color_Create(r_color, 0, b_color, 255));
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Input_GetMouseWorldX](Input/#CP_Input_GetMouseWorldX)
* [CP_Input_GetMouseWorldY](Input/#CP_Input_GetMouseWorldY)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Math_ClampFloat
Clamps a float to a range and returns the clamped value. If the provided float value is less than the provided min value the min value will be returned; if the provided float value is greater than the provided max value the max value will be returned; otherwise the provided float value will be returned.

## Function
```C
float CP_Math_ClampFloat(float value, float min, float max);
```

### Parameters
* value (float) - The value to clamp to the input range.
* min (float) - The minimum value in the range.
* max (float) - The maximum value in the range.

### Return
* float - The clamped value within the provided range.

## Example
```C
static CP_Color Red;
static CP_Color Green;
static CP_Color Blue;
static CP_Color White;

void game_init(void)
{
    // Create colors for the four corners of the screen
    Red = CP_Color_Create(255, 0, 0, 255);
    Green = CP_Color_Create(0, 255, 0, 255);
    Blue = CP_Color_Create(0, 0, 255, 255);
    White = CP_Color_Create(255, 255, 255, 255);
}

void game_update(void)
{
    // Get the mouse position
    float mx = (float)CP_Input_GetMouseWorldX() / (float)CP_System_GetWindowWidth();
    float my = (float)CP_Input_GetMouseWorldY() / (float)CP_System_GetWindowHeight();

    // Clamp the values
    mx = CP_Math_ClampFloat(mx, 0.0, 1.0);
    my = CP_Math_ClampFloat(my, 0.0, 1.0);

    // Lerp along both axis
    CP_Color lerpx = CP_Color_Lerp(Red, Blue, mx);
    CP_Color lerpy = CP_Color_Lerp(Green, White, my);

    // Lerp them together
    CP_Color lerp = CP_Color_Lerp(lerpx, lerpy, 0.5f);

    // Set the background based on the lerp
    CP_Graphics_ClearBackground(lerp);
}
```

## Related
* [CP_Color](Types/#CP_Color)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Color_Lerp](Color/#CP_Color_Lerp)
* [CP_Input_GetMouseWorldX](Input/#CP_Input_GetMouseWorldX)
* [CP_Input_GetMouseWorldY](Input/#CP_Input_GetMouseWorldY)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Math_LerpInt
Linearly interpolates between two input integers with an input lerp factor. The lerp factor should be from 0.0 to 1.0.

## Function
```C
int CP_Math_LerpInt(int a, int b, float lerpFactor);
```

### Parameters
* a (int) - The value the function returns when lerp_factor is 0.0, the starting value.
* b (int) - The value the function returns when lerp_factor is 1.0, the ending value.
* lerpFactor (float) - The ratio used to determine what value to return between a and b.

### Return
* int - The interpolated value between `a` and `b` according to `lerp_factor`.

## Example
```C
void game_update(void)
{
    // Get the mouse position/canvas size ratio
    float mx = (float)CP_Input_GetMouseWorldX() / (float)CP_System_GetWindowWidth();
    float my = (float)CP_Input_GetMouseWorldY() / (float)CP_System_GetWindowHeight();

    // Convert to 0-255 values for color
    int r_color = CP_Math_LerpInt(0, 255, mx);
    int b_color = CP_Math_LerpInt(0, 255, my);

    // Clamp the values
    r_color = CP_Math_ClampInt(r_color, 0, 255);
    b_color = CP_Math_ClampInt(b_color, 0, 255);

    // Set the background as the color
    CP_Graphics_ClearBackground(CP_Color_Create(r_color, 0, b_color, 255));
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Math_ClampInt](Math/#CP_Math_ClampInt)
* [CP_Input_GetMouseWorldX](Input/#CP_Input_GetMouseWorldX)
* [CP_Input_GetMouseWorldY](Input/#CP_Input_GetMouseWorldY)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Math_LerpFloat
Linearly interpolates between two input floats with an input lerp factor. The lerp factor should be from 0.0 to 1.0.

## Function
```C
float CP_Math_LerpFloat(float a, float b, float lerpFactor);
```

### Parameters
* a (float) - The value the function returns when lerp_factor is 0.0, the starting value.
* b (float) - The value the function returns when lerp_factor is 1.0, the ending value.
* lerpFactor (float) - The ratio used to determine what value to return between a and b.

### Return
* float - The interpolated value between `a` and `b` according to `lerp_factor`.

## Example
```C
CP_Image logo = NULL;
float lerpFactor = 0.0f;

void game_init(void)
{
    // The DigiPen logo from the template's Assets folder
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
}

void game_update(void)
{
    // Count from 0 to 1 over one second, then start again
    lerpFactor += CP_System_GetDt();
    if (lerpFactor >= 1.0f)
    {
        lerpFactor -= 1.0f;
    }

    // Lerp from 0 to 360 degrees: one full turn every second
    float rotation = CP_Math_LerpFloat(0.0f, 360.0f, lerpFactor);
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Image_DrawAdvanced(logo, CP_Input_GetMouseX(), CP_Input_GetMouseY(), 257.0f, 62.0f, 255, rotation);
}

void game_exit(void)
{
    CP_Image_Free(&logo);
}
```

## Related
* [CP_System_GetDt](System/#CP_System_GetDt)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_DrawAdvanced](Image/#CP_Image_DrawAdvanced)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)

# CP_Math_Square
Takes in a float and returns its squared value.

## Function
```C
float CP_Math_Square(float value);
```

### Parameters
* value (float) - The number to square.

### Return
* float - The squared value.

## Example
```C
float value = 0.0f;
float timer = 0.0f;

void game_init(void)
{
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Settings_TextSize(30.0f);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    value = CP_Random_RangeFloat(0.0f, 100.0f);
}

void game_update(void)
{
    // A new random number every 1.5 seconds
    timer += CP_System_GetDt();
    if (timer >= 1.5f)
    {
        value = CP_Random_RangeFloat(0.0f, 100.0f);
        timer = 0.0f;
    }

    char text[128] = { 0 };
    snprintf(text, sizeof(text), "The square of %.2f is %.2f", value, CP_Math_Square(value));

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Font_DrawText(text, CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
}
```

## Related
* [CP_Random_RangeFloat](Random/#CP_Random_RangeFloat)
* [CP_System_GetDt](System/#CP_System_GetDt)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Math_Distance
This function returns the distance between two provided points.

## Function
```C
float CP_Math_Distance(float x1, float y1, float x2, float y2);
```

### Parameters
* x1 (float) - The X coordinate of the first point.
* y1 (float) - The Y coordinate of the first point.
* x2 (float) - The X coordinate of the second point.
* y2 (float) - The Y coordinate of the second point.

### Return
* float - The distance between the two provided points.

## Example
```C
void game_update(void)
{
    // A line from a fixed point to the mouse
    float startX = 100.0f;
    float startY = 300.0f;
    float mouseX = CP_Input_GetMouseX();
    float mouseY = CP_Input_GetMouseY();

    float distance = CP_Math_Distance(startX, startY, mouseX, mouseY);

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawLine(startX, startY, mouseX, mouseY);

    // Show how long the line is
    char text[64] = { 0 };
    snprintf(text, sizeof(text), "Distance: %.1f", distance);
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 30.0f);
}
```

## Related
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)
* [CP_Graphics_DrawLine](Graphics/#CP_Graphics_DrawLine)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Math_Degrees
Takes an input number of radians as a float, then returns it converted to degrees as a float.

## Function
```C
float CP_Math_Degrees(float radians);
```

### Parameters
* radians (float) - The angle to convert to degrees from radians.

### Return
* float - The provided angle converted to degrees.

## Example
```C
float radians = 0.0f;
float timer = 2.0f;

void game_init(void)
{
    CP_Settings_TextSize(30.0f);
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
}

void game_update(void)
{
    // A new random angle every 2 seconds, up to pi radians (half a turn)
    timer += CP_System_GetDt();
    if (timer >= 2.0f)
    {
        radians = CP_Random_RangeFloat(0.0f, 3.14159265f);
        timer = 0.0f;
    }

    // Show it in radians and converted to degrees
    char text[128] = { 0 };
    snprintf(text, sizeof(text), "Radians: %.3f\nis equal to\nDegrees: %.3f", radians, CP_Math_Degrees(radians));
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Font_DrawTextBox(text, 100.0f, 150.0f, 300.0f);
}
```

## Related
* [CP_Random_RangeFloat](Random/#CP_Random_RangeFloat)
* [CP_System_GetDt](System/#CP_System_GetDt)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Font_DrawTextBox](Font/#CP_Font_DrawTextBox)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)

# CP_Math_Radians
Takes an input number of degrees as a float, then returns it converted to radians as a float.

## Function
```C
float CP_Math_Radians(float degrees);
```

### Parameters
* degrees (float) - The angle to convert to radians from degrees.

### Return
* float - The provided angle converted to radians.

## Example
```C
float degrees = 0.0f;
float timer = 2.0f;

void game_init(void)
{
    CP_Settings_TextSize(30.0f);
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
}

void game_update(void)
{
    // A new random angle every 2 seconds
    timer += CP_System_GetDt();
    if (timer >= 2.0f)
    {
        degrees = CP_Random_RangeFloat(0.0f, 360.0f);
        timer = 0.0f;
    }

    // Show it in degrees and converted to radians
    char text[128] = { 0 };
    snprintf(text, sizeof(text), "Degrees: %.3f\nis equal to\nRadians: %.3f", degrees, CP_Math_Radians(degrees));
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Font_DrawTextBox(text, 100.0f, 150.0f, 300.0f);
}
```

## Related
* [CP_Random_RangeFloat](Random/#CP_Random_RangeFloat)
* [CP_System_GetDt](System/#CP_System_GetDt)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Font_DrawTextBox](Font/#CP_Font_DrawTextBox)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)

# CP_Math_ScreenToWorld
Takes a given set of coordinates in screen space and transforms it to world coordinates. This means that the provided position will be translated by any transformation functions called ([CP_Settings_Translate](Settings/#CP_Settings_Translate), [CP_Settings_Scale](Settings/#CP_Settings_Scale), [CP_Settings_Rotate](Settings/#CP_Settings_Rotate)).

## Function
```C
void CP_Math_ScreenToWorld(float xIn, float yIn, float* xOut, float* yOut);
```

### Parameters
* xIn (float) - The x coordinate to convert.
* yIn (float) - The y coordinate to convert.
* xOut (float*) - The variable to store the converted x coordinate.
* yOut (float*) - The variable to store the converted y coordinate.

### Return
This function does not return anything.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Move the world's (0, 0) to the middle of the window, and zoom in 2x
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Settings_Scale(2.0f, 2.0f);

    // The mouse position is in screen coordinates: find where it is in the world
    float worldX = 0.0f;
    float worldY = 0.0f;
    CP_Math_ScreenToWorld(CP_Input_GetMouseX(), CP_Input_GetMouseY(), &worldX, &worldY);

    // A circle at the world's (0, 0), and one under the mouse
    CP_Graphics_DrawCircle(0.0f, 0.0f, 20.0f);
    CP_Graphics_DrawCircle(worldX, worldY, 10.0f);
}
```

## Related
* [CP_Math_WorldToScreen](Math/#CP_Math_WorldToScreen)
* [CP_Input_GetMouseWorldX](Input/#CP_Input_GetMouseWorldX)
* [CP_Settings_Translate](Settings/#CP_Settings_Translate)
* [CP_Settings_Scale](Settings/#CP_Settings_Scale)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)


# CP_Math_WorldToScreen
Takes given set of coordinates in world space and transforms it to screen coordinates. This means that the provided position will be translated by any transformation functions called ([CP_Settings_Translate](Settings/#CP_Settings_Translate), [CP_Settings_Scale](Settings/#CP_Settings_Scale), [CP_Settings_Rotate](Settings/#CP_Settings_Rotate)).

## Function
```C
void CP_Math_WorldToScreen(float xIn, float yIn, float* xOut, float* yOut);
```

### Parameters
* xIn (float) - The x coordinate to convert.
* yIn (float) - The y coordinate to convert.
* xOut (float*) - The variable to store the converted x coordinate.
* yOut (float*) - The variable to store the converted y coordinate.

### Return
This function does not return anything.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));
    CP_Settings_Fill(CP_Color_Create(255, 255, 255, 255));

    // Turn the world around the middle of the window, 45 degrees a second
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Settings_Rotate(CP_System_GetSeconds() * 45.0f);

    // A circle 150 pixels right of the world's (0, 0)
    CP_Graphics_DrawCircle(150.0f, 0.0f, 30.0f);

    // Where on the screen did it end up?
    float screenX = 0.0f;
    float screenY = 0.0f;
    CP_Math_WorldToScreen(150.0f, 0.0f, &screenX, &screenY);

    // Label it there, in screen coordinates, so the text doesn't turn
    CP_Settings_ResetMatrix();
    char text[64] = { 0 };
    snprintf(text, sizeof(text), "(%.0f, %.0f)", screenX, screenY);
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, screenX + 20.0f, screenY);
}
```

## Related
* [CP_Math_ScreenToWorld](Math/#CP_Math_ScreenToWorld)
* [CP_Settings_Translate](Settings/#CP_Settings_Translate)
* [CP_Settings_Rotate](Settings/#CP_Settings_Rotate)
* [CP_Settings_ResetMatrix](Settings/#CP_Settings_ResetMatrix)
* [CP_System_GetSeconds](System/#CP_System_GetSeconds)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
