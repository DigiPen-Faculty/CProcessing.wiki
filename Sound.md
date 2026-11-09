This section contains all Sound functions.

If the computer has no audio device (for example a server or a virtual machine without sound), sounds still load and play silently instead of causing errors.

# Table Of Contents
* [CP_Sound_Load          ](#CP_Sound_Load)
* [CP_Sound_LoadStream    ](#CP_Sound_LoadStream)
* [CP_Sound_Free          ](#CP_Sound_Free)
* [CP_Sound_Play          ](#CP_Sound_Play)
* [CP_Sound_PlayAdvanced  ](#CP_Sound_PlayAdvanced)
* [CP_Sound_PauseAll      ](#CP_Sound_PauseAll)
* [CP_Sound_PauseGroup    ](#CP_Sound_PauseGroup)
* [CP_Sound_ResumeAll     ](#CP_Sound_ResumeAll)
* [CP_Sound_ResumeGroup   ](#CP_Sound_ResumeGroup)
* [CP_Sound_StopAll       ](#CP_Sound_StopAll)
* [CP_Sound_StopGroup     ](#CP_Sound_StopGroup)
* [CP_Sound_SetGroupVolume](#CP_Sound_SetGroupVolume)
* [CP_Sound_GetGroupVolume](#CP_Sound_GetGroupVolume)
* [CP_Sound_SetGroupPitch ](#CP_Sound_SetGroupPitch)
* [CP_Sound_GetGroupPitch ](#CP_Sound_GetGroupPitch)

# CP_Sound_Load
Load a [CP_Sound](Types/#CP_Sound) by inputting the file path of the sound file as a string (const char*).

A relative path, such as "Assets/jump.wav", is looked for from the current folder, and then next to the program (in 3.1.0 and later). So a game finds its Assets folder whether it's started from Visual Studio, a terminal, or by double-clicking it, which on macOS starts it in the home folder.

## Function
```C
CP_Sound CP_Sound_Load(const char* filepath);
```

### Parameters
* filepath (const char*) - The path to the sound file that you want to load.

### Return
* [CP_Sound](Types/#CP_Sound) - The loaded sound, returns a NULL CP_Sound if the sound could not be loaded.

## Example
```C
CP_Sound mySound = NULL;

void game_init(void)
{
    // A sound from the template's Assets folder
    mySound = CP_Sound_Load("Assets/Clap.wav");
}

void game_update(void)
{
    // S plays the sound once
    if (CP_Input_KeyTriggered(KEY_S))
    {
        CP_Sound_Play(mySound);
    }
}

void game_exit(void)
{
    CP_Sound_Free(&mySound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Play](Sound/#CP_Sound_Play)
* [CP_Sound_Free](Sound/#CP_Sound_Free)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Sound_LoadStream
Loads a [CP_Sound](Types/#CP_Sound) from the given file path, and streams the audio from disk while it is playing instead of loading the entire file into memory.  This is meant to be used on longer music tracks.  It will also set the file to loop and place it in the CP_SOUND_GROUP_MUSIC by default.

A relative path, such as "Assets/music.wav", is looked for from the current folder, and then next to the program (in 3.1.0 and later). So a game finds its Assets folder whether it's started from Visual Studio, a terminal, or by double-clicking it, which on macOS starts it in the home folder.

## Function
```C
CP_Sound CP_Sound_LoadStream(const char* filepath);
```

### Parameters
* filepath (const char*) - The filepath to the music you want to load.

### Return
* [CP_Sound](Types/#CP_Sound) - The music loaded from the given filepath, returns NULL if no music could be loaded.

## Example
```C
CP_Sound music = NULL;

void game_init(void)
{
    // A long music file you added to your Assets folder. Streaming plays it
    // from the disk as it goes, instead of loading it all into memory first.
    music = CP_Sound_LoadStream("Assets/music.ogg");

    // Start the music once, at the beginning of the level: it loops by itself
    CP_Sound_Play(music);
}

void game_exit(void)
{
    CP_Sound_Free(&music);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](Sound/#CP_Sound_Load)
* [CP_Sound_Play](Sound/#CP_Sound_Play)
* [CP_Sound_Free](Sound/#CP_Sound_Free)

# CP_Sound_Free
Frees a given [CP_Sound](Types/#CP_Sound) from memory. The [CP_Sound](Types/#CP_Sound) will not be valid after this call.

## Function
```C
void CP_Sound_Free(CP_Sound* sound);
```

### Parameters
* sound ([CP_Sound](Types/#CP_Sound)) - The sound you want to free.

### Return
This function does not return anything

## Example
```C
CP_Sound mySound = NULL;

void game_init(void)
{
    mySound = CP_Sound_Load("Assets/Clap.wav");
}

void game_exit(void)
{
    // Free each sound you loaded when you're done with it
    CP_Sound_Free(&mySound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](Sound/#CP_Sound_Load)
* [CP_Sound_LoadStream](Sound/#CP_Sound_LoadStream)
* [CP_Sound_Play](Sound/#CP_Sound_Play)

# CP_Sound_Play
Plays a given [CP_Sound](Types/#CP_Sound).  If the file was loaded with [CP_Sound_Load](#CP_Sound_Load) then it will play once in the [CP_SOUND_GROUP_SFX](Types/#CP_SOUND_GROUP) sound group.  If the file was loaded with [CP_Sound_LoadStream](#CP_Sound_LoadStream) then it will play looped in the [CP_SOUND_GROUP_MUSIC](Types/#CP_SOUND_GROUP) sound group.

## Function
```C
void CP_Sound_Play(CP_Sound sound);
```

### Parameters
* sound ([CP_Sound](Types/#CP_Sound)) - The sound you want to play.

### Return
This function does not return anything.

## Example
```C
CP_Sound mySound = NULL;

void game_init(void)
{
    // A sound from the template's Assets folder
    mySound = CP_Sound_Load("Assets/Clap.wav");
}

void game_update(void)
{
    // S plays the sound once
    if (CP_Input_KeyTriggered(KEY_S))
    {
        CP_Sound_Play(mySound);
    }
}

void game_exit(void)
{
    CP_Sound_Free(&mySound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Sound_Load](Sound/#CP_Sound_Load)
* [CP_Sound_Free](Sound/#CP_Sound_Free)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Sound_PlayAdvanced
Plays a given [CP_Sound](Types/#CP_Sound) with provided values for the sound's volume and pitch, whether the sound will loop, and the sound group to play it in.

## Function
```C
void CP_Sound_PlayAdvanced(CP_Sound sound, float volume, float pitch, CP_BOOL looping, CP_SOUND_GROUP group);
```

### Parameters
* sound ([CP_Sound](Types/#CP_Sound)) - The sound that you want to play.
* volume (float) - The volume modifier that you want to apply (1.0f = no modification, 0.0 = silent).
* pitch (float) - The pitch modification that you want to apply (1.0f = no modification, 0.5 = half pitch, 2.0 = double pitch).
* looping ([CP_BOOL](Types/#CP_BOOL)) - If you want the sound to loop or not.
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want the sound played in.

### Return
This function does not return anything.

## Example
```C
CP_Sound mySound = NULL;

void game_init(void)
{
    // A sound from the template's Assets folder
    mySound = CP_Sound_Load("Assets/Cowbell.wav");
}

void game_update(void)
{
    // 1, 2 and 3 play the cowbell once: an octave down (half the pitch),
    // as recorded, and an octave up (double the pitch). In the sound effects group.
    if (CP_Input_KeyTriggered(KEY_1))
    {
        CP_Sound_PlayAdvanced(mySound, 1.0f, 0.5f, FALSE, CP_SOUND_GROUP_SFX);
    }
    else if (CP_Input_KeyTriggered(KEY_2))
    {
        CP_Sound_PlayAdvanced(mySound, 1.0f, 1.0f, FALSE, CP_SOUND_GROUP_SFX);
    }
    else if (CP_Input_KeyTriggered(KEY_3))
    {
        CP_Sound_PlayAdvanced(mySound, 1.0f, 2.0f, FALSE, CP_SOUND_GROUP_SFX);
    }
}

void game_exit(void)
{
    CP_Sound_Free(&mySound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Play](Sound/#CP_Sound_Play)
* [CP_Sound_Load](Sound/#CP_Sound_Load)
* [CP_Sound_Free](Sound/#CP_Sound_Free)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Sound_PauseAll
Pauses all [CP_Sounds](Types/#CP_Sound) that are currently playing.

## Function
```C
void CP_Sound_PauseAll(void);
```

### Parameters
This function has no parameters.

### Return
This function does not return anything.

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // P pauses every sound, and R carries on from where they were
    if (CP_Input_KeyTriggered(KEY_P))
    {
        CP_Sound_PauseAll();
    }
    else if (CP_Input_KeyTriggered(KEY_R))
    {
        CP_Sound_ResumeAll();
    }
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_ResumeAll](Sound/#CP_Sound_ResumeAll)
* [CP_Sound_PauseGroup](Sound/#CP_Sound_PauseGroup)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Sound_PauseGroup
Pauses all [CP_Sounds](Types/#CP_Sound) currently playing within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Function
```C
void CP_Sound_PauseGroup(CP_SOUND_GROUP group);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want to pause.

### Return
This function does not return anything.

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // P pauses only the hi-hat's group: the bass drum keeps playing.
    // R carries on with the hi-hat from where it was.
    if (CP_Input_KeyTriggered(KEY_P))
    {
        CP_Sound_PauseGroup(CP_SOUND_GROUP_2);
    }
    else if (CP_Input_KeyTriggered(KEY_R))
    {
        CP_Sound_ResumeGroup(CP_SOUND_GROUP_2);
    }
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_ResumeGroup](Sound/#CP_Sound_ResumeGroup)
* [CP_Sound_PauseAll](Sound/#CP_Sound_PauseAll)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Sound_ResumeAll
Resumes all [CP_Sounds](Types/#CP_Sound) that are currently paused.

## Function
```C
void CP_Sound_ResumeAll(void);
```

### Parameters
This function has no parameters.

### Return
This function does not return anything.

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // P pauses every sound, and R carries on from where they were
    if (CP_Input_KeyTriggered(KEY_P))
    {
        CP_Sound_PauseAll();
    }
    else if (CP_Input_KeyTriggered(KEY_R))
    {
        CP_Sound_ResumeAll();
    }
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_PauseAll](Sound/#CP_Sound_PauseAll)
* [CP_Sound_ResumeGroup](Sound/#CP_Sound_ResumeGroup)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Sound_ResumeGroup
Resumes all [CP_Sounds](Types/#CP_Sound) that are currently paused within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Function
```C
void CP_Sound_ResumeGroup(CP_SOUND_GROUP group);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want to resume playing.

### Return
This function does not return anything.

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // P pauses only the hi-hat's group: the bass drum keeps playing.
    // R carries on with the hi-hat from where it was.
    if (CP_Input_KeyTriggered(KEY_P))
    {
        CP_Sound_PauseGroup(CP_SOUND_GROUP_2);
    }
    else if (CP_Input_KeyTriggered(KEY_R))
    {
        CP_Sound_ResumeGroup(CP_SOUND_GROUP_2);
    }
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_PauseGroup](Sound/#CP_Sound_PauseGroup)
* [CP_Sound_ResumeAll](Sound/#CP_Sound_ResumeAll)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Sound_StopAll
Stops all currently playing [CP_Sounds](Types/#CP_Sound) in all [CP_SOUND_GROUPS](Types/#CP_SOUND_GROUP) and resets them to their beginnings.

## Function
```C
void CP_Sound_StopAll(void);
```

### Parameters
This function has no parameters.

### Return
This function does not return anything.

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // S stops every sound. Stopped sounds don't resume:
    // Space starts both again from the beginning.
    if (CP_Input_KeyTriggered(KEY_S))
    {
        CP_Sound_StopAll();
    }
    else if (CP_Input_KeyTriggered(KEY_SPACE))
    {
        CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
        CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
    }
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_StopGroup](Sound/#CP_Sound_StopGroup)
* [CP_Sound_PauseAll](Sound/#CP_Sound_PauseAll)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Sound_StopGroup
Stops all [CP_Sounds](Types/#CP_Sound) that are currently playing within a given group and resets them to their beginnings.

## Function
```C
void CP_Sound_StopGroup(CP_SOUND_GROUP group);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The group that you want to stop all sounds in.

### Return
This function does not return anything.

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // S stops only the hi-hat's group: the bass drum keeps playing.
    // Space starts the hi-hat again from the beginning.
    if (CP_Input_KeyTriggered(KEY_S))
    {
        CP_Sound_StopGroup(CP_SOUND_GROUP_2);
    }
    else if (CP_Input_KeyTriggered(KEY_SPACE))
    {
        CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    }
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_StopAll](Sound/#CP_Sound_StopAll)
* [CP_Sound_PauseGroup](Sound/#CP_Sound_PauseGroup)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Sound_SetGroupVolume
Sets the volume of all [CP_Sounds](Types/#CP_Sound) within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

A sound played in the group afterwards plays at its own volume times the group's. Sounds already playing in the group change to the new group volume itself: the volume each one was played with is replaced, not multiplied. To change sounds by different amounts while they play, put them in different groups.

## Function
```C
void CP_Sound_SetGroupVolume(CP_SOUND_GROUP group, float volume);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want to set the volume for.
* volume (float) - The volume modifier you want to apply to the group (1.0f is normal volume, 0.0 is silent).

### Return
This function does not return anything.

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // The up and down arrows change the hi-hat group's volume
    float volume = CP_Sound_GetGroupVolume(CP_SOUND_GROUP_2);
    if (CP_Input_KeyTriggered(KEY_UP))
    {
        volume += 0.1f;
    }
    else if (CP_Input_KeyTriggered(KEY_DOWN))
    {
        volume -= 0.1f;
    }
    volume = CP_Math_ClampFloat(volume, 0.0f, 1.0f);
    CP_Sound_SetGroupVolume(CP_SOUND_GROUP_2, volume);

    // Show it
    char text[64] = { 0 };
    snprintf(text, sizeof(text), "Hi-hat volume: %.2f", volume);
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 40.0f);
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_GetGroupVolume](Sound/#CP_Sound_GetGroupVolume)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Math_ClampFloat](Math/#CP_Math_ClampFloat)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_Sound_GetGroupVolume
Gets the volume modifier of all [CP_Sounds](Types/#CP_Sound) within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Function
```C
float CP_Sound_GetGroupVolume(CP_SOUND_GROUP group);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want the volume modifier of.

### Return
* float - The current volume modifier applied to all sounds within the given group.

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // The up and down arrows change the hi-hat group's volume
    float volume = CP_Sound_GetGroupVolume(CP_SOUND_GROUP_2);
    if (CP_Input_KeyTriggered(KEY_UP))
    {
        volume += 0.1f;
    }
    else if (CP_Input_KeyTriggered(KEY_DOWN))
    {
        volume -= 0.1f;
    }
    volume = CP_Math_ClampFloat(volume, 0.0f, 1.0f);
    CP_Sound_SetGroupVolume(CP_SOUND_GROUP_2, volume);

    // Show it
    char text[64] = { 0 };
    snprintf(text, sizeof(text), "Hi-hat volume: %.2f", volume);
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 40.0f);
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_SetGroupVolume](Sound/#CP_Sound_SetGroupVolume)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Math_ClampFloat](Math/#CP_Math_ClampFloat)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_Sound_SetGroupPitch
Sets the pitch modifier of all [CP_Sounds](Types/#CP_Sound) within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

A sound played in the group afterwards plays at its own pitch times the group's. (Before 3.1.0, sounds played at a pitch of 1.0, which includes CP_Sound_Play, ignored the group's pitch.) Sounds already playing in the group change to the new group pitch itself: the pitch each one was played with is replaced, not multiplied. To change sounds by different amounts while they play, put them in different groups.

## Function
```C
void CP_Sound_SetGroupPitch(CP_SOUND_GROUP group, float pitch);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want to modify the pitch of.
* pitch (float) - The pitch modifier that you want to give to all sounds in the given group (1.0 is normal pitch, 0.5 is half pitch, 2.0 is double pitch).

### Return
This function does not return anything

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // The up and down arrows change the hi-hat group's pitch
    float pitch = CP_Sound_GetGroupPitch(CP_SOUND_GROUP_2);
    if (CP_Input_KeyTriggered(KEY_UP))
    {
        pitch += 0.25f;
    }
    else if (CP_Input_KeyTriggered(KEY_DOWN))
    {
        pitch -= 0.25f;
    }
    pitch = CP_Math_ClampFloat(pitch, 0.25f, 4.0f);
    CP_Sound_SetGroupPitch(CP_SOUND_GROUP_2, pitch);

    // Show it
    char text[64] = { 0 };
    snprintf(text, sizeof(text), "Hi-hat pitch: %.2f", pitch);
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 40.0f);
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_GetGroupPitch](Sound/#CP_Sound_GetGroupPitch)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Math_ClampFloat](Math/#CP_Math_ClampFloat)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_Sound_GetGroupPitch
Gets the pitch modifier applied to all [CP_Sounds](Types/#CP_Sound) within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Function
```C
float CP_Sound_GetGroupPitch(CP_SOUND_GROUP group);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want to get the pitch of.

### Return
* float - The current pitch modifier of the specified [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Example
```C
CP_Sound hiHat = NULL;
CP_Sound bassDrum = NULL;

void game_init(void)
{
    // Two drum sounds from the template's Assets folder, each looping in its own group
    hiHat = CP_Sound_Load("Assets/HiHat.wav");
    bassDrum = CP_Sound_Load("Assets/BassDrum.wav");
    CP_Sound_PlayAdvanced(hiHat, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_2);
    CP_Sound_PlayAdvanced(bassDrum, 1.0f, 1.0f, TRUE, CP_SOUND_GROUP_3);
}

void game_update(void)
{
    // The up and down arrows change the hi-hat group's pitch
    float pitch = CP_Sound_GetGroupPitch(CP_SOUND_GROUP_2);
    if (CP_Input_KeyTriggered(KEY_UP))
    {
        pitch += 0.25f;
    }
    else if (CP_Input_KeyTriggered(KEY_DOWN))
    {
        pitch -= 0.25f;
    }
    pitch = CP_Math_ClampFloat(pitch, 0.25f, 4.0f);
    CP_Sound_SetGroupPitch(CP_SOUND_GROUP_2, pitch);

    // Show it
    char text[64] = { 0 };
    snprintf(text, sizeof(text), "Hi-hat pitch: %.2f", pitch);
    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));
    CP_Font_DrawText(text, 20.0f, 40.0f);
}

void game_exit(void)
{
    CP_Sound_Free(&hiHat);
    CP_Sound_Free(&bassDrum);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_SetGroupPitch](Sound/#CP_Sound_SetGroupPitch)
* [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced)
* [CP_Math_ClampFloat](Math/#CP_Math_ClampFloat)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
