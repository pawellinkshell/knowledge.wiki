# How to work on development

## Working on feature phase
1. Create issue from [Issues](https://github.com/pawellinkshell/knowledge/issues) and labeled by `task`, `story`, `bug`, `enhancement` tag
2. Create branch `feature/issue_X` which should be named same as **issue title**!
3. Clone **feature branch** on a local machine and work on this by committing, into a local and remote repository
4. Run unit tests
5. If a feature is ready, squash whole commits into one using `git rebase`
6. Make **pull-request** on `develop` branch

## Deploying and test on remote [dev] phase 
7. Push `develop` into `heroku` (or `gh-pages`) branch to run CI and deploy the application
8. Fix necessary bugs reported by **Sonar**
9. Fix tests if necessary 
10. If points 7., 8., 9. are reached and CI is passed, close the `feature/issue_X` branch by deleting it in remote repository

## Release on remote [production] phase
11. Bump `pom.xml` or/and `package.json` file for versioning purposes
12. Create/update `CHANGELOG.md` for keeping a light documentation
13. Commit and add new changes by messaging "Release vX.X.X version :rocket:"
14. Push changes on `heroku` branch
15. Push `heroku` into `release` branch
16. Check CI for unexpected malfunctions
17. Checkout into `master` branch
18. Rebase `master` from `release` branch
19. Push `release` to `develop` branch

