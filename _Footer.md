# What’s New in Tesler 3.0.0

## Key updates

### Debug mode ([video](https://youtu.be/bzsUp7qs9-M))
![Alt Text](https://media.giphy.com/media/dtoGFqyJbNpVrt6wK1/giphy.gif)

During local development one can now determine widget name (and other technical meta identifiers) with a few clicks. Determine wigdet you see on the screen and find it in your ide in a few seconds

### Hot-reload meta ([video](https://youtu.be/wI6otR_BV8s))
![Alt Text](https://media.giphy.com/media/4AUgQkFbLYMBfbjvvL/giphy.gif)

During local development one can now change meta files in IDE and view changes in browser in a few seconds without app restart/rebuild. It is recommended to be used only with local db.

### Tester-starter-parent
![Alt Text](https://media.giphy.com/media/LD21C2MdCqjDZjESy9/giphy.gif)

We introduce tester-starter-parent. Its parent is spring-boot-starter-parent, so you get all benefits of spring-boot-starter-parent now.

_When one generates project with https://start.spring.io/ , then spring-boot-starter-parent is used to ease dependency management. Lots of libreries are already tested and we've got their compatible versions listed in spring-boot-starter-parent. No jar hell problems, easy upgrade to new spring version and so on._ 

### Enums ([video](https://www.youtube.com/watch?v=X9ho71R-E2A))
![Alt Text](https://media.giphy.com/media/hiIqP3NBWHTE7RahBq/giphy.gif)

Enums are now first class citizens in Tesler. One should consider enums as a strongly typed alternative to LOV's. What does "strongly typed" mean for developer? Compiler now helps you to make less mistakes, IDE helps you with autocompletion and highlighting problems before compilation, no liquibase/csv changes needed to add/edit enum, and so on and so on.

_We now recommend you to use LOVs only if you are absolutely sure, that you will need the ability to change dictionary directly in production. Always use enums now, if your java business logic uses dictionary (e.g. you cannot change dictionary in production - it will break your logic). In all other cases we suggest you to use enums too_

### Archetype simple start
![Alt Text](https://media.giphy.com/media/vFKqnCdLPNOKc/giphy.gif)

Just generate project from archetype `mvn archetype:generate -DarchetypeGroupId='io.tesler' -DarchetypeArtifactId='tesler-simple-archetype' -DarchetypeVersion='3.0.2' -DgroupId='groupId1' -DartifactId='artifactId1' -Dversion='1.0.0'` and run 3 commands from readme.md. That is all. App is ready! 

_We included docker-compose file with all needed infrustructure (keycloack, postgress). So you do not need to pre-install or configure anything now-_ 

### Archetype and your favorite IDE ([video](https://youtu.be/Ti5_JMxzKu8))
![Alt Text](https://media.giphy.com/media/daQ3uSfUfaYw4Lb4mD/giphy.gif) 

We refactored archetype to support rebuild and start backend directly with IDE

_Previously we suggested to build and start app during local development with maven. But for most cases it is much fuster to build/start app with IDE (for example IntellJ IDEA "knows" what files developer has changed and can incrementally recompile only them. That is extreemly faster in huge projects)_


### Springboot 2.5.1

We ~~do not want to be legacy~~ upgrated springboot to 2.5.1. 

### Other changes
See change log (TODO>>add link)

***
