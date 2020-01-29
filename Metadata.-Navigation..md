# Navigation in Tesler.

The navigation metadata life cycle is as follows:

1. Developers create metadata for navigation in screen.json files, in the navigation block.
2. Next, using Liquibase migration, the data falls into 2 tables - SCREEN_VIEW_GROUP (with type NAVIGATION) and SCREEN_VIEW_GROUP_DATA
3. After which, when client calling login API, all screen navigation is requested from the tables and transmitted to the client as tree

Navigation metadata consists of two objects - View and Group

View Json object consists of the following fields:

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>JSON Type</th>
            <th>Required</th>
            <th>Default value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>viewName</td>
            <td>String</td>
            <td>yes</td>
            <td></td>
            <td>Unique name of view refers to the name of view.json file. Title of view in navigation tabs specified in “title” field in view.json file.</td>
        </tr>
        <tr>
            <td>hidden</td>
            <td>boolean</td>
            <td>no</td>
            <td>false</td>
            <td>Indicates that the view is not showed in navigation tabs. Hidden views accessible via drilldown</td>
        </tr>
    </tbody>
</table>

Group Json object consists of the following fields:

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>JSON Type</th>
            <th>Required</th>
            <th>Default value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>viewName</td>
            <td>String</td>
            <td>yes</td>
            <td></td>
            <td>Unique name of view refers to the name of view.json file. Title of view in navigation tabs specified in “title” field in view.json file.</td>
        </tr>
        <tr>
            <td>hidden</td>
            <td>boolean</td>
            <td>no</td>
            <td>false</td>
            <td>Indicates that the view is not showed in navigation tabs. Hidden views accessible via drilldown</td>
        </tr>
    </tbody>
</table>

The Group Json object consists of the following fields:

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>JSON Type</th>
            <th>Required</th>
            <th>Default value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>title</td>
            <td>String</td>
            <td>yes</td>
            <td></td>
            <td>Title of category in navigation tabs.</td>
        </tr>
        <tr>
            <td>child</td>
            <td>Array of Objects (Group or View)</td>
            <td>yes</td>
            <td></td>
            <td>Array of navigation elements specified below group(View or inner Group)</td>
        </tr>
        <tr>
            <td>hidden</td>
            <td>boolean</td>
            <td>no</td>
            <td>false</td>
            <td>Indicates that the group not showed in navigation tabs.</td>
        </tr>
        <tr>
            <td>defaultView</td>
            <td>String</td>
            <td>no</td>
            <td>false</td>
            <td>Should be name of view, which is located below group (in child element or lower). If specified, click on group in navigation tab redirects on view with following name. If not specified, click on group in navigation tab redirects on first view, which is found using the breadth-first search algorithm</td>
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

Rules:
1) A group must have 2 or more children (both group and view)
2) Header (menu) block is a group, but can have only 1 children

