# ChallengeGroup Objects

A `ChallengeGroup` object is named and created with a `group(name) {}` call in a 
[LanguageGroup](https://github.com/readingbat/readingbat-template/wiki/LanguageGroup-Objects) object. 

The name appears as title for a group of challenges for a particular language. 

A `ChallengeGroup` object declares [Challenge](https://github.com/readingbat/readingbat-template/wiki/Challenge-Declarations) objects. 

## ChallengeGroups Properties:

| Name                 | Default                       | Description                               |
|----------------------|--------------|------------------------------------------------------------|
| packageName          | `""`         | Languages-specific source for the challenges               |
| description          | `""`         | Group description (supports markdown)                      |
| includeFiles         |              |                                                            |
| includeFilesWithType |              |                                                            |

The `includeFiles` or `includeFilesWithType` properties require a 
[Github personal access token](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line).
