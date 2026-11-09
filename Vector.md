This section contains all functions relating to CP_Vector.

# Table Of Contents
* [CP_Vector_Set](#CP_Vector_Set)
* [CP_Vector_Zero](#CP_Vector_Zero)
* [CP_Vector_Negate](#CP_Vector_Negate)
* [CP_Vector_Add](#CP_Vector_Add)
* [CP_Vector_Subtract](#CP_Vector_Subtract)
* [CP_Vector_Scale](#CP_Vector_Scale)
* [CP_Vector_Normalize](#CP_Vector_Normalize)
* [CP_Vector_MatrixMultiply](#CP_Vector_MatrixMultiply)
* [CP_Vector_Length](#CP_Vector_Length)
* [CP_Vector_Distance](#CP_Vector_Distance)
* [CP_Vector_DotProduct](#CP_Vector_DotProduct)
* [CP_Vector_CrossProduct](#CP_Vector_CrossProduct)
* [CP_Vector_Angle](#CP_Vector_Angle)
* [CP_Vector_AngleCW](#CP_Vector_AngleCW)
* [CP_Vector_AngleCCW](#CP_Vector_AngleCCW)
# CP_Vector_Set
Manually create a [CP_Vector](Types/#CP_Vector) by inputting its two values.

## Function
```C
CP_Vector CP_Vector_Set(float x, float y);
```

### Parameters
* x (float) - The x value you want in the vector.
* y (float) - The y value you want in the vector.

### Return
* [CP_Vector](Types/#CP_Vector) - A vector with the given values.

## Example
```C
void game_update(void)
{
    // A position 200 pixels from the left and 150 from the top
    CP_Vector position = CP_Vector_Set(200.0f, 150.0f);

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(position.x, position.y, 50.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Zero](Vector/#CP_Vector_Zero)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Vector_Zero
Creates a [CP_Vector](Types/#CP_Vector) with both values being 0.

## Function
```C
CP_Vector CP_Vector_Zero(void);
```

### Parameters
This function has no parameters.

### Return
* [CP_Vector](Types/#CP_Vector) - A vector with the given values.

## Example
```C
CP_Vector position;
CP_Vector velocity;

void game_init(void)
{
    position = CP_Vector_Set(200.0f, 200.0f);
    velocity = CP_Vector_Zero();  // not moving yet
}

void game_update(void)
{
    // A click sends the ball toward the mouse, and Space stops it
    if (CP_Input_MouseClicked())
    {
        CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());
        velocity = CP_Vector_Subtract(mouse, position);
    }
    if (CP_Input_KeyTriggered(KEY_SPACE))
    {
        velocity = CP_Vector_Zero();
    }

    // Move by the velocity (in pixels per second) times the frame's time
    position = CP_Vector_Add(position, CP_Vector_Scale(velocity, CP_System_GetDt()));

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(position.x, position.y, 40.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Vector_Subtract](Vector/#CP_Vector_Subtract)
* [CP_Vector_Add](Vector/#CP_Vector_Add)
* [CP_Vector_Scale](Vector/#CP_Vector_Scale)
* [CP_System_GetDt](System/#CP_System_GetDt)
* [CP_Input_MouseClicked](Input/#CP_Input_MouseClicked)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Vector_Negate
Returns a vector with the negated values of a given CP_Vector

## Function
```C
CP_Vector CP_Vector_Negate(CP_Vector vec);
```

### Parameters
* vec ([CP_Vector](Types/#CP_Vector)) - The vector to negate the value in.

### Return
* [CP_Vector](Types/#CP_Vector) - A vector with the negated values.

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());

    // The vector from the center to the mouse, and its opposite
    CP_Vector offset = CP_Vector_Subtract(mouse, center);
    CP_Vector mirrored = CP_Vector_Add(center, CP_Vector_Negate(offset));

    // A circle at the mouse, and its mirror image across the center
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(mouse.x, mouse.y, 40.0f);
    CP_Graphics_DrawCircle(mirrored.x, mirrored.y, 40.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Vector_Subtract](Vector/#CP_Vector_Subtract)
* [CP_Vector_Add](Vector/#CP_Vector_Add)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)

# CP_Vector_Add
Adds together the values within two given [CP_Vectors](Types/#CP_Vector).

## Function
```C
CP_Vector CP_Vector_Add(CP_Vector a, CP_Vector b);
```

### Parameters
* a ([CP_Vector](Types/#CP_Vector)) - The first vector to add.
* b ([CP_Vector](Types/#CP_Vector)) - The second vector to add.

### Return
* [CP_Vector](Types/#CP_Vector) - The sum of the two vectors.

## Example
```C
CP_Vector position;
CP_Vector velocity;

void game_init(void)
{
    position = CP_Vector_Set(0.0f, 100.0f);
    velocity = CP_Vector_Set(150.0f, 50.0f);  // pixels per second
}

void game_update(void)
{
    // Each frame, add this frame's share of the velocity to the position
    position = CP_Vector_Add(position, CP_Vector_Scale(velocity, CP_System_GetDt()));

    // Start over when the ball leaves the window
    if (position.x > CP_System_GetWindowWidth() || position.y > CP_System_GetWindowHeight())
    {
        position = CP_Vector_Set(0.0f, 100.0f);
    }

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(position.x, position.y, 40.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Vector_Scale](Vector/#CP_Vector_Scale)
* [CP_Vector_Subtract](Vector/#CP_Vector_Subtract)
* [CP_System_GetDt](System/#CP_System_GetDt)

# CP_Vector_Subtract
Subtracts the values within two given [CP_Vectors](Types/#CP_Vector).

## Function
```C
CP_Vector CP_Vector_Subtract(CP_Vector a, CP_Vector b);
```

### Parameters
* a ([CP_Vector](Types/#CP_Vector)) - The vector that will subtract b.
* b ([CP_Vector](Types/#CP_Vector)) - The vector that will be subtracted from a.

### Return
* [CP_Vector](Types/#CP_Vector) - The difference of the two vectors.

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());

    // mouse - center: the vector that goes from the center to the mouse
    CP_Vector toMouse = CP_Vector_Subtract(mouse, center);

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawLine(center.x, center.y, center.x + toMouse.x, center.y + toMouse.y);

    char text[64] = { 0 };
    snprintf(text, sizeof(text), "From the center to the mouse: (%.0f, %.0f)", toMouse.x, toMouse.y);
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 40.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Add](Vector/#CP_Vector_Add)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Graphics_DrawLine](Graphics/#CP_Graphics_DrawLine)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_Vector_Scale
Returns a new [CP_Vector](Types/#CP_Vector) that has the values of the given [CP_Vector](Types/#CP_Vector) scaled by the given scalar.

## Function
```C
CP_Vector CP_Vector_Scale(CP_Vector vec, float scale);
```

### Parameters
* vec ([CP_Vector](Types/#CP_Vector)) - The vector to scale.
* scale (float) - The value to scale the vector by.

### Return
* [CP_Vector](Types/#CP_Vector) - The scaled vector.

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());
    CP_Vector toMouse = CP_Vector_Subtract(mouse, center);

    // Half as long, and twice as long, pointing the same way
    CP_Vector half = CP_Vector_Add(center, CP_Vector_Scale(toMouse, 0.5f));
    CP_Vector twice = CP_Vector_Add(center, CP_Vector_Scale(toMouse, 2.0f));

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawLine(center.x, center.y, twice.x, twice.y);
    CP_Graphics_DrawCircle(half.x, half.y, 20.0f);
    CP_Graphics_DrawCircle(mouse.x, mouse.y, 20.0f);
    CP_Graphics_DrawCircle(twice.x, twice.y, 20.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Subtract](Vector/#CP_Vector_Subtract)
* [CP_Vector_Add](Vector/#CP_Vector_Add)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Graphics_DrawLine](Graphics/#CP_Graphics_DrawLine)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Vector_Normalize
Returns a new [CP_Vector](Types/#CP_Vector) that is the normalized version of the given [CP_Vector](Types/#CP_Vector).

## Function
```C
CP_Vector CP_Vector_Normalize(CP_Vector vec);
```

### Parameters
* vec ([CP_Vector](Types/#CP_Vector)) - The vector to normalize.

### Return
* [CP_Vector](Types/#CP_Vector) - The normalized vector.

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());

    // Normalizing keeps the direction and makes the length 1, so scaling by
    // 100 gives an arrow 100 pixels long, however far away the mouse is
    CP_Vector direction = CP_Vector_Normalize(CP_Vector_Subtract(mouse, center));
    CP_Vector tip = CP_Vector_Add(center, CP_Vector_Scale(direction, 100.0f));

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawLine(center.x, center.y, tip.x, tip.y);
    CP_Graphics_DrawCircle(tip.x, tip.y, 10.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Subtract](Vector/#CP_Vector_Subtract)
* [CP_Vector_Scale](Vector/#CP_Vector_Scale)
* [CP_Vector_Add](Vector/#CP_Vector_Add)
* [CP_Vector_Length](Vector/#CP_Vector_Length)
* [CP_Graphics_DrawLine](Graphics/#CP_Graphics_DrawLine)

# CP_Vector_MatrixMultiply
Creates a [CP_Vector](Types/#CP_Vector) by multiplying the given [CP_Vector](Types/#CP_Vector) by the given [CP_Matrix](Types/#CP_Matrix).

## Function
```C
CP_Vector CP_Vector_MatrixMultiply(CP_Matrix mat, CP_Vector vec);
```

### Parameters
* mat ([CP_Matrix](Types/#CP_Matrix)) - The matrix to use in the multiplication.
* vec ([CP_Vector](Types/#CP_Vector)) - The vector to use in the multiplication.

### Return
* [CP_Vector](Types/#CP_Vector) - The vector created by matrix * vec.

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);

    // Turn the point (150, 0) around (0, 0), 90 degrees a second
    CP_Matrix turn = CP_Matrix_Rotate(CP_System_GetSeconds() * 90.0f);
    CP_Vector orbit = CP_Vector_MatrixMultiply(turn, CP_Vector_Set(150.0f, 0.0f));

    // A moon going around a planet in the middle of the window
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(center.x, center.y, 80.0f);
    CP_Graphics_DrawCircle(center.x + orbit.x, center.y + orbit.y, 30.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Matrix_Rotate](Matrix/#CP_Matrix_Rotate)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_System_GetSeconds](System/#CP_System_GetSeconds)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Vector_Length
Calculates the length of a given [CP_Vector](Types/#CP_Vector).

## Function
```C
float CP_Vector_Length(CP_Vector vec);
```

### Parameters
* vec ([CP_Vector](Types/#CP_Vector)) - The vector to find the length of.

### Return
* float - the length of the given vector.

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());

    // How far the mouse is from the center (the vector (3, 4) has length 5)
    float length = CP_Vector_Length(CP_Vector_Subtract(mouse, center));

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawLine(center.x, center.y, mouse.x, mouse.y);

    char text[64] = { 0 };
    snprintf(text, sizeof(text), "Length: %.1f", length);
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 40.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Distance](Vector/#CP_Vector_Distance)
* [CP_Vector_Subtract](Vector/#CP_Vector_Subtract)
* [CP_Vector_Normalize](Vector/#CP_Vector_Normalize)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_Vector_Distance
Calculates the distance between two given [CP_Vectors](Types/#CP_Vector).

## Function
```C
float CP_Vector_Distance(CP_Vector a, CP_Vector b);
```

### Parameters
* a ([CP_Vector](Types/#CP_Vector)) - The first point in the calculation.
* b ([CP_Vector](Types/#CP_Vector)) - The second point in the calculation.

### Return
* float - The distance between the two given points.

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());

    // The mouse is touching the circle when it's closer to the center than the
    // circle's radius (half its 200 pixel diameter)
    float distance = CP_Vector_Distance(center, mouse);
    if (distance < 100.0f)
    {
        CP_Settings_Fill(CP_Color_Create(255, 80, 80, 255));
    }
    else
    {
        CP_Settings_Fill(CP_Color_Create(200, 200, 200, 255));
    }

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(center.x, center.y, 200.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Length](Vector/#CP_Vector_Length)
* [CP_Math_Distance](Math/#CP_Math_Distance)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Vector_DotProduct
Calculates the dot product of two given [CP_Vectors](Types/#CP_Vector).

## Function
```C
float CP_Vector_DotProduct(CP_Vector a, CP_Vector b);
```

### Parameters
* a ([CP_Vector](Types/#CP_Vector)) - The first vector in the calculation.
* b ([CP_Vector](Types/#CP_Vector)) - The second vector in the calculation.

### Return
* float - The dot product of the two given [CP_Vectors](Types/#CP_Vector).

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());

    // The player in the middle faces right. The dot product of two directions
    // is above 0 when they point the same general way: the mouse is in front.
    CP_Vector facing = CP_Vector_Set(1.0f, 0.0f);
    CP_Vector toMouse = CP_Vector_Normalize(CP_Vector_Subtract(mouse, center));
    float dot = CP_Vector_DotProduct(facing, toMouse);

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawLine(center.x, center.y, center.x + 100.0f, center.y);
    CP_Settings_Fill(CP_Color_Create(200, 200, 200, 255));
    CP_Graphics_DrawCircle(center.x, center.y, 40.0f);
    char text[64] = { 0 };
    snprintf(text, sizeof(text), "Dot product: %.2f, the mouse is %s", dot, dot > 0.0f ? "in front" : "behind");
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 40.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Normalize](Vector/#CP_Vector_Normalize)
* [CP_Vector_Subtract](Vector/#CP_Vector_Subtract)
* [CP_Vector_Angle](Vector/#CP_Vector_Angle)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_Vector_CrossProduct
Calculates the magnitude of the cross product of two given [CP_Vectors](Types/#CP_Vector).

## Function
```C
float CP_Vector_CrossProduct(CP_Vector a, CP_Vector b);
```

### Parameters
* a ([CP_Vector](Types/#CP_Vector)) - The first vector in the calculation.
* b ([CP_Vector](Types/#CP_Vector)) - The second vector in the calculation.

### Return
* float - The length of the cross product of the two given [CP_Vectors](Types/#CP_Vector).

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());

    // The player in the middle faces right. The cross product is above 0 when
    // the mouse is clockwise from that direction (below it, because y points
    // down), and below 0 when it's counterclockwise.
    CP_Vector facing = CP_Vector_Set(1.0f, 0.0f);
    CP_Vector toMouse = CP_Vector_Subtract(mouse, center);
    float cross = CP_Vector_CrossProduct(facing, toMouse);

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawLine(center.x, center.y, center.x + 100.0f, center.y);
    CP_Settings_Fill(CP_Color_Create(200, 200, 200, 255));
    CP_Graphics_DrawCircle(center.x, center.y, 40.0f);
    char text[64] = { 0 };
    snprintf(text, sizeof(text), "The mouse is %s", cross > 0.0f ? "clockwise" : "counterclockwise");
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 40.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_DotProduct](Vector/#CP_Vector_DotProduct)
* [CP_Vector_AngleCW](Vector/#CP_Vector_AngleCW)
* [CP_Vector_Subtract](Vector/#CP_Vector_Subtract)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_Vector_Angle
Calculates the angle between two given [CP_Vectors](Types/#CP_Vector).  The result is from 0 to 180 degrees, whichever way is shorter; [CP_Vector_AngleCW](#CP_Vector_AngleCW) and [CP_Vector_AngleCCW](#CP_Vector_AngleCCW) measure in one direction.

## Function
```C
float CP_Vector_Angle(CP_Vector a, CP_Vector b);
```

### Parameters
* a ([CP_Vector](Types/#CP_Vector)) - The first vector in the calculation.
* b ([CP_Vector](Types/#CP_Vector)) - The second vector in the calculation.

### Return
* float - The smaller angle between the given [CP_Vectors](Types/#CP_Vector).

## Example
```C
void game_update(void)
{
    CP_Vector center = CP_Vector_Set(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
    CP_Vector mouse = CP_Vector_Set(CP_Input_GetMouseX(), CP_Input_GetMouseY());

    // The angle between facing right and the direction to the mouse
    CP_Vector facing = CP_Vector_Set(1.0f, 0.0f);
    float angle = CP_Vector_Angle(facing, CP_Vector_Subtract(mouse, center));

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawLine(center.x, center.y, center.x + 100.0f, center.y);
    CP_Graphics_DrawLine(center.x, center.y, mouse.x, mouse.y);
    char text[64] = { 0 };
    snprintf(text, sizeof(text), "Angle: %.0f degrees", angle);
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 40.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_AngleCW](Vector/#CP_Vector_AngleCW)
* [CP_Vector_AngleCCW](Vector/#CP_Vector_AngleCCW)
* [CP_Vector_Subtract](Vector/#CP_Vector_Subtract)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_Vector_AngleCW
Calculates the angle between two given [CP_Vectors](Types/#CP_Vector) in a clockwise direction.  The result is always positive values between 0 and 360 degrees.

## Function
```C
float CP_Vector_AngleCW(CP_Vector from, CP_Vector to);
```

### Parameters
* from ([CP_Vector](Types/#CP_Vector)) - The vector we start from.
* to ([CP_Vector](Types/#CP_Vector)) - The vector we calculate the angle to.

### Return
* float - The clockwise angle between the given [CP_Vectors](Types/#CP_Vector). Values will be [0, 360).

## Example
```C
void game_update(void)
{
    CP_Vector vec_from = CP_Vector_Set(1, 0);
    CP_Vector vec_to = CP_Vector_Set(0, 1);
    float angleBetween = CP_Vector_AngleCW(vec_from, vec_to); // returns 90 (remember y axis is positive down)
    // draw a 100x50 rectangle at the mouse, rotated by our calculated angle, angleBetween
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawRectAdvanced(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 100.0f, 50.0f, angleBetween, 0.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)
* [CP_Vector_Angle](#CP_Vector_Angle)
* [CP_Vector_AngleCCW](#CP_Vector_AngleCCW)

# CP_Vector_AngleCCW
Calculates the angle between two given [CP_Vectors](Types/#CP_Vector) in a counterclockwise direction.  The result is always negative values between 0 and -360 degrees.

## Function
```C
float CP_Vector_AngleCCW(CP_Vector from, CP_Vector to);
```

### Parameters
* from ([CP_Vector](Types/#CP_Vector)) - The vector we start from.
* to ([CP_Vector](Types/#CP_Vector)) - The vector we calculate the angle to.

### Return
* float - The counterclockwise angle between the given [CP_Vectors](Types/#CP_Vector). Values will be [0, -360).

## Example
```C
void game_update(void)
{
    CP_Vector vec_from = CP_Vector_Set(1, 0);
    CP_Vector vec_to = CP_Vector_Set(0, 1);
    float angleBetween = CP_Vector_AngleCCW(vec_from, vec_to); // returns -270 (remember y axis is positive down)
    // draw a 100x50 rectangle at the mouse, rotated by our calculated angle, angleBetween
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawRectAdvanced(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 100.0f, 50.0f, angleBetween, 0.0f);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)
* [CP_Vector_Angle](#CP_Vector_Angle)
* [CP_Vector_AngleCW](#CP_Vector_AngleCW)
