# LanguageGroup Declarations

A `LanguageGroup` is created with: `python {}`, `java {}`, or `kotlin {}` calls.

A `LanguageGroup` has `ChallengeGroup` declarations. 

## LanguageGroup Properties
| Name            | Default                       | Description                                                |
|-----------------|-------------------------------|------------------------------------------------------------|
| repo            | ReadingBatContent.repo        | Languages-specific source for the challenges    |
| branchName      | ReadingBatContent.branchName  | Languages-specific Github branch name for the sources |
| srcPath         | See below                     |

## LanguageGroup srcPath Defaults

| Language | Default srcPath    |
|----------|---------------------|
| python   | `"python"`          |
| java     | `"src/main/java"`   |
| kotlin   | `"src/main/kotlin"` |
