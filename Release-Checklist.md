## On Local machine:
### Pre-release operations:
- [ ] Checkout into `develop` branch
- [ ] Invoke command build with tests and static code analysis, to be ensured that everything is ok
- [ ] Fix all tests
- [ ] Fix all bugs, vulnerability, security issues 
- [ ] Fix code smells as much as you can
- [ ] Test application using regression invoking start command for local Heroku, to minimize remote malfunction
- [ ] Test application by deploying application at remote Heroku
- [ ] Make `GO/NO GO` decision

### Release operations:
- [ ] Checkout into release branch (`heroku` or `gh-pages`)
- [ ] Update `README.md` in context of technical usages
- [ ] Update `CHANGELOG.md` for creating Release notes
- [ ] Bump version in `pom.xml` or `package.json`
  * **pom.xml**
    * `mvn build-helper:parse-version versions:set -DnewVersion=${parsedVersion.majorVersion}.${parsedVersion.minorVersion}.${parsedV
ersion.nextIncrementalVersion} versions:commit
`
  * **package.json**
    * NOT_YET_KNOW
- [ ] Add production `url` for `pom.xml` or `package.json`
- [ ] Commit whole things
- [ ] Add git tag same like in bumped version
- [ ] Rebase releasing branch with `develop`
- [ ] Push changes into github

### Post-release operations:
