# What’s New in Tesler 3.0.0

## Key updates

### Debug mode
![Alt Text](https://media.giphy.com/media/vFKqnCdLPNOKc/giphy.gif)

During local development one can now determine widget name (and other technical meta identifiers) with a few clicks. Determine wigdet you see on the screen and find it in your ide in a few seconds

### Hot-reload meta
![Alt Text](https://media.giphy.com/media/vFKqnCdLPNOKc/giphy.gif)

During local development one can now change meta files in IDE and view changes in browser in a few seconds without app restart/rebuild. It is recommended to be used only with local db.

### Tester-starter-parent
![Alt Text](https://media.giphy.com/media/vFKqnCdLPNOKc/giphy.gif)

We introduce tester-starter-parent. Its parent is spring-boot-starter-parent, so you get all benefits of spring-boot-starter-parent now.

_When one generates project with https://start.spring.io/ , then spring-boot-starter-parent is used to ease dependency management. Lots of libreries are already tested and we've got their compatile versions listed in spring-boot-starter-parent. No jar hell problems, easy upgrade to new spring version and so on._ 

### Enums
![Alt Text](https://media.giphy.com/media/vFKqnCdLPNOKc/giphy.gif)

Enums are now supported as first class citizens in Tesler. One should consider enums as a strongly typed alternative to LOV's. What does "strongly typed" mean for developer? Compiler now helps you to make less mistakes, IDE helps you with autocompletion and highlighting problems before compilation, no liquibase/csv cahnges needed to add/edit enum, and so on and so on.

_We now recommend you to use LOVs only if you are absolutly sure, that you will need the ability to change dictionary directly in production. Always use enums now, if your java business logic uses dictionary (e.g. you cannot change dictionary in production - it will break your logic). In all other cases we suggest you to use enums too_



### Springboot 2.5.1

We ~~do not want to be legacy~~ upgrated springboot to 2.5.1. 

### Other changes
See change log (TODO>>add link)

***
