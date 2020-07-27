# ChallengeGroup Objects

A `ChallengeGroup` object is named and created with a `group(name) {}` call in a 
[LanguageGroup](https://github.com/readingbat/readingbat-template/wiki/LanguageGroup-Objects) object. 

The name appears as title for a group of challenges for a particular language. 

A `ChallengeGroup` object declares [Challenge](https://github.com/readingbat/readingbat-template/wiki/Challenge-Objects) objects. 

## ChallengeGroups Properties

| Name                 | Default      | Description                                                                  |
|----------------------|--------------|------------------------------------------------------------------------------|
| packageName          | `""`         | Directory for the challenge sources                                          |
| description          | `""`         | Group description (supports markdown)                                        |
| includeFiles         |              | Include multiple java challenges, that match a filename pattern              |
| includeFilesWithType |              | Include multiple python or kotlin challenges, that match a filename pattern  |

### Description

Group `description` properties can include [markdown](https://www.markdownguide.org/cheat-sheet/).

### includeFiles and includeFilesWithType

* The `includeFiles` and `includeFilesWithType` properties make it easy to include multiple challenges
using a filename patern. Use `includeFiles` with Java challenges and `includeFilesWithType`
with Python and Kotlin challenges.

To include all java challenges in a package that start with **array\***, use:
```kotlin
group("Group 1") {
  packageName = "group1"
  includeFiles = "array*.java"
}
```

To include all python challenges in a package that start with **slice\***, use:
```kotlin
group("Group 1") {
  packageName = "group1"
  // All challenges must have the same return type, which in this case is StringType
  includeFilesWithType = "slice*.py" returns StringType   
}
```

* Valid return type values are:
*BooleanType*, *IntType*, *StringType*, *BooleanArrayType*, 
*IntArrayType*, *StringArrayType*, *BooleanListType*,
*IntListType*, *StringListType*.

* The `includeFiles` or `includeFilesWithType` properties require a 
[Github personal access token](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line) 
when used with a `GitHubRepo` object.