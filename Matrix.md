This section contains all functions relating to CP_Matrix.

# Table Of Contents
* [CP_Matrix_Set](#CP_Matrix_Set)
* [CP_Matrix_Identity](#CP_Matrix_Identity)
* [CP_Matrix_FromVector](#CP_Matrix_FromVector)
* [CP_Matrix_Scale](#CP_Matrix_Scale)
* [CP_Matrix_Translate](#CP_Matrix_Translate)
* [CP_Matrix_Rotate](#CP_Matrix_Rotate)
* [CP_Matrix_RotateRadians](#CP_Matrix_RotateRadians)
* [CP_Matrix_Transpose](#CP_Matrix_Transpose)
* [CP_Matrix_Inverse](#CP_Matrix_Inverse)
* [CP_Matrix_Multiply](#CP_Matrix_Multiply)

# CP_Matrix_Set
Creates a [CP_Matrix](Types/#CP_Matrix) from the given values.

## Function
```C
CP_Matrix CP_Matrix_Set(float m00, float m01, float m02,
                        float m10, float m11, float m12,
                        float m20, float m21, float m22);
```

### Parameters
* mXY (float) - The 'X' corresponds to the row, the 'Y' corresponds to the column.

Diagram:
[m00][m01][m02]
[m10][m11][m12]
[m20][m21][m22]

### Return
* [CP_Matrix](Types/#CP_Matrix) - The matrix created from the given inputs.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // The last column moves things: to the middle of the window
    CP_Matrix mat = CP_Matrix_Set(1.0f, 0.0f, CP_System_GetWindowWidth() / 2.0f,
                                  0.0f, 1.0f, CP_System_GetWindowHeight() / 2.0f,
                                  0.0f, 0.0f, 1.0f);

    // The rectangle is drawn at (0, 0), which the matrix moves to the middle
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Matrix_Identity
Creates a [CP_Matrix](Types/#CP_Matrix) which is a 3x3 identity matrix.

## Function
```C
CP_Matrix CP_Matrix_Identity(void);
```

### Parameters
This function does not have any parameters

### Return
* [CP_Matrix](Types/#CP_Matrix) - A 3x3 identity matrix.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Move (0, 0) to the middle of the window first
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);

    // Start from the identity (no change), then add a 25 degree turn
    CP_Matrix mat = CP_Matrix_Identity();
    mat = CP_Matrix_Multiply(mat, CP_Matrix_Rotate(25.0f));

    // The rectangle is turned 25 degrees
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_Matrix_Multiply](Matrix/#CP_Matrix_Multiply)
* [CP_Matrix_Rotate](Matrix/#CP_Matrix_Rotate)
* [CP_Settings_Translate](Settings/#CP_Settings_Translate)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Matrix_FromVector
Creates a [CP_Matrix](Types/#CP_Matrix) by inputting each column of the matrix from the given [CP_Vector](Types/#CP_Vector) variables. The bottom row of the matrix will be set to (0, 0, 1).

## Function
```C
CP_Matrix CP_Matrix_FromVector(CP_Vector col1, CP_Vector col2, CP_Vector col3);
```

### Parameters
* col1 ([CP_Vector](Types/#CP_Vector)) - The first column in the matrix.
* col2 ([CP_Vector](Types/#CP_Vector)) - The second column in the matrix.
* col3 ([CP_Vector](Types/#CP_Vector)) - The third column in the matrix.

### Return
* [CP_Matrix](Types/#CP_Matrix) - A 3x3 [CP_Matrix](Types/#CP_Matrix) with the given columns.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Columns: where the x axis points, where the y axis points, and the offset.
    // Here x points down and y points left, a 90 degree turn, moved to (300, 200).
    CP_Vector col1 = CP_Vector_Set(0.0f, 1.0f);
    CP_Vector col2 = CP_Vector_Set(-1.0f, 0.0f);
    CP_Vector col3 = CP_Vector_Set(300.0f, 200.0f);
    CP_Matrix mat = CP_Matrix_FromVector(col1, col2, col3);

    // The rectangle is turned 90 degrees, at (300, 200)
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Matrix_Scale
Creates a [CP_Matrix](Types/#CP_Matrix) used for scaling from the given [CP_Vector](Types/#CP_Vector).

## Function
```C
CP_Matrix CP_Matrix_Scale(CP_Vector scale);
```

### Parameters
* scale ([CP_Vector](Types/#CP_Vector)) - The x and y scale that you want the matrix to hold.

### Return
* [CP_Matrix](Types/#CP_Matrix) - A matrix that can be used to scale other matrices/vectors by the given amounts.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Move (0, 0) to the middle of the window first
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);

    // 3 times as wide and 2 times as tall
    CP_Matrix mat = CP_Matrix_Scale(CP_Vector_Set(3.0f, 2.0f));

    // The 100x60 rectangle is drawn 300x120
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Settings_Translate](Settings/#CP_Settings_Translate)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Matrix_Translate
Creates a translation [CP_Matrix](Types/#CP_Matrix) using the given [CP_Vector](Types/#CP_Vector).

## Function
```C
CP_Matrix CP_Matrix_Translate(CP_Vector offset);
```

### Parameters
* offset ([CP_Vector](Types/#CP_Vector)) - The x and y translation that you want the matrix to hold.

### Return
* [CP_Matrix](Types/#CP_Matrix) - A translation matrix using the given values.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Move everything 200 pixels right and 150 down
    CP_Matrix mat = CP_Matrix_Translate(CP_Vector_Set(200.0f, 150.0f));

    // The rectangle is drawn at (200, 150) instead of (0, 0)
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Matrix_Rotate
Creates a rotation [CP_Matrix](Types/#CP_Matrix) using the given angle in degrees.

## Function
```C
CP_Matrix CP_Matrix_Rotate(float degrees);
```

### Parameters
* degrees (float) - The number of degrees of rotation you want to matrix to apply.

### Return
* [CP_Matrix](Types/#CP_Matrix) - A rotation matrix using the given angle.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Move (0, 0) to the middle of the window first
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);

    // Turn 45 degrees clockwise
    CP_Matrix mat = CP_Matrix_Rotate(45.0f);

    // The rectangle is turned 45 degrees
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_Settings_Translate](Settings/#CP_Settings_Translate)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Matrix_RotateRadians
Creates a rotation [CP_Matrix](Types/#CP_Matrix) using the given angle in radians.

## Function
```C
CP_Matrix CP_Matrix_RotateRadians(float radians);
```

### Parameters
* radians (float) - The rotation angle in radians you want to matrix to apply.

### Return
* [CP_Matrix](Types/#CP_Matrix) - A rotation matrix using the given angle.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Move (0, 0) to the middle of the window first
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);

    // Turn a quarter of the way around: pi / 2 radians, or 90 degrees
    CP_Matrix mat = CP_Matrix_RotateRadians(3.14159265f / 2.0f);

    // The rectangle is turned 90 degrees
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_Matrix_Rotate](Matrix/#CP_Matrix_Rotate)
* [CP_Settings_Translate](Settings/#CP_Settings_Translate)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Matrix_Transpose
Creates a [CP_Matrix](Types/#CP_Matrix) that is the transposition of the given [CP_Matrix](Types/#CP_Matrix).

## Function
```C
CP_Matrix CP_Matrix_Transpose(CP_Matrix original);
```

### Parameters
* original ([CP_Matrix](Types/#CP_Matrix)) - The matrix you want to transpose.

### Return
* [CP_Matrix](Types/#CP_Matrix) - The transposition of the given matrix.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Move (0, 0) to the middle of the window first
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);

    // For a rotation, the transpose turns the other way: this undoes the 30 degree turn
    CP_Matrix turn = CP_Matrix_Rotate(30.0f);
    CP_Matrix mat = CP_Matrix_Multiply(turn, CP_Matrix_Transpose(turn));

    // The rectangle isn't turned at all
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_Matrix_Rotate](Matrix/#CP_Matrix_Rotate)
* [CP_Matrix_Multiply](Matrix/#CP_Matrix_Multiply)
* [CP_Settings_Translate](Settings/#CP_Settings_Translate)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Matrix_Inverse
Creates a [CP_Matrix](Types/#CP_Matrix) that is the inverse of the given [CP_Matrix](Types/#CP_Matrix).

## Function
```C
CP_Matrix CP_Matrix_Inverse(CP_Matrix original);
```

### Parameters
* original ([CP_Matrix](Types/#CP_Matrix)) - The matrix you want to inverse.

### Return
* [CP_Matrix](Types/#CP_Matrix) - The inverse of the given matrix.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Turn by 30 degrees and move to (300, 200)
    CP_Matrix mat = CP_Matrix_Set(0.866f, -0.5f, 300.0f,
                                  0.5f, 0.866f, 200.0f,
                                  0.0f, 0.0f, 1.0f);
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);

    // The inverse undoes it: this circle is drawn at (0, 0) of the window
    CP_Settings_ApplyMatrix(CP_Matrix_Inverse(mat));
    CP_Graphics_DrawCircle(0.0f, 0.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_Matrix_Set](Matrix/#CP_Matrix_Set)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Matrix_Multiply
Creates a new [CP_Matrix](Types/#CP_Matrix) that is the result of multiplying the given matrices.

## Function
```C
CP_Matrix CP_Matrix_Multiply(CP_Matrix a, CP_Matrix b);
```

### Parameters
* a ([CP_Matrix](Types/#CP_Matrix)) - The matrix on the left of the multiplication.
* b ([CP_Matrix](Types/#CP_Matrix)) - The matrix on the right side of the multiplication.

### Return
* [CP_Matrix](Types/#CP_Matrix) - The result of a * b.

## Example
```C
void game_update(void)
{
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // Move (0, 0) to the middle of the window first
    CP_Settings_Translate(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);

    // One matrix that turns by 20 degrees and then doubles the size.
    // The matrix on the right is applied first.
    CP_Matrix mat = CP_Matrix_Multiply(CP_Matrix_Rotate(20.0f), CP_Matrix_Scale(CP_Vector_Set(2.0f, 2.0f)));

    // The rectangle is drawn 200x120, turned 20 degrees
    CP_Settings_ApplyMatrix(mat);
    CP_Graphics_DrawRect(0.0f, 0.0f, 100.0f, 60.0f);
}
```

## Related
* [CP_Matrix](Types/#CP_Matrix)
* [CP_Matrix_Rotate](Matrix/#CP_Matrix_Rotate)
* [CP_Matrix_Scale](Matrix/#CP_Matrix_Scale)
* [CP_Vector_Set](Vector/#CP_Vector_Set)
* [CP_Settings_Translate](Settings/#CP_Settings_Translate)
* [CP_Settings_ApplyMatrix](Settings/#CP_Settings_ApplyMatrix)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
