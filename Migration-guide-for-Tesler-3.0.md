## Version 3.0.0.M1

* `tesler-vanilla` module and related archetype are removed from project. You can choose not to use this module in your project (by removing all widgets), or leave the module with a downgraded version.
* `tesler-workflow` module moved to https://github.com/tesler-platform/tesler-workflow . It still has the same maven artifactId but has a separate release process, so you may track following repository for changes. 
* `tesler-workflow-artifact` is deleted and no longer supported.
* Change @SearchParameter annotation API. SearchParameterType enum replaced by specific ClassifyDataProvider mapper classes. You may replace it in your annotations.

## Version 3.0.0.M2

No backward compatibility breaking changes
