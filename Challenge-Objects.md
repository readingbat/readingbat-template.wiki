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

* Python and Kotlin challenges require a `returnType` value. 
The `returnType` value is inferred at runtime for Java challenges.

* Valid types for `returnType` are:
*BooleanType*, *IntType*, *StringType*, *BooleanArrayType*, 
*IntArrayType*, *StringArrayType*, *BooleanListType*,
*IntListType*, *StringListType*.


Additional notes:

* A complete challenge filename is `ChallengeGroup.packageName`/`Challenge.fileName` 

* Challenge descriptions can be embedded in the code with comments or specified in the 
[Content.kt]((../blob/master/src/main/kotlin/ContentServer.kt) 
file.



