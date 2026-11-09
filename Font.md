This section contains all functions relating to CP_Font.

# Table Of Contents
* [CP_Font_GetDefault](#CP_Font_GetDefault)
* [CP_Font_Load](#CP_Font_Load)
* [CP_Font_Free](#CP_Font_Free)
* [CP_Font_Set](#CP_Font_Set)
* [CP_Font_DrawText](#CP_Font_DrawText)
* [CP_Font_DrawTextBox](#CP_Font_DrawTextBox)

# CP_Font_GetDefault
Gets the default [CP_Font](Types/#CP_Font) used by CProcessing.

## Function
```C
CP_Font CP_Font_GetDefault(void);
```

### Parameters
This function has no parameters

### Return
* [CP_Font](Types/#CP_Font) - The default font of CProcessing.

## Example
```C
CP_Font titleFont;

void game_init(void)
{
    // A .ttf or .otf file you added to your Assets folder
    titleFont = CP_Font_Load("Assets/MyFont.ttf");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));

    // The title in the font you loaded
    CP_Font_Set(titleFont);
    CP_Settings_TextSize(48.0f);
    CP_Font_DrawText("My Game", 50.0f, 100.0f);

    // Back to the built-in font for the rest
    CP_Font_Set(CP_Font_GetDefault());
    CP_Settings_TextSize(20.0f);
    CP_Font_DrawText("Press Enter to start", 50.0f, 160.0f);
}

void game_exit(void)
{
    CP_Font_Free(&titleFont);
}
```

## Related
* [CP_Font](Types/#CP_Font)
* [CP_Font_Load](#CP_Font_Load)
* [CP_Font_Set](#CP_Font_Set)
* [CP_Font_DrawText](#CP_Font_DrawText)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Font_Load
Loads a [CP_Font](Types/#CP_Font) from the given filepath. TrueType (`.ttf`) and OpenType (`.otf`) fonts both work, including OpenType fonts with CFF outlines, which versions before 3.0 couldn't load.

A relative path, such as "Assets/title.ttf", is looked for from the current folder, and then next to the program (in 3.1.0 and later). So a game finds its Assets folder whether it's started from Visual Studio, a terminal, or by double-clicking it, which on macOS starts it in the home folder.

## Function
```C
CP_Font CP_Font_Load(const char* filepath);
```

### Parameters
* filepath (const char*) - The filepath to the font that you want to load.

### Return
* [CP_Font](Types/#CP_Font) - The font loaded from the given filepath, will be NULL if no font could be loaded.

## Example
```C
CP_Font myFont;

void game_init(void)
{
    // A .ttf or .otf file you added to your Assets folder
    myFont = CP_Font_Load("Assets/MyFont.ttf");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));

    CP_Font_Set(myFont);
    CP_Font_DrawText("Hi Justin!", 100, 100);
}

void game_exit(void)
{
    CP_Font_Free(&myFont);
}

```

## Related
* [CP_Font](Types/#CP_Font)
* [CP_Font_Set](#CP_Font_Set)
* [CP_Font_Free](#CP_Font_Free)
* [CP_Font_DrawText](#CP_Font_DrawText)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Font_Free
Releases a font previously loaded with [CP_Font_Load](#CP_Font_Load) and sets its handle to NULL. The built-in default font cannot be freed.

## Function
```C
void CP_Font_Free(CP_Font* font);
```

### Parameters
* font ([CP_Font](Types/#CP_Font)*) - A pointer to the font handle to release. Passing NULL or a pointer to a NULL handle has no effect.

### Return
This function does not return anything.

## Example
```C
CP_Font myFont;

void game_init(void)
{
    // A .ttf or .otf file you added to your Assets folder
    myFont = CP_Font_Load("Assets/MyFont.ttf");
}

void game_exit(void)
{
    CP_Font_Free(&myFont);
}
```

## Related
* [CP_Font](Types/#CP_Font)
* [CP_Font_Load](#CP_Font_Load)
* [CP_Font_GetDefault](#CP_Font_GetDefault)

# CP_Font_Set
Sets a given [CP_Font](Types/#CP_Font) as the font to use when drawing text.

## Function
```C
void CP_Font_Set(CP_Font font);
```

### Parameters
* font ([CP_Font](Types/#CP_Font)) - The font that you want to use when drawing text.

### Return
This function does not return anything.

## Example
```C
CP_Font myFont;

void game_init(void)
{
    // A .ttf or .otf file you added to your Assets folder
    myFont = CP_Font_Load("Assets/MyFont.ttf");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));

    CP_Font_Set(myFont);
    CP_Font_DrawText("Hi Justin!", 100, 100);
}

void game_exit(void)
{
    CP_Font_Free(&myFont);
}
```

## Related
* [CP_Font](Types/#CP_Font)
* [CP_Font_Load](#CP_Font_Load)
* [CP_Font_Free](#CP_Font_Free)
* [CP_Font_DrawText](#CP_Font_DrawText)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Font_DrawText
Draws the given text to the screen using the current [CP_Font](Types/#CP_Font).

## Function
```C
void CP_Font_DrawText(const char* text, float x, float y);
```

### Parameters
* text (const char*) - The text you want to display on the screen.
* x (float) - The x position of the text.
* y (float) - The y position of the text.

### Return
This function does not return anything

## Example
```C
#include <stdio.h>
#include <stdlib.h>

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Settings_TextSize(20.0f);

    char buffer[50] = { 0 };
    snprintf(buffer, sizeof(buffer), "Frame count: %u", CP_System_GetFrameCount());
    CP_Font_DrawText(buffer, 30, 30);

    CP_Font_DrawText("Hi Justin!", 100, 200);
}
```

## Related
* [CP_Font](Types/#CP_Font)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Font_DrawTextBox
Draws the given text onto the screen within a text box using the current [CP_Font](Types/#CP_Font).

## Function
```C
void CP_Font_DrawTextBox(const char* text, float x, float y, float rowWidth);
```

### Parameters
* text (const char*) - The text you want to display on the screen.
* x (float) - The x position of the text.
* y (float) - The y position of the text.
* rowWidth (float) - The width of each row.

### Return
This function does not return anything

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));

    // Text longer than the box's width wraps onto the next line
    CP_Font_DrawTextBox("Hi Justin! This sentence is too long for one line.", 100.0f, 100.0f, 150.0f);
}
```

## Related
* [CP_Font](Types/#CP_Font)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
