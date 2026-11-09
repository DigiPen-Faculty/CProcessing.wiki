This page explains how CProcessing describes colors: mixing red, green and blue light, transparency, and HSL, which makes rainbows and color changes easy. The [Color](Color) page lists every color function.

# Red, green and blue
A screen makes every color by mixing red, green and blue light. A [CP_Color](Types/#CP_Color) holds how much of each, from 0 (none) to 255 (full), plus alpha, how opaque it is:

```C
void game_update(void)
{
    CP_Color orange = CP_Color_Create(255, 160, 0, 255);  // red, green, blue, alpha
    CP_Graphics_ClearBackground(orange);
}
```

| Red | Green | Blue | Color |
|---|---|---|---|
| 255 | 0 | 0 | red |
| 0 | 255 | 0 | green |
| 0 | 0 | 255 | blue |
| 255 | 255 | 0 | yellow (red and green light) |
| 0 | 255 | 255 | cyan |
| 255 | 0 | 255 | magenta |
| 255 | 255 | 255 | white (all of them) |
| 0 | 0 | 0 | black (none) |
| 128 | 128 | 128 | grey (some of each, equally) |

Mixing light isn't like mixing paint: red and green light make yellow, and all three make white. This program shows it with three spotlights. The `CP_BLEND_ADD` [blend mode](Settings/#CP_Settings_BlendMode) adds each circle's light to what's already there:

```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
    CP_Settings_NoStroke();

    // Add each circle's light to what's under it, like spotlights
    CP_Settings_BlendMode(CP_BLEND_ADD);
    CP_Settings_Fill(CP_Color_Create(255, 0, 0, 255));
    CP_Graphics_DrawCircle(160.0f, 160.0f, 200.0f);
    CP_Settings_Fill(CP_Color_Create(0, 255, 0, 255));
    CP_Graphics_DrawCircle(240.0f, 160.0f, 200.0f);
    CP_Settings_Fill(CP_Color_Create(0, 0, 255, 255));
    CP_Graphics_DrawCircle(200.0f, 230.0f, 200.0f);

    // Back to the normal blend mode
    CP_Settings_BlendMode(CP_BLEND_ALPHA);
}
```

Colors can also be written in hexadecimal, as on web pages, with [CP_Color_CreateHex](Color/#CP_Color_CreateHex): `CP_Color_CreateHex(0xFFA000FF)` is the same orange, two hex digits each for red, green, blue and alpha.

# Alpha: see-through colors
Alpha is how opaque a color is: 255 is solid, 0 is invisible, and in between lets what's behind show through. Later shapes are drawn over earlier ones, so the order matters:

```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_NoStroke();

    // Three half-transparent squares, each drawn over the last
    CP_Settings_Fill(CP_Color_Create(255, 0, 0, 128));
    CP_Graphics_DrawRect(150.0f, 150.0f, 150.0f, 150.0f);
    CP_Settings_Fill(CP_Color_Create(0, 160, 0, 128));
    CP_Graphics_DrawRect(220.0f, 180.0f, 150.0f, 150.0f);
    CP_Settings_Fill(CP_Color_Create(0, 0, 255, 128));
    CP_Graphics_DrawRect(180.0f, 250.0f, 150.0f, 150.0f);
}
```

# HSL: hue, saturation and lightness
Red, green and blue are how a screen works, but not how people think about color. To make a color "more purple" or "darker", HSL is easier. A [CP_ColorHSL](Types/#CP_ColorHSL) has:

* **Hue**, from 0 to 360: where the color is on the color wheel. 0 is red, 60 yellow, 120 green, 180 cyan, 240 blue, 300 magenta, and 360 is red again.
* **Saturation**, from 0 to 100: 0 is grey, 100 is the most vivid.
* **Lightness**, from 0 to 100: 0 is black, 50 is the pure color, 100 is white.
* Alpha, from 0 to 255, as above.

Drawing functions take a [CP_Color](Types/#CP_Color), so convert with [CP_Color_FromColorHSL](Color/#CP_Color_FromColorHSL). This program draws a color wheel by stepping the hue around the circle:

```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(40, 40, 40, 255));
    CP_Settings_NoStroke();

    // 12 colors, 30 degrees of hue apart, in a ring
    for (int i = 0; i < 12; ++i)
    {
        CP_ColorHSL hsl = CP_ColorHSL_Create(i * 30, 100, 50, 255);
        CP_Settings_Fill(CP_Color_FromColorHSL(hsl));

        float angle = CP_Math_Radians(i * 30.0f);
        CP_Graphics_DrawCircle(200.0f + cosf(angle) * 130.0f, 200.0f + sinf(angle) * 130.0f, 55.0f);
    }
}
```

Hue wraps around, so a hue of 370 is the same as 10: adding to the hue each frame cycles through the rainbow forever. [CP_ColorHSL_FromColor](Color/#CP_ColorHSL_FromColor) goes the other way, to change the hue of a color you already have.

# Blending two colors
[CP_Color_Lerp](Color/#CP_Color_Lerp) mixes two colors: 0 gives the first, 1 the second, 0.5 halfway between. Stepping it across the window makes a gradient:

```C
void game_update(void)
{
    CP_Color sky = CP_Color_Create(30, 60, 160, 255);
    CP_Color sunset = CP_Color_Create(255, 150, 60, 255);

    // 40 bands from top to bottom, each a little closer to the sunset color
    CP_Settings_NoStroke();
    CP_Settings_RectMode(CP_POSITION_CORNER);
    float width = (float)CP_System_GetWindowWidth();
    float bandHeight = CP_System_GetWindowHeight() / 40.0f;
    for (int i = 0; i < 40; ++i)
    {
        CP_Settings_Fill(CP_Color_Lerp(sky, sunset, i / 39.0f));
        CP_Graphics_DrawRect(0.0f, i * bandHeight, width, bandHeight + 1.0f);
    }
}
```

Note `i / 39.0f`, not `i / 39`: dividing two integers in C throws away the fraction, so `i / 39` would be 0 for every band but the last.

# Next
* The [Color](Color) page, for every color function
* [Moving with delta time](Moving-with-delta-time)
