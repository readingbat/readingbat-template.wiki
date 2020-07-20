# ReadingBatContent Declaration

A [src/main/kotlin/Content.kt](../blob/master/src/main/kotlin/Content.kt) DSL description defines a variable named **content**, 
which is of type `ReadingBatContent`.

The `ReadingBatContent` value is created with a `readingBatContent {}` call.

A `ReadingBatContent` value can have 3 types of 
[LanguageGroup](https://github.com/readingbat/readingbat-template/wiki/LanguageGroup-Declarations) 
declarations: python, java, and kotlin.

## ReadingBatContent Properties:
| Name            | Default                  | Description                                                |
|-----------------|--------------------------|------------------------------------------------------------|
| repo            | `FileSystemSource("./")` | Default source for the challenges                          |
| branchName      | `"master"`               | Default Github branch name for the sources                 |
| cacheChallenges | `!isProduction()`        | Determines if challenges are chanced after being read.     | 
