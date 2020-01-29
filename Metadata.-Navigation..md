# Navigation in Tesler.

The navigation metadata life cycle is as follows:

1. Developers create metadata for navigation in screen.json files, in the navigation block.
2. Next, using Liquibase migration, the data falls into 2 tables - SCREEN_VIEW_GROUP (with type NAVIGATION) and SCREEN_VIEW_GROUP_DATA
3. After which, when client calling login API, all screen navigation is requested from the tables and transmitted to the client as tree

Navigation metadata consists of two objects - View and Group
The View Json object consists of the following fields:

<table>
<thead>
<tr>
<th>foo</th>
<th>bar</th>
</tr>
</thead>
<tbody>
<tr>
<td>baz</td>
<td>bim</td>
</tr>
<tr>
<td>baz</td>
<td>bim</td>
</tr>
</tbody>
</table>


```
{
  "_comment": "Other screen metadata goes above",
  "navigation": {
    "menu": [{
      "viewName": "soloView"
    }, {
      "title": "First Group",
      "child": [{
        "viewName": "showedView"
      }, {
        "hidden": true,
        "viewName": "hiddenView"
      }]
    }, {
      "title": "3 Group",
      "child": [{
        "title": "Nested Group",
        "child": [{
          "viewName": "nestedGroupFirstView"
        }, {
          "viewName": "nestedGroupSecondView"
        }]
      }, {
        "viewName": "secondGroupView"
      }]
    }, {
      "title": "4 Group",
      "child": [{
        "title": "1 Nested Group",
        "child": [{
          "viewName": "firstNestedGroupFirstView"
        }, {
          "viewName": "firstNestedGroupSecondView"
        }]
      }, {
        "title": "2 Nested Group",
        "child": [{
          "viewName": "secondNestedGroupFirstView"
        }, {
          "viewName": "secondNestedGroupSecondView"
        }]
      }]
    }]
  }
```