# Challenge Objects

A `Challenge` object is named and created with a `challenge(name) {}` call in a 
[ChallengeGroup](https://github.com/readingbat/readingbat-template/wiki/ChallengeGroup-Objects) object. 

The *name* value is displayed as an element in the group of challenges.

A `Challenge` object maps to a program in the filesystem or in a git repo.  The name of the `Challenge` object
is the default value for the program filename.

| Name           | Default                          | Description                                                |
|----------------|----------------------------------|------------------------------------------------------------|
| fileName       | name in `challenge(name) {}`     | Languages-specific source for the challenges               |
| description    | `""`                             | Challenge description (supports markdown)                  |
| returnType     | *Required* for python and kotlin | Challenge return type                                      |
| codingBatEquiv | `""`                             | ID of a CodingBat equivalent                               |


## Return Types

* Java Challenges do not require a `returnType` property value because they are inferred at runtime.

* Python and Kotlin challenges require a `returnType` property value. 

* Valid return type values are:
*BooleanType*, *IntType*, *StringType*, *BooleanArrayType*, 
*IntArrayType*, *StringArrayType*, *BooleanListType*,
*IntListType*, *StringListType*.


## Additional Notes

* A complete challenge filename is `ChallengeGroup.packageName`/`Challenge.fileName` 

* Challenge descriptions can be embedded in the code with comments or specified as part
of the `Challenge` object.



