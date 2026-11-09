This section contains all Random functions.

# Table Of Contents
* [CP_Random_GetBool](#CP_Random_GetBool)
* [CP_Random_GetInt](#CP_Random_GetInt)
* [CP_Random_RangeInt](#CP_Random_RangeInt)
* [CP_Random_GetFloat](#CP_Random_GetFloat)
* [CP_Random_RangeFloat](#CP_Random_RangeFloat)
* [CP_Random_Seed](#CP_Random_Seed)
* [CP_Random_Gaussian](#CP_Random_Gaussian)
* [CP_Random_Noise](#CP_Random_Noise)
* [CP_Random_NoiseSeed](#CP_Random_NoiseSeed)

# CP_Random_GetBool
Returns a random TRUE or FALSE [CP_BOOL](Types/#CP_BOOL).

## Function
```C
CP_BOOL CP_Random_GetBool(void);
```

### Parameters
This function has no parameters

### Return
* [CP_BOOL](Types/#CP_BOOL) - Will be randomly TRUE or FALSE.

## Example
```C
CP_BOOL heads = TRUE;

void game_update(void)
{
    // Click to flip a coin
    if (CP_Input_MouseClicked())
    {
        heads = CP_Random_GetBool();
    }

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Settings_TextSize(40.0f);
    CP_Font_DrawText(heads ? "Heads" : "Tails", 100.0f, 100.0f);
}
```

## Related
* [CP_BOOL](Types/#CP_BOOL)
* [CP_Input_MouseClicked](Input/#CP_Input_MouseClicked)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Random_GetInt
Returns a random unsigned integer. The returned value will be between 0 and the maximum unsigned int value.

## Function
```C
unsigned int CP_Random_GetInt(void);
```

### Parameters
This function has no parameters

### Return
* unsigned int - The random value.

## Example
```C
unsigned int number = 0;

void game_update(void)
{
    // Click for a new random number, anywhere from 0 to about 4 billion
    if (CP_Input_MouseClicked())
    {
        number = CP_Random_GetInt();
    }

    char text[32] = { 0 };
    snprintf(text, sizeof(text), "%u", number);

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Settings_TextSize(40.0f);
    CP_Font_DrawText(text, 100.0f, 100.0f);
}
```

## Related
* [CP_Random_RangeInt](Random/#CP_Random_RangeInt)
* [CP_Input_MouseClicked](Input/#CP_Input_MouseClicked)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Random_RangeInt
Returns a random integer equal to or between the two given values.

## Function
```C
unsigned int CP_Random_RangeInt(unsigned int lowerBound, unsigned int upperBound);
```

### Parameters
* lowerBound (unsigned int) - The minimum value of the random number.
* upperBound (unsigned int) - The maximum value of the random number.

### Return
* unsigned int - A randomly valued unsigned int equal to or between the given bounds.

## Example
```C
unsigned int die = 1;

void game_update(void)
{
    // Click to roll a die: 1, 2, 3, 4, 5 or 6
    if (CP_Input_MouseClicked())
    {
        die = CP_Random_RangeInt(1, 6);
    }

    char text[32] = { 0 };
    snprintf(text, sizeof(text), "You rolled %u", die);

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Settings_TextSize(40.0f);
    CP_Font_DrawText(text, 100.0f, 100.0f);
}
```

## Related
* [CP_Random_GetInt](Random/#CP_Random_GetInt)
* [CP_Input_MouseClicked](Input/#CP_Input_MouseClicked)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Random_GetFloat
Returns a random float value from 0.0 to 1.0.

## Function
```C
float CP_Random_GetFloat(void);
```

### Parameters
This function has no parameters

### Return
* float - A randomly valued float between 0.0 and 1.0.

## Example
```C
void game_init(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 30, 255));
    CP_Settings_Fill(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_NoStroke();
}

void game_update(void)
{
    // GetFloat is below 0.1 about one time in ten: a 10% chance of a new star
    // each frame. The background isn't cleared, so the stars stay.
    if (CP_Random_GetFloat() < 0.1f)
    {
        float x = CP_Random_GetFloat() * CP_System_GetWindowWidth();
        float y = CP_Random_GetFloat() * CP_System_GetWindowHeight();
        CP_Graphics_DrawCircle(x, y, 4.0f);
    }
}
```

## Related
* [CP_Random_RangeFloat](Random/#CP_Random_RangeFloat)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)
* [CP_Settings_NoStroke](Settings/#CP_Settings_NoStroke)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_RangeFloat
Returns a random float equal to or between the two given values.

## Function
```C
float CP_Random_RangeFloat(float lowerBound, float upperBound);
```

### Parameters
* lowerBound (float) - The minimum value of the random number.
* upperBound (float) - The maximum value of the random number

### Return
* float - A randomly valued float equal to or between the given bounds.

## Example
```C
void game_init(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_NoStroke();
}

void game_update(void)
{
    // Confetti: a circle somewhere in the window each frame, 5 to 30 pixels
    // across, in a random color. The background isn't cleared, so they pile up.
    float x = CP_Random_RangeFloat(0.0f, (float)CP_System_GetWindowWidth());
    float y = CP_Random_RangeFloat(0.0f, (float)CP_System_GetWindowHeight());
    float size = CP_Random_RangeFloat(5.0f, 30.0f);

    CP_Settings_Fill(CP_Color_Create(CP_Random_RangeInt(0, 255), CP_Random_RangeInt(0, 255), CP_Random_RangeInt(0, 255), 255));
    CP_Graphics_DrawCircle(x, y, size);
}
```

## Related
* [CP_Random_RangeInt](Random/#CP_Random_RangeInt)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Settings_NoStroke](Settings/#CP_Settings_NoStroke)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Random_Seed
Set the seed used for generating random numbers.

## Function
```C
void CP_Random_Seed(int seed);
```

### Parameters
* seed (int) - The seed that you want to give to the random number generator.

### Return
This function does not return anything

Seed once, for example in your init function. Seeding every frame with the same number gives the same "random" numbers every frame.

## Example
```C
void game_init(void)
{
    // With the same seed, the circles land in the same places every time the
    // program runs. Change the seed for a different pattern.
    CP_Random_Seed(5);

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    for (int i = 0; i < 20; ++i)
    {
        float x = CP_Random_RangeFloat(0.0f, (float)CP_System_GetWindowWidth());
        float y = CP_Random_RangeFloat(0.0f, (float)CP_System_GetWindowHeight());
        CP_Graphics_DrawCircle(x, y, 30.0f);
    }
}
```

## Related
* [CP_Random_RangeFloat](Random/#CP_Random_RangeFloat)
* [CP_Random_NoiseSeed](Random/#CP_Random_NoiseSeed)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_Gaussian
Returns a normally distributed random value where the median is 0 and the standard deviation is 1.

## Function
```C
float CP_Random_Gaussian(void);
```

### Parameters
This function does not have any parameters

### Return
* float - The randomly distributed value.

## Example
```C
void game_init(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 80));
    CP_Settings_NoStroke();
}

void game_update(void)
{
    // Most values are near 0, few are far from it: the dots crowd around the
    // middle of the window and thin out toward the edges
    float x = CP_System_GetWindowWidth() / 2.0f + CP_Random_Gaussian() * 100.0f;
    float y = CP_System_GetWindowHeight() / 2.0f + CP_Random_Gaussian() * 100.0f;
    CP_Graphics_DrawCircle(x, y, 6.0f);
}
```

## Related
* [CP_Random_RangeFloat](Random/#CP_Random_RangeFloat)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Settings_NoStroke](Settings/#CP_Settings_NoStroke)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_Noise
Returns a smooth random value from 0.0 to 1.0 based on a three dimensional coordinate.

## Function
```C
float CP_Random_Noise(float x, float y, float z);
```

### Parameters
* x (float) - The x coordinate of the value.
* y (float) - The y coordinate of the value.
* z (float) - The z coordinate of the value.

### Return
* float - The smoothly distributed value.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(150, 200, 255, 255));
    CP_Settings_Stroke(CP_Color_Create(60, 140, 60, 255));

    // Noise changes smoothly from one x to the next, so the lines make hills.
    // Small steps through the noise (x * 0.005) make wide, gentle hills.
    float bottom = (float)CP_System_GetWindowHeight();
    for (float x = 0.0f; x < CP_System_GetWindowWidth(); x += 4.0f)
    {
        float height = CP_Random_Noise(x * 0.005f, 0.0f, 0.0f) * 300.0f;
        CP_Graphics_DrawLine(x, bottom, x, bottom - height);
    }
}
```

## Related
* [CP_Random_NoiseSeed](Random/#CP_Random_NoiseSeed)
* [CP_Graphics_DrawLine](Graphics/#CP_Graphics_DrawLine)
* [CP_Settings_Stroke](Settings/#CP_Settings_Stroke)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_NoiseSeed
Sets a seed value for the values returned by [CP_Random_Noise](#CP_Random_Noise).

## Function
```C
void CP_Random_NoiseSeed(int seed);
```

### Parameters
* seed (int) - The seed to use when distributing noise values.

### Return
This function does not return anything.

## Example
```C
void game_update(void)
{
    // Space picks a new seed: different hills
    if (CP_Input_KeyTriggered(KEY_SPACE))
    {
        CP_Random_NoiseSeed((int)CP_Random_RangeInt(0, 10000));
    }

    CP_Graphics_ClearBackground(CP_Color_Create(150, 200, 255, 255));
    CP_Settings_Stroke(CP_Color_Create(60, 140, 60, 255));

    // Noise changes smoothly from one x to the next, so the lines make hills.
    // Small steps through the noise (x * 0.005) make wide, gentle hills.
    float bottom = (float)CP_System_GetWindowHeight();
    for (float x = 0.0f; x < CP_System_GetWindowWidth(); x += 4.0f)
    {
        float height = CP_Random_Noise(x * 0.005f, 0.0f, 0.0f) * 300.0f;
        CP_Graphics_DrawLine(x, bottom, x, bottom - height);
    }
}
```

## Related
* [CP_Random_Noise](Random/#CP_Random_Noise)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_Random_RangeInt](Random/#CP_Random_RangeInt)
* [CP_Graphics_DrawLine](Graphics/#CP_Graphics_DrawLine)
* [CP_Settings_Stroke](Settings/#CP_Settings_Stroke)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
