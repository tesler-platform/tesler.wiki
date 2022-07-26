# What’s New in  [Tesler Helper 1.1](https://plugins.jetbrains.com/plugin/19523-tesler-helper/versions/stable/200130) plugin for IntelliJ Idea

## Key updates

### New view.json inlay widget information 
<img src="https://plugins.jetbrains.com/files/19523/screenshot_e8a3f68f-73fe-4611-bf0f-fd0a30a2ac1e" height="300"></img>
### New screen.json inlay view information
<img src="https://plugins.jetbrains.com/files/19523/screenshot_40194e26-63f8-41bd-ac48-7d93f50f6957" height="300"></img>
### New sql widget bc , fields autocompletion, glutter icon, inspection and quick-fix
<img src="https://plugins.jetbrains.com/files/19523/screenshot_ba8d5fe9-7644-4563-bb9b-1e4d62074100" height="300"></img>
### New inspection: view url correctness
<img src="https://plugins.jetbrains.com/files/19523/screenshot_64202ec0-41e4-4822-ae1c-993124fdc939" height="300"></img>
### New inspections: 
widget layout field key not defined or hidden in fields, view is never used, widget is never used, view has duplicate widgetName, widget field key duplicate
### Improvement: 
popupBc widget is created with quick-fix, if no existing widget can be found
### Improvement: 
Improved performance, when inspections are started for the whole project
### Improvement: 
widget, view and screen names with whitespaces are supported
### Fix: 
concurrency problems, when multiple ides are opened
### Fix: 
"picklist bc to popup widget" inspection is now triggered only for fields with type "picklist"


# We introduce [Tesler Helper 1.0](https://plugins.jetbrains.com/plugin/19523-tesler-helper) plugin for IntelliJ Idea!
## Navigation, autocompletion

### .widget.json bc glutter icon, autocomplete, inspection, navigation to java code and quick-fix
<img src="https://plugins.jetbrains.com/files/19523/screenshot_ce8b177c-1ae1-47bf-a102-cf8157348e67" height="300"></img>
### .widget.json fields key glutter icon, autocomplete, inspection, navigation to java dto and quick-fix
<img src="https://plugins.jetbrains.com/files/19523/screenshot_79923999-c7af-4fa6-a235-3a4294dbde2c" height="300"></img>
### bc enum  glutter icon or ctl-click navigation to usages in .widget.json files
<img src="https://plugins.jetbrains.com/files/19523/screenshot_5a2b86b5-52c8-43b4-ae61-0b3f9bb3b79c" height="300"></img>
### dto fields glutter icon navigation to usages in .widget.json files
<img src="https://plugins.jetbrains.com/files/19523/screenshot_84c2d50b-02a1-498d-8f5c-fa6bc78c80df" height="300"></img>
### .widget.json ctl-click on name for navigation to usages in .view.json files
<img src="https://plugins.jetbrains.com/files/19523/screenshot_59dd3f31-b1a9-49d7-8166-55e2b7150342" height="300"></img>
### .view.json glutter icon or ctl-click on wigdetName navigation to usages in widget.json files
<img src="https://plugins.jetbrains.com/files/19523/screenshot_d92fa9d4-df6b-4a37-89a0-bf4ef90ba4b9" height="300"></img>
### .screen.json glutter icon or ctl-click on viewName navigation to usages in view.json files
<img src="https://plugins.jetbrains.com/files/19523/screenshot_a77e23ee-e31d-415e-806d-1891588639a5" height="300"></img>

## Additional inspections
### .widget.json inspection for case, when non-hidden filed is added in fields tag, but not added to layout. quick-fix - auto add to layout
<img src="https://plugins.jetbrains.com/files/19523/screenshot_372d7f69-80df-45cb-9cd0-d8fde87ea8d5" height="300"></img>
### .widget.json inspection for case, when name tag + '.widget.json' and widget file name are not equal. Quick-fix - rename file
<img src="https://plugins.jetbrains.com/files/19523/screenshot_15ad6a7f-4ac0-4df1-a1d2-367d9c4e7617" height="300"></img>
### .view.json inspection for case, when name tag + '.view.json' and view file name are not equal. Quick-fix - rename file
<img src="https://plugins.jetbrains.com/files/19523/screenshot_f0bd2548-fc2c-4815-b6b8-354d84e6b2ee" height="300"></img>
### .screen.json inspection for case, when name tag + '.screen.json' and screen file name are not equal. Quick-fix - rename file
<img src="https://plugins.jetbrains.com/files/19523/screenshot_e5cbd5bd-1b6b-448c-8036-bbe4b7e62419" height="300"></img>

## Picklist
### .widget.json field of type "pickList" support - PopupBcName autocomplete, navigation, inspection and quick-fix 
<img src="https://user-images.githubusercontent.com/22010556/179177817-1fed392c-1422-4961-bf50-4fed06a5c9ad.png" height="300"></img>
### .widget.json field of type "pickList" support - pickMap left side autocomplete, navigation, inspection and quick-fix 
<img src="https://plugins.jetbrains.com/files/19523/screenshot_24e85092-bd49-4fa6-bc9a-761270208770" height="300"></img>
### .widget.json field of type "pickList" support - pickMap right side autocomplete, navigation, inspection and quick-fix 
<img src="https://plugins.jetbrains.com/files/19523/screenshot_33b0f578-b371-4d12-9ffa-193c71b3c6c2" height="300"></img>
### .widget.json field of type "pickList" support - PopupBcNameglutter icon to navigate to widget of this bc that will be open in UI (e.g. widget on same view as main widget view). 
<img src="https://plugins.jetbrains.com/files/19523/screenshot_6a83c86d-64e8-4fad-bc6f-364ad2a3aa4c" height="300"></img>
### .widget.json field of type "pickList" support - inspection to check if PopupBcName widget is not added to main widget view
<img src="https://plugins.jetbrains.com/files/19523/screenshot_b59a9751-dfdf-45fa-b827-302f8b4ad7aa" height="300"></img>

# What’s New in Tesler 3.0.3

## Key updates

### (Draft) simplified views to roles mapping ([video](https://youtu.be/AG3TiJnOj9I))
![Alt Text](https://media.giphy.com/media/r69hQGhk3bsotMKjkk/giphy.gif?cid=790b76111961f9c484479c82876061e22ec60015d4238d34&rid=giphy.gif&ct=g)

Previously you needed to fill the responsibilities table with liquibase. It was a rather complicated RESPONSIBILITIES.sql file.
Now we introduce tesler.meta.view-allowed-roles-enabled = true property, that switch tesler to auto-loading data in responsibilities table based on new "rolesAllowed": [] tag in .view.json file. [source code](https://github.com/tesler-platform/tesler-demo/tree/main)

### commonScreens.json

Now commonScreens.json can be deleted from your project if you do not use it. Fill free to make your codebase cleaner =)

### Simplified demo project structure ([video](https://www.youtube.com/watch?v=Dyw8yCQOW8w))
![Alt Text](https://media.giphy.com/media/oOvJL90nZ2kwA1F7iA/giphy.gif?cid=790b7611a5e8afa59309cdd8900a7f2d003e053b43fc38f8&rid=giphy.gif&ct=g)

We introduce a simplified "classic" project structure in our demo [source code](https://github.com/tesler-platform/tesler-demo/tree/main)

### Spring Data Jpa repository example of usage with Tesler ([video](https://youtu.be/56clsbAaEcE))
![Alt Text](https://media.giphy.com/media/83PuTZbIbFhMdeTIbB/giphy.gif?cid=790b761121be311c9219d29343e340f8494e74c0c96bfa4a&rid=giphy.gif&ct=g)

We provided an example of using "spring data jpa" repository instead of tesler baseDao/jpaDao [source code](https://github.com/tesler-platform/tesler-demo/tree/main)

### Simplified tesler data model ([video](https://youtu.be/DKtQBm-c0UM))
![Alt Text](https://media.giphy.com/media/is7TL9vA63ejVrNZBl/giphy.gif?cid=790b761137ab812706e61a6eb4b6e4b69cd3ffae19fa2961&rid=giphy.gif&ct=g)

Total number of db tables in tesler decreased by ~50% (from 64 to 34)!

### Tesler archetype replaced with tesler-demo 

In this release we temporarily replace tesler archetype with tesler-demo. In future releases tesler-demo is going to be converted back to tesler archetype [source code](https://github.com/tesler-platform/tesler-demo/tree/main)

### Other changes
See [CHANGELOG](https://github.com/tesler-platform/tesler/blob/master/CHANGELOG.md)

# What’s New in Tesler 3.0.0-3.0.2

## Key updates

### Debug mode ([video](https://youtu.be/bzsUp7qs9-M))
![Alt Text](https://media.giphy.com/media/dtoGFqyJbNpVrt6wK1/giphy.gif)

During local development, one can now determine any widget name with a few clicks. Determine the widget you see on the screen and find it in your ide in a few seconds

### Hot-reload meta ([video](https://youtu.be/wI6otR_BV8s))
![Alt Text](https://media.giphy.com/media/4AUgQkFbLYMBfbjvvL/giphy.gif)

During local development, one can now change metafiles in IDE and view changes in the browser in a few seconds without app restart/rebuild. It is recommended to be used only with local DB.

### Tester-starter-parent
![Alt Text](https://media.giphy.com/media/LD21C2MdCqjDZjESy9/giphy.gif)

We introduce tester-starter-parent 
```
<parent>
  <groupId>io.tesler</groupId>
  <artifactId>tesler-starter-parent</artifactId>
  <version>3.0.2</version>
</parent>
```

 Its parent is spring-boot-starter-parent, so you get all benefits of spring-boot-starter-parent now.

_When one generates project with https://start.spring.io/ , then spring-boot-starter-parent is used to ease dependency management. Lots of libraries are already tested and we've got their compatible versions listed in spring-boot-starter-parent. No jar hell problems, easy upgrade to new spring version, and so on._ 

### Enums ([video](https://www.youtube.com/watch?v=X9ho71R-E2A))
![Alt Text](https://media.giphy.com/media/hiIqP3NBWHTE7RahBq/giphy.gif)

Enums are now first-class citizens in Tesler. One should consider enums as a strongly typed alternative to LOV's. What does "strongly typed" mean for developers? The compiler now helps you to make fewer mistakes. IDE helps you with autocompletion and highlighting problems before compilation. No liquibase/csv changes are needed to add/edit enum, and so on and so on.

_We now recommend you to use LOVs only if you are absolutely sure, that you will need the ability to change dictionaries directly in production. Always use enums now, if your java business logic uses some dictionary (e.g. you cannot change dictionary in production, because this will break your logic). In all other cases, we suggest you use enums too_

### Archetype simple start
Generate project from archetype:
`mvn archetype:generate -DarchetypeGroupId='io.tesler' -DarchetypeArtifactId='tesler-simple-archetype' -DarchetypeVersion='3.0.2' -DgroupId='groupId1' -DartifactId='artifactId1' -Dversion='1.0.0'` 

Then run 3 commands from readme.md. That is all. The app is ready! 

_We included a docker-compose file with all needed infrastructure (keycloak, Postgres). So you do not need to pre-install or configure anything now_ 

### Archetype and your favorite IDE ([video](https://youtu.be/Ti5_JMxzKu8))
![Alt Text](https://media.giphy.com/media/daQ3uSfUfaYw4Lb4mD/giphy.gif) 

We refactored archetype to support rebuild and start backend directly with IDE

_Previously we suggested building and starting the app during local development with maven. But for most cases it is much faster to build/start the app with IDE (for example IntelliJ IDEA "knows" what files the developer has changed and can incrementally recompile only them. Which is extremely faster for huge projects)_


### Springboot 2.5.1

We ~~do not want to be legacy~~ upgraded spring-boot to 2.5.1. 

### Other changes
See [CHANGELOG](https://github.com/tesler-platform/tesler/blob/master/CHANGELOG.md)

***
