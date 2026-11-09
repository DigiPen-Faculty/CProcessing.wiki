*Assets* are the files a program loads: images, sounds and fonts. This page explains where to put them, how to name them in your code, and when to load and free them.

# The Assets folder
Put asset files in the `Assets` folder of your project, next to `main.c`, and load them with a path that starts with `Assets/`:

```C
CP_Image logo = NULL;

void game_init(void)
{
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
}
```

Folders inside `Assets` work too: `"Assets/Piano/c.wav"`. Use forward slashes `/`, which work on every computer. A backslash `\` only works on Windows, and in C it has to be written twice (`"Assets\\logo.png"`).

When you build, the template copies the `Assets` folder next to your program. CProcessing looks for a path like `"Assets/logo.png"` first in the current folder, and then next to the program (in 3.1.0 and later), so it's found whether the program is started from Visual Studio, VS Code, a terminal, or by double-clicking it.

Names must match exactly, including uppercase and lowercase letters: Windows doesn't mind if they're different, but Linux and macOS do, so `"assets/Logo.PNG"` works on one computer and not the other.

# What the template comes with
The template's `Assets` folder has some files to try:

* `DigiPen_RED.png`, `DigiPen_BLACK.png` and `DigiPen_WHITE.png`: the DigiPen logo, 1026 by 249 pixels
* `BassDrum.wav`, `Snare.wav`, `HiHat.wav`, `Clap.wav` and `Cowbell.wav`: drum sounds
* `Piano/a.wav` to `Piano/g.wav`, and `Notes/a.wav` to `Notes/g.wav`: musical notes

Replace them with your own files whenever you like.

# File types
* **Images** ([CP_Image_Load](Image/#CP_Image_Load)): PNG, JPEG, BMP and TGA. GIFs load their first frame only. PNG is the usual choice, since it keeps transparency.
* **Sounds** ([CP_Sound_Load](Sound/#CP_Sound_Load)): WAV, OGG, MP3 and FLAC. Use [CP_Sound_LoadStream](Sound/#CP_Sound_LoadStream) for long music, so it isn't all loaded into memory at once.
* **Fonts** ([CP_Font_Load](Font/#CP_Font_Load)): TrueType (`.ttf`) and OpenType (`.otf`). Without one, text uses CProcessing's built-in font.

# Load once, free when done
Loading reads a file from the disk, which is slow, so load assets once, in an init function, and keep them in variables. Don't load in an update function: that would load the file 60 times a second.

When you're done with an asset, free it, usually in the exit function of the same [game state](Game-states):

```C
CP_Image logo = NULL;
CP_Sound clap = NULL;

void game_init(void)
{
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
    clap = CP_Sound_Load("Assets/Clap.wav");
}

void game_update(void)
{
    if (CP_Input_KeyTriggered(KEY_SPACE))
    {
        CP_Sound_Play(clap);
    }

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Image_Draw(logo, 200.0f, 200.0f, 257.0f, 62.0f, 255);
}

void game_exit(void)
{
    CP_Image_Free(&logo);
    CP_Sound_Free(&clap);
}
```

# When a file doesn't load
If a file can't be found or read, the load function returns `NULL`, and drawing or playing `NULL` does nothing. So a missing image doesn't crash the program: it just doesn't appear. To find out why, check for `NULL` and print the path:

```C
CP_Image logo = NULL;

void game_init(void)
{
    logo = CP_Image_Load("Assets/DigiPen_RED.png");
    if (logo == NULL)
    {
        printf("Couldn't load Assets/DigiPen_RED.png\n");
    }
}
```

[Debugging](Debugging) explains where `printf` output appears. The usual causes:

* The file isn't in the `Assets` folder, or the name or the folder is spelled differently, including uppercase and lowercase.
* The file was added after the last build, so it wasn't copied next to the program yet: build again.
* The file's extension doesn't match what it really is, for example a JPEG renamed to `.png` is fine, but a `.psd` or `.webp` renamed to `.png` isn't.

# Next
* [Debugging](Debugging)
