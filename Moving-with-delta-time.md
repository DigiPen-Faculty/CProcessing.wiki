This page explains how to move things smoothly, at the same speed on every computer, using the time each frame takes.

# Speed per second, not per frame
Moving something 2 pixels every frame works, until the program runs on a computer that draws 144 frames a second instead of 60, or on a slow laptop that only manages 30. Then it moves more than twice as fast, or half as fast.

The fix is to give speeds in **pixels per second**, and each frame move by the speed times the time the frame took. That time is [CP_System_GetDt](System/#CP_System_GetDt) ("delta time"), in seconds: about 0.0167 at 60 frames a second.

```C
float x = 0.0f;

void game_update(void)
{
    // 100 pixels per second, however many frames a second there are
    float speed = 100.0f;
    x += speed * CP_System_GetDt();

    // Back to the left edge after leaving the right one
    if (x > CP_System_GetWindowWidth())
    {
        x = 0.0f;
    }

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(x, 200.0f, 40.0f);
}
```

The same goes for anything that changes over time: a timer counts down by `CP_System_GetDt()` each frame, and a spinning object turns by degrees per second times `CP_System_GetDt()`.

# Moving with the keyboard
[CP_Input_KeyDown](Input/#CP_Input_KeyDown) is `TRUE` for every frame a key is held, so it's the one for movement. ([CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered) is `TRUE` only on the frame the key goes down, for things that happen once per press, like jumping.)

A [CP_Vector](Types/#CP_Vector) holds an x and a y together, which keeps the math short. This moves a circle with WASD or the arrow keys:

```C
CP_Vector position;

void game_init(void)
{
    position = CP_Vector_Set(200.0f, 200.0f);
}

void game_update(void)
{
    // Which way the keys point: x is -1, 0 or 1, and so is y
    CP_Vector direction = CP_Vector_Zero();
    if (CP_Input_KeyDown(KEY_A) || CP_Input_KeyDown(KEY_LEFT))  direction.x -= 1.0f;
    if (CP_Input_KeyDown(KEY_D) || CP_Input_KeyDown(KEY_RIGHT)) direction.x += 1.0f;
    if (CP_Input_KeyDown(KEY_W) || CP_Input_KeyDown(KEY_UP))    direction.y -= 1.0f;  // up is -y
    if (CP_Input_KeyDown(KEY_S) || CP_Input_KeyDown(KEY_DOWN))  direction.y += 1.0f;

    // Diagonally, (1, 1) is about 1.41 long: normalizing makes it 1, so
    // moving diagonally isn't faster than moving straight
    if (direction.x != 0.0f || direction.y != 0.0f)
    {
        direction = CP_Vector_Normalize(direction);
    }

    // 200 pixels per second in that direction
    CP_Vector step = CP_Vector_Scale(direction, 200.0f * CP_System_GetDt());
    position = CP_Vector_Add(position, step);

    // Stay inside the window
    position.x = CP_Math_ClampFloat(position.x, 0.0f, (float)CP_System_GetWindowWidth());
    position.y = CP_Math_ClampFloat(position.y, 0.0f, (float)CP_System_GetWindowHeight());

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(position.x, position.y, 40.0f);
}
```

Normalizing a zero vector divides by zero, which is why it's only done when a key is held.

# Velocity and gravity
Things that coast, fall and bounce keep a **velocity**, a speed with a direction, and change it over time. Gravity is an acceleration: it adds to the downward velocity every second.

```C
CP_Vector position;
CP_Vector velocity;

void game_init(void)
{
    position = CP_Vector_Set(50.0f, 50.0f);
    velocity = CP_Vector_Set(120.0f, 0.0f);  // pixels per second
}

void game_update(void)
{
    float dt = CP_System_GetDt();
    float ground = (float)CP_System_GetWindowHeight() - 20.0f;  // the ball's middle when it's on the bottom (its radius is 20)

    // Gravity speeds the fall up by 600 pixels per second, every second
    velocity.y += 600.0f * dt;
    position = CP_Vector_Add(position, CP_Vector_Scale(velocity, dt));

    // Bounce off the floor, losing a little speed each time
    if (position.y > ground)
    {
        position.y = ground;
        velocity.y = -velocity.y * 0.8f;
    }

    // Space throws it again from the top left
    if (CP_Input_KeyTriggered(KEY_SPACE))
    {
        position = CP_Vector_Set(50.0f, 50.0f);
        velocity = CP_Vector_Set(120.0f, 0.0f);
    }

    CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
    CP_Graphics_DrawCircle(position.x, position.y, 40.0f);
}
```

# Next
* [Transforms](Transforms)
* The [Vector](Vector) page, for every vector function
