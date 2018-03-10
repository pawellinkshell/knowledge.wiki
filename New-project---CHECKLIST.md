- [ ] Create repository on Github
  - [ ] Create `heroku`(for Java based apps)  or `gh-pages` (for assets based apps/sites) branch - for automatical deploy purposes
  - [ ] Block `git push master` set restrictions for it on Github. Promote **Pull-request** policy
- [ ] Create `README.md`
  - [ ] `License` is added and badge URL is proper?
  - [ ] `Code of conduct` is added and badge URL is proper?
  - [ ] URL for `Contribute ME` badge is proper?
  - [ ] URL for `Release ME` badge is proper?
- [ ] Create MVN module choosing from:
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

- [ ] Copy `pom.xml` from template and change _CHANGE_ME_ placeholders
- [ ] **[OPTIONAL]** If is a **Webapp** module update `web.xml` file. Be carefull to not change packaging from `war `to `jar` in `pom.xml`
- [ ] Put `intellij-java-google-style.xml` into `%USERPROFILE%\.IntelliJIdea\config\codestyles`
- [ ] Set google code style in IntelliJ `Settings -> Code Style -> Scheme -> GoogleStyle`
- [ ] Add `.gitignore` file with project specific rules