# ChallengeGroup Declarations

A `ChallengeGroup` is named and created with a `group(name) {}` call. 

A 'ChallengeGroup' has [Challenge](https://github.com/readingbat/readingbat-template/wiki/Challenge-Declarations) declarations. 

## ChallengeGroups Properties:

| Name                 | Default                       | Description                               |
|----------------------|--------------|------------------------------------------------------------|
| packageName          | *Required*   | Languages-specific source for the challenges               |
| description          | `""`         | Group description (supports markdown)                      |
| includeFiles         |              |                                                            |
| includeFilesWithType |              |                                                            |

The `includeFiles` or `includeFilesWithType` properties require a 
[Github personal access token](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line).
