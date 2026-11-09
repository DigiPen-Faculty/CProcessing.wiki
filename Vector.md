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
    CP_Vector random_v = CP_Vector_Set(CP_Random_RangeFloat(0, 50), CP_Random_RangeFloat(0, 50));
}
```

## Related
* [CP_Vector](Types/#CP_Vector)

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
void game_update(void)
{
  CP_Vector zero_v = CP_Vector_Zero();
}

```

## Related
* [CP_Vector](Types/#CP_Vector)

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
    CP_Vector random_v = CP_Vector_Set(CP_Random_RangeFloat(0, 50), CP_Random_RangeFloat(0, 50));
    CP_Vector negated_v = CP_Vector_Negate(random_v);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)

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
void game_update(void)
{
    CP_Vector vec_a = CP_Vector_Set(1, 1);
    CP_Vector vec_b = CP_Vector_Set(-1, 6);
    CP_Vector sum_v = CP_Vector_Add(vec_a, vec_b);  // Returns a vector with values (0, 7)
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)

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
    CP_Vector vec_a = CP_Vector_Set(1, 1);
    CP_Vector vec_b = CP_Vector_Set(-1, 6);
    CP_Vector sum_v = CP_Vector_Subtract(vec_a, vec_b);  // Returns a vector with values (2, -5)
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)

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
    CP_Vector vec_a = CP_Vector_Set(1, 1);
    CP_Vector sum_v = CP_Vector_Scale(vec_a, 4);  // Returns a vector with values (4, 4)
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)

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
    CP_Vector vec_a = CP_Vector_Set(3, 4);
    CP_Vector norm_v = CP_Vector_Normalize(vec_a);  // Returns a vector with values (.6, .8)
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)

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
    CP_Vector vec_a = CP_Vector_Set(3, 4);
    CP_Matrix matrix_a = CP_Matrix_Translate(CP_Vector_Set(10, 6));
    CP_Vector norm_v = CP_Vector_MatrixMultiply(matrix_a, vec_a);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)
* [CP_Matrix_Translate](Matrix/#CP_Matrix_Translate)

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
    CP_Vector vec_a = CP_Vector_Set(3, 4);
    float vec_length = CP_Vector_Length(vec_a); // returns 5
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)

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
    CP_Vector vec_a = CP_Vector_Set(3, 4);
    CP_Vector vec_b = CP_Vector_Set(0, 0);
    float dist = CP_Vector_Distance(vec_a, vec_b); // returns 5
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)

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
    CP_Vector vec_a = CP_Vector_Set(1, 0);
    CP_Vector vec_b = CP_Vector_Set(0, 1);
    float dist = CP_Vector_DotProduct(vec_a, vec_b); // returns 0 since a and b are perpendicular
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)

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
    CP_Vector vec_a = CP_Vector_Set(1, 0);
    CP_Vector vec_b = CP_Vector_Set(0, 1);
    float crossPLength = CP_Vector_CrossProduct(vec_a, vec_b); // returns 1 since a x b = (0, 0, 1)
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)

# CP_Vector_Angle
Calculates the angle between two given [CP_Vectors](Types/#CP_Vector).  The result is always the positive acute angle in degrees.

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
    CP_Vector vec_a = CP_Vector_Set(1, 0);
    CP_Vector vec_b = CP_Vector_Set(0, 1);
    float angleBetween = CP_Vector_Angle(vec_a, vec_b); // returns 90
    float biggerAngleBetween = 360 - angleBetween ; // results in 270, which is the bigger angle between
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)
* [CP_Vector_AngleCW](#CP_Vector_AngleCW)
* [CP_Vector_AngleCCW](#CP_Vector_AngleCCW)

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
    // draw a 100x50 rectangle rotated by our calculated angle, angleBetween
    CP_Graphics_DrawRectAdvanced(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 100.0f, 50.0f, angleBetween);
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
    // draw a 100x50 rectangle rotated by our calculated angle, angleBetween
    CP_Graphics_DrawRectAdvanced(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 100.0f, 50.0f, angleBetween);
}
```

## Related
* [CP_Vector](Types/#CP_Vector)
* [CP_Vector_Set](#CP_Vector_Set)
* [CP_Vector_Angle](#CP_Vector_Angle)
* [CP_Vector_AngleCW](#CP_Vector_AngleCW)
