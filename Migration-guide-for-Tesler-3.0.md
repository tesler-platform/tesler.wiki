# Breaking Changes
* We bumped spring-boot version to from 2.1.7.RELEASE to 2.5.1, so make sure that your project support this version (With all transitive dependencies, like spring-framework 5.3.8
* `tesler-workflow` module moved to https://github.com/tesler-platform/tesler-workflow . It still has the same maven artifactId but has a separate release process, so you may track following repository for changes, if you use it. 
* `tesler-vanilla` module and related archetype are removed from project. You can choose not to use this module in your project (by removing all widgets), or leave the module with a downgraded version.
* `tesler-workflow-artifact`,  is deleted and no longer supported.
* Change @SearchParameter annotation API. SearchParameterType enum replaced by specific ClassifyDataProvider mapper classes. You may replace it in your annotations.
