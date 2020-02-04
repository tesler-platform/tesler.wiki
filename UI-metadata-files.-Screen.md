# Screen

Screen is a navigation container that contains view elements.

![image](https://user-images.githubusercontent.com/11893831/73737065-f1edb800-4752-11ea-9b93-3984c3e4a4b7.png)

Screen metadata stored on screen.json file.

## Example of screen.json file

```
{
  "name": "example",
  "title": "Example screen",
  "primaryViewName": "oneWidgetView",
  "primaryViews": [
    "oneWidgetView"
  ],
  "navigation": {
    "menu": [
      {
        "title": "Some group",
        "child": [
          {"viewName": "firstView"},
          {"viewName": "secondView"}
        ]
      }, {
	     "_comment": "other navigation elements here"
      }
    ]
  }
}
```

this document contain following fields:

* name - Unique name of Screen, must match with file name (i.e. example.screen.json)
* title - Name of screen in navigation menu. Part of interface, that user can see.
* primaryViewName - Name of view that opens when user click on screen in navigation bar.
* primaryViews - if user don't have permission to open view in primaryViewName field (for example because it does not specify in responsibilities), you can specify array of views in this field. The first view available to the user will be chosen.
* navigation - List of views and group of views with a tree structure. Determines how the user menu will look like. See https://github.com/tesler-platform/tesler/wiki/UI-metadata-files.-Screen.-Navigation