# GitHub Tips

* ReadingBat content is read from GitHub via HTTP requests on text files. There is sometimes a delay of up to a minute between when a 
file is pushed to GitHub and the changes being reflected in the HTTP API results. Thus, give pushes of Content.kt and challenge code 
a chance to percolate through GitHub's backend. 
  
* The `includeFiles` or `includeFilesWithType` [ChallengeGroup](https://github.com/readingbat/readingbat-template/wiki/ChallengeGroup-Objects)
properties require a 
[Github personal access token](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line) 
when used in conjunction with a `GitHubRepo` object.