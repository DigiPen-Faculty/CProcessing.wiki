This section contains all functions relating to CP_Image.

# Table Of Contents
* [CP_Image_Load](#CP_Image_Load)
* [CP_Image_Free](#CP_Image_Free)
* [CP_Image_GetWidth](#CP_Image_GetWidth)
* [CP_Image_GetHeight](#CP_Image_GetHeight)
* [CP_Image_Draw](#CP_Image_Draw)
* [CP_Image_DrawAdvanced](#CP_Image_DrawAdvanced)
* [CP_Image_DrawSubImage](#CP_Image_DrawSubImage)
* [CP_Image_DrawSubImageAdvanced](#CP_Image_DrawSubImageAdvanced)
* [CP_Image_CreateFromData](#CP_Image_CreateFromData)
* [CP_Image_Screenshot](#CP_Image_Screenshot)
* [CP_Image_GetPixelData](#CP_Image_GetPixelData)
* [CP_Image_UpdatePixelData](#CP_Image_UpdatePixelData)

# CP_Image_Load
Load a [CP_Image](Types/#CP_Image) by inputting the file path of the image file as a string (const char*). When finished, the image should be released using [CP_Image_Free](#CP_Image_Free).

PNG, JPEG, BMP and TGA files work, and GIFs load their first frame only. PNGs can have 8 or 16 bits per channel; versions before 3.0 couldn't load 16-bit PNGs.

A relative path, such as "Assets/player.png", is looked for from the current folder, and then next to the program (in 3.1.0 and later). So a game finds its Assets folder whether it's started from Visual Studio, a terminal, or by double-clicking it, which on macOS starts it in the home folder.

## Function
```C
CP_Image CP_Image_Load(const char* filepath);
```

### Parameters
* filepath (const char*) - The path to the image file that you want to load.

### Return
* [CP_Image](Types/#CP_Image) - The new image created from the specified file. Will be NULL if the image could not be created.

## Example
```C
CP_Image logo = NULL;

void game_init(void)
{
    // The DigiPen logo from the template's Assets folder (1026 x 249 pixels)
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    float centerX = CP_System_GetWindowWidth() / 2.0f;
    float centerY = CP_System_GetWindowHeight() / 2.0f;

    // In the middle of the window, at a quarter of the logo's size
    CP_Image_Draw(logo, centerX, centerY, 257.0f, 62.0f, 255);
}

void game_exit(void)
{
    CP_Image_Free(&logo);
}
```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Image_Draw](Image/#CP_Image_Draw)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Image_Free
Free a [CP_Image](Types/#CP_Image) by giving the image that you want to free.

## Function
```C
void CP_Image_Free(CP_Image* img);
```

### Parameters
* img ([CP_Image](Types/#CP_Image)) - The image that you want to free.

### Return
This function does not return anything.

## Example
```C
CP_Image logo = NULL;

void game_init(void)
{
    // The DigiPen logo from the template's Assets folder (1026 x 249 pixels)
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    float centerX = CP_System_GetWindowWidth() / 2.0f;
    float centerY = CP_System_GetWindowHeight() / 2.0f;

    // In the middle of the window, at a quarter of the logo's size
    CP_Image_Draw(logo, centerX, centerY, 257.0f, 62.0f, 255);
}

void game_exit(void)
{
    CP_Image_Free(&logo);
}
```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Image_Draw](Image/#CP_Image_Draw)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Image_GetWidth
Get the width in pixels of a given [CP_Image](Types/#CP_Image).

## Function
```C
int CP_Image_GetWidth(CP_Image img);
```

### Parameters
* img ([CP_Image](Types/#CP_Image)) - The image that you want to know the width of.

### Return
* int - The width of the image in pixels.

## Example
```C
CP_Image logo = NULL;

void game_init(void)
{
    // The DigiPen logo from the template's Assets folder (1026 x 249 pixels)
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    // A quarter of the image's own size, so it keeps its shape
    float width = CP_Image_GetWidth(logo) / 4.0f;
    float height = CP_Image_GetHeight(logo) / 4.0f;

    CP_Image_Draw(logo, CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f, width, height, 255);
}

void game_exit(void)
{
    CP_Image_Free(&logo);
}
```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Image_GetHeight](Image/#CP_Image_GetHeight)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_Draw](Image/#CP_Image_Draw)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Image_GetHeight
Get the height in pixels of a given [CP_Image](Types/#CP_Image).

## Function
```C
int CP_Image_GetHeight(CP_Image img);
```

### Parameters
* img ([CP_Image](Types/#CP_Image)) - The image that you want to know the height of.

### Return
* int - The height of the image in pixels.

## Example
```C
CP_Image logo = NULL;

void game_init(void)
{
    // The DigiPen logo from the template's Assets folder (1026 x 249 pixels)
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    // A quarter of the image's own size, so it keeps its shape
    float width = CP_Image_GetWidth(logo) / 4.0f;
    float height = CP_Image_GetHeight(logo) / 4.0f;

    CP_Image_Draw(logo, CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f, width, height, 255);
}

void game_exit(void)
{
    CP_Image_Free(&logo);
}
```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Image_GetWidth](Image/#CP_Image_GetWidth)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_Draw](Image/#CP_Image_Draw)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Image_Draw
Draws a given [CP_Image](Types/#CP_Image) to the screen using the given size and coordinates.

## Function
```C
void CP_Image_Draw(CP_Image img, float x, float y, float w, float h, int alpha);
```

### Parameters
* img ([CP_Image](Types/#CP_Image)) - The image that you want to draw to the screen.
* x (float) - The x coordinate of the image in screen coordinates.
* y (float) - The y coordinate of the image in screen coordinates.
* w (float) - The width to draw the image in pixels.
* h (float) - The height to draw the image in pixels.
* alpha (int) - The alpha value to draw the image with (0-255).

### Return
This function does not return anything.

## Example
```C
CP_Image logo = NULL;

void game_init(void)
{
    // The DigiPen logo from the template's Assets folder (1026 x 249 pixels)
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    float centerX = CP_System_GetWindowWidth() / 2.0f;
    float centerY = CP_System_GetWindowHeight() / 2.0f;

    // In the middle of the window, at a quarter of the logo's size
    CP_Image_Draw(logo, centerX, centerY, 257.0f, 62.0f, 255);
}

void game_exit(void)
{
    CP_Image_Free(&logo);
}

```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Image_DrawAdvanced
Draws a given [CP_Image](Types/#CP_Image) to the screen using the given position, size, alpha, and rotation.

## Function
```C
void CP_Image_DrawAdvanced(CP_Image img, float x, float y, float w, float h, int alpha, float degrees);
```

### Parameters
* img ([CP_Image](Types/#CP_Image)) - The image that you want to draw to the screen.
* x (float) - The x coordinate of the image in screen coordinates.
* y (float) - The y coordinate of the image in screen coordinates.
* w (float) - The width to draw the image in pixels.
* h (float) - The height to draw the image in pixels.
* alpha (int) - The alpha value to draw the image with (0-255).
* degrees (float) - The degrees to rotate the image.

### Return
This function does not return anything.

## Example
```C
CP_Image logo = NULL;

void game_init(void)
{
    // The DigiPen logo from the template's Assets folder (1026 x 249 pixels)
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    float centerX = CP_System_GetWindowWidth() / 2.0f;
    float centerY = CP_System_GetWindowHeight() / 2.0f;

    // In the middle of the window, at a quarter of its size, turned 15 degrees clockwise
    CP_Image_DrawAdvanced(logo, centerX, centerY, 257.0f, 62.0f, 255, 15.0f);
}

void game_exit(void)
{
    CP_Image_Free(&logo);
}
```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Image_DrawSubImage
Draws a given [CP_Image](Types/#CP_Image) to the screen using the given position, size, texture coordinates, and alpha.

## Function
```C
void CP_Image_DrawSubImage(CP_Image img, float x, float y, float w, float h, float u0, float v0, float u1, float v1, int alpha);
```

### Parameters
* img ([CP_Image](Types/#CP_Image)) - The image that you want to draw to the screen.
* x (float) - The x coordinate of the image in screen coordinates.
* y (float) - The y coordinate of the image in screen coordinates.
* w (float) - The width to draw the image in pixels.
* h (float) - The height to draw the image in pixels.
* u0 (float) - The left edge of the part of the image to draw, in image pixels (far left = 0).
* v0 (float) - The top edge of the part of the image to draw, in image pixels (top = 0).
* u1 (float) - The right edge of the part of the image to draw, in image pixels (far right = image width).
* v1 (float) - The bottom edge of the part of the image to draw, in image pixels (bottom = image height).
* alpha (int) - The alpha value to draw the image with (0-255).

### Return
This function does not return anything.

## Example
```C
CP_Image logo = NULL;

void game_init(void)
{
    // The DigiPen logo from the template's Assets folder (1026 x 249 pixels)
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    float centerX = CP_System_GetWindowWidth() / 2.0f;
    float centerY = CP_System_GetWindowHeight() / 2.0f;

    float imageWidth = (float)CP_Image_GetWidth(logo);
    float imageHeight = (float)CP_Image_GetHeight(logo);

    // The left half of the logo (from x = 0 to half its width, top to bottom),
    // drawn at half size in the middle of the window
    CP_Image_DrawSubImage(logo, centerX, centerY, imageWidth / 4.0f, imageHeight / 2.0f,
                          0.0f, 0.0f, imageWidth / 2.0f, imageHeight, 255);
}

void game_exit(void)
{
    CP_Image_Free(&logo);
}
```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Image_GetWidth](Image/#CP_Image_GetWidth)
* [CP_Image_GetHeight](Image/#CP_Image_GetHeight)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Image_DrawSubImageAdvanced
Draws part of a given [CP_Image](Types/#CP_Image) to the screen, like [CP_Image_DrawSubImage](#CP_Image_DrawSubImage), and rotates it.

## Function
```C
void CP_Image_DrawSubImageAdvanced(CP_Image img, float x, float y, float w, float h, float u0, float v0, float u1, float v1, int alpha, float degrees);
```

### Parameters
* img ([CP_Image](Types/#CP_Image)) - The image that you want to draw to the screen.
* x (float) - The x coordinate of the image in screen coordinates.
* y (float) - The y coordinate of the image in screen coordinates.
* w (float) - The width to draw the image in pixels.
* h (float) - The height to draw the image in pixels.
* u0 (float) - The left edge of the part of the image to draw, in image pixels (far left = 0).
* v0 (float) - The top edge of the part of the image to draw, in image pixels (top = 0).
* u1 (float) - The right edge of the part of the image to draw, in image pixels (far right = image width).
* v1 (float) - The bottom edge of the part of the image to draw, in image pixels (bottom = image height).
* alpha (int) - The alpha value to draw the image with (0-255).
* degrees (float) - The degrees to rotate the image.

### Return
This function does not return anything.

## Example
```C
CP_Image spriteSheet = NULL;
float angle = 0.0f;

void game_init(void)
{
    // A sprite sheet you added to your Assets folder, with 64x64 frames
    spriteSheet = CP_Image_Load("Assets/sprites.png");
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    // Draw the sprite in the top-left 64x64 corner of the sheet, spinning
    angle += 90.0f * CP_System_GetDt();
    CP_Image_DrawSubImageAdvanced(spriteSheet, CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f,
                                  128, 128, 0, 0, 64, 64, 255, angle);
}

void game_exit(void)
{
    CP_Image_Free(&spriteSheet);
}
```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Image_DrawSubImage](Image/#CP_Image_DrawSubImage)
* [CP_Image_DrawAdvanced](Image/#CP_Image_DrawAdvanced)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_System_GetDt](System/#CP_System_GetDt)

# CP_Image_CreateFromData
Creates a [CP_Image](Types/#CP_Image) from the given data.

## Function
```C
CP_Image CP_Image_CreateFromData(int w, int h, unsigned char* pixelDataInput);
```

### Parameters
* w (int) - The width you want the created image to be (must correspond to the size of the data given).
* h (int) - The height you want the created image to be (must correspond to the size of the data given).
* pixelDataInput (unsigned char*) - The data to use to create the new image.

### Return
* [CP_Image](Types/#CP_Image) - A new [CP_Image](Types/#CP_Image) based on the provided data.

## Example
```C
CP_Image stripes = NULL;

void game_init(void)
{
    // Red, green, blue and alpha for each pixel, row by row
    unsigned char pixelData[] = {
        255, 0, 0, 255,   255, 0, 0, 255,  // top row: 2 red pixels
        0, 0, 255, 255,   0, 0, 255, 255   // bottom row: 2 blue pixels
    };

    stripes = CP_Image_CreateFromData(2, 2, pixelData);
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

    float width = (float)CP_System_GetWindowWidth();
    float height = (float)CP_System_GetWindowHeight();

    // The 2x2 image stretched over the whole window. The image filter blends
    // the red into the blue; CP_IMAGE_FILTER_NEAREST would keep them sharp.
    CP_Image_Draw(stripes, width / 2.0f, height / 2.0f, width, height, 255);
}

void game_exit(void)
{
    CP_Image_Free(&stripes);
}
```

## Related
* [CP_Image_Draw](Image/#CP_Image_Draw)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_Settings_ImageFilterMode](Settings/#CP_Settings_ImageFilterMode)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Image_Screenshot
This function will capture an area of the screen and return it as a [CP_Image](Types/#CP_Image). The area is in window coordinates, the same units as drawing, and the image is `w` by `h` pixels.

On high-DPI screens, such as a Retina Mac, the window has more pixels than that, and each pixel of the screenshot is the average of the screen pixels it covers (in 3.0.1 and later).

## Function
```C
CP_Image CP_Image_Screenshot(int x, int y, int w, int h);
```

### Parameters
* x (int) - The X coordinate of the top left corner of the screen area to be captured.
* y (int) - The Y coordinate of the top left corner of the screen area to be captured.
* w (int) - The width of the screen area to be captured.
* h (int) - The height of the screen area to be captured.

### Return
* [CP_Image](Types/#CP_Image) - A new [CP_Image](Types/#CP_Image) that matches the specified screen area.

## Example
```C
CP_Image screenshot = NULL;

void game_init(void)
{
    // Draw images from their top left corner
    CP_Settings_ImageMode(CP_POSITION_CORNER);
}

void game_update(void)
{
    int windowWidth = CP_System_GetWindowWidth();
    int windowHeight = CP_System_GetWindowHeight();

    // Something to take a picture of: a circle that follows the mouse
    CP_Graphics_ClearBackground(CP_Color_Create(60, 60, 60, 255));
    CP_Graphics_DrawCircle(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 80.0f);

    // S takes a screenshot of the entire window, replacing the last one
    if (CP_Input_KeyTriggered(KEY_S))
    {
        CP_Image_Free(&screenshot);
        screenshot = CP_Image_Screenshot(0, 0, windowWidth, windowHeight);
    }

    // Show the last screenshot at a quarter size in the top left corner
    if (screenshot != NULL)
    {
        CP_Image_Draw(screenshot, 10.0f, 10.0f, windowWidth / 4.0f, windowHeight / 4.0f, 255);
    }
}

void game_exit(void)
{
    CP_Image_Free(&screenshot);
}
```

## Related
* [CP_Image_Draw](Image/#CP_Image_Draw)
* [CP_Image_Free](Image/#CP_Image_Free)
* [CP_Settings_ImageMode](Settings/#CP_Settings_ImageMode)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Image_GetPixelData
This function allows you to get an array of [CP_Color](Types/#CP_Color) variables that correspond to the pixels in a [CP_Image](Types/#CP_Image). You must create and delete the array yourself, and its length must be the same as the number of pixels in the image (in other words, the image width times the image height).

## Function
```C
void CP_Image_GetPixelData(CP_Image img, CP_Color* pixelDataOutput);
```

### Parameters
* img ([CP_Image](Types/#CP_Image)) - The image to get the pixel data from.
* pixelDataOutput ([CP_Color](Types/#CP_Color)*) - This CP_Color array will be filled with the color data from the image.

### Return
This function does not return anything.

## Example
```C
CP_Image myImage;

void game_init(void)
{
    // The black DigiPen logo from the template's Assets folder
    myImage = CP_Image_Load("Assets/DigiPen_BLACK.png");

    // Get the size of the array using the image width and height
    int arraySize = CP_Image_GetWidth(myImage) * CP_Image_GetHeight(myImage);

    // Create the array using the image size and the size of a CP_Color
    CP_Color* colorArray = malloc(arraySize * sizeof(CP_Color));

    // Get the array of pixel colors from the image
    CP_Image_GetPixelData(myImage, colorArray);

    // If any pixel is not transparent, set it to red
    CP_Color red = CP_Color_Create(255, 0, 0, 255);
    for (int i = 0; i < arraySize; ++i)
    {
        if (colorArray[i].a > 0)
        {
            colorArray[i] = red;
        }
    }

    // Update the image with the altered pixels
    CP_Image_UpdatePixelData(myImage, colorArray);

    // Free the array memory
    free(colorArray);
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Image_Draw(myImage, CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f, 257.0f, 62.0f, 255);
}
```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Color](Types/#CP_Color)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_GetWidth](Image/#CP_Image_GetWidth)
* [CP_Image_GetHeight](Image/#CP_Image_GetHeight)
* [CP_Image_UpdatePixelData](Image/#CP_Image_UpdatePixelData)
* [CP_Image_Draw](Image/#CP_Image_Draw)

# CP_Image_UpdatePixelData
This function will replace the current pixel data in the image with the data in the array which is passed into the function. Make sure the array is at least as big as the number of pixels in the image!

## Function
```C
void CP_Image_UpdatePixelData(CP_Image img, CP_Color* pixelDataInput);
```

### Parameters
* img (CP_Image) - The image to copy the pixel data into.
* pixelDataInput (CP_Color*) - A CP_Color array that will be used to change the image pixels.

### Return
This function does not return anything.

## Example
```C
CP_Image myImage;

void game_init(void)
{
    // The black DigiPen logo from the template's Assets folder
    myImage = CP_Image_Load("Assets/DigiPen_BLACK.png");

    // Get the size of the array using the image width and height
    int arraySize = CP_Image_GetWidth(myImage) * CP_Image_GetHeight(myImage);

    // Create the array using the image size and the size of a CP_Color
    CP_Color* colorArray = malloc(arraySize * sizeof(CP_Color));

    // Get the array of pixel colors from the image
    CP_Image_GetPixelData(myImage, colorArray);

    // If any pixel is not transparent, set it to red
    CP_Color red = CP_Color_Create(255, 0, 0, 255);
    for (int i = 0; i < arraySize; ++i)
    {
        if (colorArray[i].a > 0)
        {
            colorArray[i] = red;
        }
    }

    // Update the image with the altered pixels
    CP_Image_UpdatePixelData(myImage, colorArray);

    // Free the array memory
    free(colorArray);
}

void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Image_Draw(myImage, CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f, 257.0f, 62.0f, 255);
}
```

## Related
* [CP_Image](Types/#CP_Image)
* [CP_Color](Types/#CP_Color)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_GetWidth](Image/#CP_Image_GetWidth)
* [CP_Image_GetHeight](Image/#CP_Image_GetHeight)
* [CP_Image_GetPixelData](Image/#CP_Image_GetPixelData)
