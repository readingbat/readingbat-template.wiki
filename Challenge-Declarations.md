# Challenge Declarations

A `Challenge` is named and created with a `challenge(name) {}` call. 

| Name           | Default                          | Description                                                |
|----------------|----------------------------------|------------------------------------------------------------|
| fileName       | *Required*                       | Languages-specific source for the challenges               |
| description    | `""`                             | Challenge description (supports markdown)                  |
| returnType     | *Required* for python and kotlin | Challenge return type                                      |
| codingBatEquiv | `""`                             | ID of a CodingBat equivalent                               |


Additional notes:

1) Python and Kotlin challenges require a `returnType` value. 
The `returnType` value is inferred at runtime for Java challenges.

2) Valid types for `returnType` include:
*BooleanType*, *IntType*, *StringType*, *BooleanArrayType*, 
*IntArrayType*, *StringArrayType*, *BooleanListType*,
*IntListType*, *StringListType*.
