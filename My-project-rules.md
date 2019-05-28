# Project rules
## Philosophy
1. Is passing [Joel Test](https://www.joelonsoftware.com/2000/08/09/the-joel-test-12-steps-to-better-code/)
2. Is passing [Twelve-Factor App](https://12factor.net/) 
3. Is passing [Occam's razor](https://en.wikipedia.org/wiki/Occam%27s_razor)
4. Is passing [SMART criteria](https://en.wikipedia.org/wiki/SMART_criteria)

## Maintenance
1. Using [git flow](https://danielkummer.github.io/git-flow-cheatsheet/)
2. Using [git rebase golden rule](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
3. [To the cloud](https://www.heroku.com/)
4. Development tasks based on [gitmoji](https://gitmoji.carloscuesta.me)
5. Versioning with [SemVer](https://semver.org/)

## Methodology
1. [Mikado method](http://www.methodsandtools.com/archive/mikado.php)
2. [MoSCoW method](https://en.wikipedia.org/wiki/MoSCoW_method)

## OOP
1. Encapsulate
2. Abstract
3. Polymorphism
4. Inheritance
5. S.O.L.I.D.
6. GRASP
7. DRY
8. Composition over Inheritance
9. Programming for interface not implementation
10. High cohesion
11. Loose coupling
12. YAGNI
13. KISS
14. Principle of least astonishment
15. Law of Demeter
16. Holywood Principle
17. Convention over configuration
18. Boy Scout Ruler
19. Minimize upfront design
20. Don't reinvent the wheel
21. SLAP (Single Level of Abstraction)
22. Keep separation of concerns
23. Object Calisthenics

    1. Only One Level Of Indentation Per Method
    2. Don’t Use The ELSE Keyword
    3. Wrap All Primitives And Strings
    4. First Class Collections
    5. One Dot Per Line
    6. Don’t Abbreviate
    7. Keep All Entities Small
    8. No Classes With More Than Two Instance Variables
    9. No Getters/Setters/Properties (a'ka "Tell, don't ask")

24. Principles of Package Cohesion
    
    1. REP - Release Reuse Equivalency Principle
    2. CCP - Common Closure Principle
    3. CRP - Common Reuse Principle

25. Principles of Package Coupling
    
    1. ADP - Acycic Dependencies Principle
    2. SDP - Stable-Dependencies Principle
    3. SAP - Stable-Abstractions Principle

26. DbC - Design by Contract

## Technical concepts
1. Eliminate `NullPointerExceptions` (NPEs) in your Java code by adding `@Nullable` annotations in your code wherever a field, method parameter, or return value may be `null`
2. Use Lombok annotations to improve fast coding