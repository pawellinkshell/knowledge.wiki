# How to work on development new features

## 1. Working on feature phase
1. Create issue from [Issues](https://github.com/pawellinkshell/knowledge/issues) and labeled by `task`, `story`, `bug`, `enhancement` tag
2. Create branch `feature/issue_X` which should be named same as **issue title**!
3. Clone **feature branch** on a local machine and work on this by committing, into a local and remote repository
4. Run unit tests
5. If a feature is ready, squash whole commits into one using `git rebase`
6. Make **pull-request** on `develop` branch

## 2. Deploying and test on remote [dev] phase 
1. Push `develop` into `heroku` (or `gh-pages`) branch to run CI and deploy the application
2. Fix necessary bugs reported by **Sonar**
3. Fix tests if necessary 
4. If points 7., 8., 9. are reached and CI is passed, close the `feature/issue_X` branch by deleting it in remote repository

## 3. Release on remote [production] phase
1. Bump `pom.xml` or/and `package.json` file for versioning purposes
2. Create/update `CHANGELOG.md` for keeping a light documentation
3. Create a light tag with version `X.X.X`
4. Commit and add new changes by messaging "**Release vX.X.X version** :rocket:"
5. Push changes on `heroku` branch
6. Push `heroku` into `release` branch
7. Check CI for unexpected malfunctions
8. Checkout into `master` branch
9. Rebase `master` from `release` branch
10. Push `release` to `develop` branch
11. **Draft new release** in Github (go to **releases**) to have the full release

