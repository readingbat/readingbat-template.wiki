# LanguageGroup Objects

A `LanguageGroup`object is created with: `python {}`, `java {}`, or `kotlin {}` calls in a 
[ReadingBatContent](https://github.com/readingbat/readingbat-template/wiki/ReadingBatContent-Objects) object.

A `LanguageGroup` object contains 
[ChallengeGroup](https://github.com/readingbat/readingbat-template/wiki/ChallengeGroup-Objects) objects. 

## LanguageGroup Properties
| Name            | Default                       | Description                                                |
|-----------------|-------------------------------|------------------------------------------------------------|
| repo            | ReadingBatContent.repo        | Languages-specific source for the challenges               |
| branchName      | ReadingBatContent.branchName  | Languages-specific Github branch name for the sources      |
| srcPath         | See below                     | Path of the challenge content code                         |                                

## LanguageGroup srcPath Defaults

| Language | Default srcPath    |
|----------|---------------------|
| python   | `"python"`          |
| java     | `"src/main/java"`   |
| kotlin   | `"src/main/kotlin"` |
