# View

View is UI component that binds to URL and displayed single application page.

![image](https://user-images.githubusercontent.com/11893831/73737065-f1edb800-4752-11ea-9b93-3984c3e4a4b7.png)

View metadata stored on view.json file.

## Example of view.json file

```
{
  "name" : "exampleView",
  "title" : "Example View Title",
  "template" : "DashboardView",
  "url" : "/screen/doc/view/exampleView",
  "widgets" : [ {
    "widgetName" : "exampleWidget1",
    "position" : 0,
    "gridWidth" : 2
  }, {
    "widgetName" : "exampleWidget2",
    "position" : 1,
    "gridWidth" : 2,
  } ]
}
```

this document contain following fields:

* name - Unique name of View, must match with file name (i.e. exampleView.view.json)
* title - Name of view in navigation bar. Part of interface, that user can see.
* template - view template, which is defined on UI side. Responsible for the format, how widgets will be displayed.
* url - path of view in URL in following format: `/screen/screen_namge/view/view_name`
* widgets - array of widgets, that displayed on current view:
    * widgetName - Unique name of Widget, must match with widget.json file name (i.e. example.widget.json)
    * position - position of current widget in view template. 
    * gridWidth - if template supports 
