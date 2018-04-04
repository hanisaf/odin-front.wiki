# Tours

ODIN is not designed only for technical people. A way to show how this web application works is to create tours to walk the users through the app. Tours work based on the json config files and including that file in the url.

## Config File

The config file is an array of json elements. For example:

```json
[{
    "anchorId": "app.component.menu",
    "content": "Use this menu to save, export, or reset the visible graph",
    "title": "Menu"
  },
  {
    "anchorId": "app.component.navigation",
    "content": "By clicking on Navigation you can hide or show the left toolbar",
    "title": "Navigation"
  }, {
    "anchorId": "app.component.data",
    "content": "After double clicking on a node or link of a graph, view documents by clicking on this button",
    "title": "Data"
  }, {
    "anchorId": "navigation-view.component.plus",
    "content": "Add a new concept by clicking on + button",
    "title": "Add Concept"
  }, {
    "anchorId": "concept-view.component.explore",
    "content": "Start exploring by clicking here!",
    "title": "Explore"
  }
]
```

Each element is a step that takes `anochorId` of the element, the `content` of the step, and the `title` of that step.

## Url

To show the tour, add the `?tour=tourname` (or `&tour=tourname`) to the url, to show the tour based on this file: `assets/files/tourname.tour.json`.\
The `tourname` in above example is the first section of file name that contains tour settings.

# Pre-loaded data
saved workspace can be preloaded ...