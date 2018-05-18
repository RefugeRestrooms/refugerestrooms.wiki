## Deployment

 This repo is set to automatically deploy to Heroku. Any time there is a merge into develop, the develop branch will be deployed to refugestaging.herokuapp.com. Any time there is a merge into master, the master branch will be released to refugerestrooms.org
 
When making a release, you should do the following:
1. Check the [latest releases on github](https://github.com/RefugeRestrooms/refugerestrooms/releases). 
2. Open a new pull request from develop against master.
3. Label the Pull Request "Release" and Title it "Release x.x.x" where 'x.x.x' is incremented from the most recent release.
4. Pull both develop and master locally; run `git shortlog --grep "Merge pull request #" %{previous release}..HEAD`
5. Copy the result of 4, into the body of the pull request.
6. Open the Pull Request.
7. Once CI has passed, deploy to Heroku Staging.
8. Once verified, merge the pull request and deploy master to Heroku.
9. Go back to [github releases](https://github.com/RefugeRestrooms/refugerestrooms/releases) and create a new release from master, with the new version number. Copy the body of the pull request into the Release Notes.
10. Save the release. 

Note: @mi-wood and @tkwidmer both have heroku privileges, and can do the deploys for you. You can [hit us up on slack.](https://join.slack.com/t/refugelgbt/shared_invite/enQtMzExOTAyMTExMjM3LTk2ZDQzNGFmMzFlY2YyZGI1NTU1YzFhMGFlZTdlNzA2MDlkYTRjNWVkMTVkOTlhZjJmNGFkMzY3NjFhZjgyMzM)
