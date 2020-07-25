# ChallengeGroup Objects

A `ChallengeGroup` object is named and created with a `group(name) {}` call in a 
[LanguageGroup](https://github.com/readingbat/readingbat-template/wiki/LanguageGroup-Objects) object. 

The name appears as title for a group of challenges for a particular language. 

A `ChallengeGroup` object declares [Challenge](https://github.com/readingbat/readingbat-template/wiki/Challenge-Objects) objects. 

## ChallengeGroups Properties

| Name                 | Default                       | Description                               |
|----------------------|--------------|------------------------------------------------------------|
| packageName          | `""`         | Languages-specific source for the challenges               |
| description          | `""`         | Group description (supports markdown)                      |
| includeFiles         |              | Include multiple java challenges, that match a filename pattern |
| includeFilesWithType |              | Include multiple python or kotlin challenges, that match a filename pattern  |

The `includeFiles` and `includeFilesWithType` properties make it easy to include multiple challenges
with a filename patern. Use `includeFiles` with Java challenges and `includeFilesWithType`
with Python and Kotlin challenges.

To include all python challenges in a package that start with *slice\*. They must all return the same type, which
in this case is *StringType*, use:
```kotlin
group("Group 1") {
  packageName = "group1"
  includeFilesWithType = "slice*.py" returns StringType
}
```


To include all java challenges in a package that start with *array\*, use:
```kotlin
group("Group 1") {
  packageName = "group1"
  includeFiles = "array*.java"
}
```
