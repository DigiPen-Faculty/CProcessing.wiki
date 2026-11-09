What every setting is when a program starts, before your code changes it. Settings stay as they are until you change them, from one frame to the next (see [How a frame works](How-a-frame-works)), so change them in your init function to set your own defaults.

# Window and timing
| Setting | Starts as | Change it with |
|---|---|---|
| Window size | 400 by 400 pixels | [CP_System_SetWindowSize](System/#CP_System_SetWindowSize), [CP_System_Fullscreen](System/#CP_System_Fullscreen) |
| Window position | the middle of the main monitor | [CP_System_SetWindowPosition](System/#CP_System_SetWindowPosition) |
| Window title | "CProcessing Application" | [CP_System_SetWindowTitle](System/#CP_System_SetWindowTitle) |
| Background | grey (150, 150, 150) | [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground) |
| Frame rate | 60 frames a second | [CP_System_SetFrameRate](System/#CP_System_SetFrameRate) |
| Cursor | visible, free to leave the window | [CP_System_ShowCursor](System/#CP_System_ShowCursor), [CP_System_SetCursorMode](System/#CP_System_SetCursorMode) |
| Console (Windows) | none | [CP_System_ShowConsole](System/#CP_System_ShowConsole) |
| Random numbers | seeded from the clock, so different every run | [CP_Random_Seed](Random/#CP_Random_Seed) |

# Shapes
| Setting | Starts as | Change it with |
|---|---|---|
| Fill color | light grey (200, 200, 200), opaque | [CP_Settings_Fill](Settings/#CP_Settings_Fill), [CP_Settings_NoFill](Settings/#CP_Settings_NoFill) |
| Stroke (outline) color | black (0, 0, 0), opaque | [CP_Settings_Stroke](Settings/#CP_Settings_Stroke), [CP_Settings_NoStroke](Settings/#CP_Settings_NoStroke) |
| Stroke weight | 3 pixels | [CP_Settings_StrokeWeight](Settings/#CP_Settings_StrokeWeight) |
| Line ends | `CP_LINE_CAP_BUTT` (square, ending at the point) | [CP_Settings_LineCapMode](Settings/#CP_Settings_LineCapMode) |
| Line corners | `CP_LINE_JOINT_BEVEL` (cut off) | [CP_Settings_LineJointMode](Settings/#CP_Settings_LineJointMode) |
| Rectangle position | `CP_POSITION_CENTER`: (x, y) is the middle | [CP_Settings_RectMode](Settings/#CP_Settings_RectMode) |
| Ellipse and circle position | `CP_POSITION_CENTER` | [CP_Settings_EllipseMode](Settings/#CP_Settings_EllipseMode) |
| Anti-aliasing (smooth edges) | on | [CP_Settings_AntiAlias](Settings/#CP_Settings_AntiAlias) |
| Blend mode | `CP_BLEND_ALPHA` (normal transparency) | [CP_Settings_BlendMode](Settings/#CP_Settings_BlendMode) |
| Transform | none; undone at the start of every frame | [CP_Settings_Translate](Settings/#CP_Settings_Translate), [CP_Settings_Rotate](Settings/#CP_Settings_Rotate), [CP_Settings_Scale](Settings/#CP_Settings_Scale) |

# Images
| Setting | Starts as | Change it with |
|---|---|---|
| Image position | `CP_POSITION_CENTER` | [CP_Settings_ImageMode](Settings/#CP_Settings_ImageMode) |
| Tint | none (white) | [CP_Settings_Tint](Settings/#CP_Settings_Tint), [CP_Settings_NoTint](Settings/#CP_Settings_NoTint) |
| Filter (drawn bigger or smaller) | `CP_IMAGE_FILTER_LINEAR` (smooth) | [CP_Settings_ImageFilterMode](Settings/#CP_Settings_ImageFilterMode) |
| Wrap (outside the image's edges) | `CP_IMAGE_WRAP_CLAMP` (nothing drawn) | [CP_Settings_ImageWrapMode](Settings/#CP_Settings_ImageWrapMode) |

# Text
| Setting | Starts as | Change it with |
|---|---|---|
| Font | the built-in font (Exo 2) | [CP_Font_Set](Font/#CP_Font_Set) |
| Text color | the fill color: light grey | [CP_Settings_Fill](Settings/#CP_Settings_Fill) |
| Text size | 16 | [CP_Settings_TextSize](Settings/#CP_Settings_TextSize) |
| Text alignment | `CP_TEXT_ALIGN_H_LEFT` and `CP_TEXT_ALIGN_V_BASELINE`: (x, y) is the left end of the line the letters sit on | [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment) |

Light grey text on the grey background is hard to read, so most programs set a fill color before drawing text.

# Sound
| Setting | Starts as | Change it with |
|---|---|---|
| Group volumes and pitches | 1 (unchanged) for every group | [CP_Sound_SetGroupVolume](Sound/#CP_Sound_SetGroupVolume), [CP_Sound_SetGroupPitch](Sound/#CP_Sound_SetGroupPitch) |
| Group of [CP_Sound_Play](Sound/#CP_Sound_Play) | `CP_SOUND_GROUP_SFX`, played once; `CP_SOUND_GROUP_MUSIC`, looping, for sounds loaded with [CP_Sound_LoadStream](Sound/#CP_Sound_LoadStream) | [CP_Sound_PlayAdvanced](Sound/#CP_Sound_PlayAdvanced) |

# Next
* [Cheat sheet](Cheat-sheet)
