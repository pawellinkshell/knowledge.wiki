## On Github:
- [ ] Create repository on Github
  - [ ] Create `heroku`(for Java based apps)  or `gh-pages` (for assets based apps/sites) branch - for automatical deploy purposes
  - [ ] Create `release` and `develop` branches
  - [ ] For `master` branch in **Settings -> Branches** set:
    * Protect this branch
    * Require status checks to pass before merging
    * Require branches to be up to date before merging
    * continuous-integration/travis-ci
  - [ ] For `release` branch in **Settings -> Branches** set:
    * Protect this branch
    * Require status checks to pass before merging
    * Require branches to be up to date before merging
    * continuous-integration/travis-ci
  - [ ] For `heroku` branch in **Settings -> Branches** set:
    * Protect this branch
    * Require status checks to pass before merging
    * continuous-integration/travis-ci
  - [ ] For `develop` branch in **Settings -> Branches** set:
    * Protect this branch
    * Require pull request reviews before merging
    * Require status checks to pass before merging
    * Require branches to be up to date before merging
    * continuous-integration/travis-ci
- [ ] Create `README.md`
  - [ ] `License` is added and badge URL is proper?
  - [ ] `Code of conduct` is added and badge URL is proper?
  - [ ] URL for `Contribute ME` badge is proper?
  - [ ] URL for `Release ME` badge is proper?
- [ ] Create `WORKLOG.md` from template file for keeping tracking time

## On Travis-CI:
- [ ] Click on **Sync account** button to fetch repository data
- [ ] Switch-on our public repository on which we are working for CI purposes
- [ ] Click on **More options -> Settings** and switch-off **Build pushed pull requests**

## On CodeClimate:
- [ ] Go to the project `Settings` -> `Plugins` and check follow plugins:
* Checkstyle
* CSSLint
* ESLint
* Node Security Project
* PMD
* ShellCheck
* StyleLint
- [ ] Go to the project `Settings` -> `Exclude patterns` and paste follow snipet:
```
config/
db/
dist/
features/
**/node_modules/
script/
**/spec/
**/test/
**/tests/
Tests/
**/vendor/
**/*_test.go
**/*.d.ts
.mvn/
mvnw
mvnw.cmd
```
## On Codacy:
- [ ] Go to the project `Code patterns` and switch on available code patterns for analysis
- [ ] Go to the project `Settings` -> `Ignored Files` and select follow directories
```
.mvn
```

## On Heroku:
- [ ] Create new pipeline for new project naming as `pl-pawel-linkshell-_PROJECT_NAME_`
### Production purposes
- [ ] Add new application named as `prod-pl-plinkshell-_PROJECT_NAME_`
- [ ] Set autodeploy with CI checkbox for `prod-pl-plinkshell-_PROJECT_NAME_` app using `release` branch
### Development purposes
- [ ] Add new application named as `dev-pl-plinkshell-_PROJECT_NAME_`
- [ ] Set autodeploy with CI checkbox for `dev-pl-plinkshell-_PROJECT_NAME_` app using `heroku` branch
- [ ] Click on `Move app to development`


## On local machine:

### To start
- [ ] Clone repository from **Github.com** into `workspace\YOUR_PROJECT`
- [ ] Copy `pom.xml` from template and change _CHANGE_ME_ placeholders. This is super/parent pom.xml, which will have information about module and its sub `pom.xml` files
- [ ] Create new module by creating folder
- [ ] In already created folder, next is create MVN module choosing from:
* **Normal** module 
 
  * `mvn archetype:generate -DartifactId=_APP_NAME_ -DgroupId=pl.pawellinkshell -Dpackage=pl.pawellinkshell -Dversion=0.1.0 -DarchetypeVersion=1.1 -DinteractiveMode=false`
  * `mvn -N io.takari:maven:wrapper`

* **Webapp** module

  * `mvn archetype:generate -DartifactId=_APP_NAME_ -DgroupId=pl.pawellinkshell -Dpackage=pl.pawellinkshell -Dversion=0.1.0 -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=1.0 -DinteractiveMode=false`
  * `mvn -N io.takari:maven:wrapper`

* **SpringBoot** module

  * Create SpringBoot application from:
    * https://start.spring.io/
    * Or through your IDE (e.g. IntelliJ)


- [ ] **[OPTIONAL]** If is a **Webapp** module update `web.xml` file. Be carefull to not change packaging from `war `to `jar` in `pom.xml`

- [ ] Every new module, should be separated and added to super/parent `pom.xml` file
### For IDE purposes:
- [ ] Put `intellij-java-google-style.xml` from `knowledge` repository into `%USERPROFILE%\.IntelliJIdea\config\codestyles`
- [ ] Set google code style in IntelliJ `Settings -> Code Style -> Scheme -> GoogleStyle`

### For GIT purposes:
- [ ] Add `.gitignore` file with project specific rules

### For deploy purposes:
- [ ] Add `.env` file with `KEY=VALUE` input for **Heroku**
- [ ] Add `Procfile` file for deploy on **Heroku**

### For maintenance purposes:
- [ ] Add `CHANGELOG.md` file for release purposes

### For CI purposes:
- [ ] Add `travis.yml` file from templates to pass contract on Travis-CI
- [ ] Call `travis encrypt YOUR_PRIVATE_TOKEN_CREATED_ON_SONAR_CLOUD` to generate secure token and paste into `travis.yml`

### For static code analysis purposes:
- [ ] Get `PMDPlugin` plugin for IntelliJ
- [ ] Get `Findbugs-IDEA` plugin for IntelliJ
- [ ] Add `fb-contrib` and `Find Security Bugs` plugins for **Findbugs-IDEA**