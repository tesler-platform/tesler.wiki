# Breaking Changes
* We bumped spring-boot version to from 2.1.7.RELEASE to 2.5.1, so make sure that your project support this version (With all transitive dependencies, like spring-framework 5.3.8. To prevent JAR Hell in your project, you can use `tesler-starter-parent` module as a parent pom, because it provides all necessary dependencies and inherrited from `spring-starter-parent:2.5.1` 
* `tesler-workflow` module moved [here](https://github.com/tesler-platform/tesler-workflow) . It still has the same maven artifactId but has a separate release process, so you may track following repository for changes, if you use it. 
* We change @SearchParameter annotation API. SearchParameterType enum replaced by specific ClassifyDataProvider mapper classes. You may replace it in your annotations.
* `tesler-liquibase` module was removed from project. If you use custom tesler changeset's, you should delete it. We create a Spring bean named `MetaHotReloadService` that inserts UI Data, so you don't need `widgetload`. `bcload`, `viewload`, `screenload` changesets. `loadTranslationData` changeset should be replaced with base `loadUpdateData`
* We moved SQL BC engine, Quartz configurations and Notification engine from `tesler-core` in separate modules. If you use this functionality in your project, you should add corresponding `tesler-starter-*` in your project.
* `tesler-vanilla` module and related archetype are removed from project. You can choose not to use this module in your project (by removing all widgets), or leave the module with a downgraded version.

# Archetype update
We replaced all old archetypes (`tesler-workflow-archetype`, `tesler-vanilla-archetype`, `tesler-base-archetype`), with new single-module `tesler-simple-archetype`. 
We also added UI generation with archetype groovy script and `Create React App`, so you can use simple archetype to generate ready for development tesler project.